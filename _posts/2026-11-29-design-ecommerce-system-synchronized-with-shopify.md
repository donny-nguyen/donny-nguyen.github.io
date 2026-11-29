# Design an E-commerce System Synchronized with Shopify

Many brands do not sell through a single storefront. They run their own e-commerce platform (a custom web and mobile storefront, an order management system, a warehouse, maybe B2B and marketplace channels), and they **also** sell through Shopify, either because Shopify was the original store, because a region or brand runs on it, or because they want Shopify's checkout, POS, and app ecosystem.

The moment products, stock, and orders live in two systems, the hard problem is no longer "build a shop". It is **keeping two systems that both accept writes in agreement**, over an external API you do not control, with rate limits, webhooks that can arrive late or twice, and a customer who expects that the last item in stock is not sold twice.

This article designs such a system. It covers requirements, rough capacity numbers, ownership of each kind of data, the integration architecture, the main sync flows (products, inventory, orders, fulfillment), and the failure modes that make two-way sync difficult.

## 1. Requirements

### Functional Requirements

**Catalog**

- Products, variants, options, images, and metadata are created and edited in our own system (a PIM or catalog service) and published to Shopify.
- Prices and compare-at prices can differ per channel and per market.
- Unpublishing or archiving a product in our system hides it on Shopify.

**Inventory**

- Stock is held in our warehouses (and possibly in retail stores that use Shopify POS).
- Every sale on any channel reduces the stock that every other channel can sell.
- Shopify shows an available quantity that is close to real time, with a safety buffer to avoid overselling.

**Orders**

- Orders placed on Shopify are imported into our order management system (OMS) and fulfilled by our warehouse.
- Fulfillment, tracking numbers, cancellations, and refunds made in our system are reflected back on the Shopify order, so Shopify sends the right customer notifications.
- Orders placed on our own storefront never need to exist in Shopify, but they must reduce Shopify's available stock.

**Customers**

- Customers who buy on Shopify appear in our customer service, with marketing consent preserved.

**Operations**

- Support several Shopify stores (for example one per country or brand).
- A dashboard shows sync lag, failed items, and drift between the two systems, and lets an operator retry or force a resync.

### Non-Functional Requirements

(See [Non-Functional Requirements](https://donny-nguyen.github.io/2024/10/01/non-functional-requirements.html) for the general framework.)

| Requirement | Target |
| --- | --- |
| Inventory sync latency | Under 30 seconds at p95 from a stock change to Shopify |
| Order import latency | Under 1 minute at p95 from Shopify checkout to our OMS |
| Catalog sync latency | Under 5 minutes for a product edit; bulk imports may take longer |
| Overselling | Rare and bounded: limited by safety stock, never systematic |
| Correctness | No lost orders, no duplicate orders, no duplicate products |
| Availability | Our storefront and warehouse keep working when Shopify is degraded, and the reverse |
| Convergence | Any drift between the two systems is detected and repaired within hours, automatically |
| Security | Shopify access tokens stored in a secret manager; webhooks verified; PCI scope stays with Shopify |

### Out of Scope

Building Shopify's checkout ourselves, payments on our own storefront (covered in [Payment System for E-commerce Backend](https://donny-nguyen.github.io/2026/08/22/payment-system-for-ecommerce-backend.html)), and the internals of the warehouse management system.

## 2. Capacity Estimates

Assume a mid-size brand:

- **Catalog**: 50,000 products, 400,000 variants, across 3 Shopify stores.
- **Catalog changes**: about 20,000 variant updates per day (prices, descriptions, images), with seasonal bulk updates of the entire catalog.
- **Orders**: 30,000 orders per day in total, about 40% of them on Shopify. Peaks during a flash sale reach 50 orders per second for a few minutes.
- **Inventory changes**: every order line, return, receipt, and stock adjustment changes stock. That is roughly 200,000 stock changes per day, and every one of them may need to reach 3 stores.

Now compare that with the API budget. The Shopify Admin GraphQL API uses a **cost-based leaky bucket**: each query or mutation has a calculated cost, and each store refills a fixed number of cost points per second, which depends on the plan (higher on Shopify Plus). A per-variant inventory mutation costs a few points, so a store with a restore rate of 100 points per second can absorb a few tens of single updates per second, not hundreds.

The takeaway: **API budget per store, not our own servers, is the main bottleneck**. The design has to batch, coalesce, and prioritize writes to Shopify, and it must use bulk operations for full catalog loads.

## 3. Who Owns What: the System of Record

The most important design decision is made before any code: **for each piece of data, exactly one system is the source of truth**. Two-way sync where both sides can edit the same field always ends in conflicts that no algorithm can resolve correctly.

| Data | System of record | Direction | Notes |
| --- | --- | --- | --- |
| Products, variants, descriptions, images | Our catalog (PIM) | Ours → Shopify | Edits made in Shopify admin are overwritten or blocked by policy |
| Channel prices | Our pricing service | Ours → Shopify | Shopify Markets prices pushed per market |
| Available inventory | Our inventory service | Ours → Shopify | Shopify shows a projection of our stock |
| Orders placed on Shopify | Shopify (creation) then our OMS (lifecycle) | Shopify → ours, status back to Shopify | Shopify owns payment capture and checkout data |
| Fulfillments, tracking | Our OMS / WMS | Ours → Shopify | Triggers Shopify shipping notifications |
| Refunds on Shopify orders | Our OMS decides, Shopify executes | Ours → Shopify → ours | Money moves through Shopify Payments |
| Customers | Shared, merged by email | Shopify → ours | Consent changes may flow both ways, by field |
| Shopify-only fields (SEO handles, theme metafields) | Shopify | Not synced | Explicitly excluded from sync |

When a field genuinely must be edited on both sides, ownership is assigned **per field**, not per record, and conflicts on that field are resolved by a documented rule (for example, last writer wins by timestamp for marketing consent, or "our side always wins" for price).

## 4. High-Level Architecture

![E-commerce platform synchronized with Shopify]({{ site.baseurl }}/images/shopify-sync-architecture.svg)

The core principle is an **anti-corruption layer** (see [Domain-Driven Design](https://donny-nguyen.github.io/2024/11/01/domain-driven-design.html)): our core services speak our own domain model and **never call Shopify directly**. Only the Shopify Integration Service knows Shopify IDs, GraphQL shapes, API versions, and rate limits. This has three benefits:

- Shopify being slow or down never blocks a checkout on our own storefront or a pick in the warehouse.
- Adding another channel (Amazon, TikTok Shop, a second platform) means adding another integration service, not changing the core.
- Shopify API version upgrades (Shopify releases a new version every quarter and retires old ones) are contained in one place.

Communication between the core and the integration service is asynchronous through Kafka (see [Event Driven Architecture](https://donny-nguyen.github.io/2024/09/27/event-driven-architecture.html) and [Apache Kafka](https://donny-nguyen.github.io/2026/08/20/apache-kafka.html)). Core services publish domain events using the **transactional outbox pattern**, so a stock change committed to the inventory database is guaranteed to produce an event, and an event is never published for a change that rolled back.

## 5. Shopify Integration Service

### Webhook Ingress

Shopify pushes changes (`orders/create`, `orders/updated`, `refunds/create`, `products/update`, `inventory_levels/update`, `customers/update`, `app/uninstalled`, and others) as HTTPS webhooks. The ingress endpoint is deliberately thin:

1. Verify the `X-Shopify-Hmac-Sha256` header against the raw request body with the app's secret. Reject anything that fails.
2. Write the raw payload plus headers (shop domain, topic, webhook ID, triggered-at timestamp, API version) to Kafka or a durable queue.
3. Return `200 OK` immediately.

Shopify expects a fast response and retries failed deliveries for a limited time, and it can remove a subscription that keeps failing. So the ingress must never do business logic, database joins, or calls back to Shopify inline. An alternative is to have Shopify deliver webhooks straight to Amazon EventBridge or Google Cloud Pub/Sub, which removes the public endpoint and its scaling concerns entirely.

Webhooks have three properties that drive the rest of the design:

- **At-least-once**: the same event can arrive more than once. Deduplicate on the webhook ID.
- **Not ordered**: `orders/updated` can arrive before `orders/create`. Never apply a webhook blindly; compare its `updated_at` (or fetch the current state) with what is stored.
- **Not guaranteed**: deliveries can be lost after retries are exhausted. Webhooks are a fast path, and reconciliation (section 8) is the safety net.

### Inbound Processors

Consumers read the inbound topic, partitioned by shop and entity ID so that all events for one order are processed in sequence. For each event they:

1. Drop it if the webhook ID was already processed (a dedupe table with a TTL of a few days).
2. Drop it if it is an **echo** of our own write (see section 6).
3. Optionally re-fetch the entity from the Admin API ("thin webhook, fat fetch"). This guarantees we act on the latest state, not on whatever order the webhooks arrived in, at the cost of API budget.
4. Translate the Shopify shape into our domain command (`ImportOrder`, `UpdateCustomerConsent`) and call the owning core service, which is idempotent on the external ID.

### Outbound Sync Workers

Workers consume domain events from our core services (`VariantUpdated`, `StockLevelChanged`, `ShipmentDispatched`, `RefundApproved`) and turn them into Shopify mutations. They are built around the rate limit:

- **One logical queue per shop**, so a slow or throttled store does not delay the others (a [bulkhead](https://donny-nguyen.github.io/2024/09/29/bulkhead-pattern.html)).
- **A client-side cost limiter** that tracks the bucket using the `throttleStatus` returned in every GraphQL response, and waits before it is throttled instead of after.
- **Priorities**: fulfillments and inventory decreases first, inventory increases next, catalog content last. When budget is short, a new description can wait; an oversell cannot.
- **Coalescing**: if a variant's stock changes five times in two seconds, only the latest value is sent. A short debounce window (for example 1 to 3 seconds per variant) turns bursts into one write.
- **Batching**: GraphQL mutations such as `inventorySetQuantities` and `productVariantsBulkUpdate` accept many items in one call, which is far cheaper than one call per variant.
- **Retries** with exponential backoff and jitter on throttling and 5xx errors (see [Retry Pattern](https://donny-nguyen.github.io/2024/09/29/retry-pattern.html)), and a [circuit breaker](https://donny-nguyen.github.io/2024/09/21/circuit-breaker-pattern.html) per shop when Shopify is down. Events stay in Kafka while the breaker is open, so nothing is lost.
- Items that fail permanently (validation errors, deleted products) go to a **dead-letter queue** and show up on the dashboard instead of blocking the partition.

### Sync State Store

A small PostgreSQL database owned by the integration service:

```sql
CREATE TABLE external_mapping (
    shop_id          BIGINT      NOT NULL,
    entity_type      TEXT        NOT NULL,   -- PRODUCT, VARIANT, INVENTORY_ITEM, ORDER, CUSTOMER, LOCATION
    internal_id      TEXT        NOT NULL,
    shopify_gid      TEXT        NOT NULL,   -- e.g. gid://shopify/ProductVariant/123
    last_pushed_hash TEXT,                    -- hash of the payload we last wrote
    last_pushed_at   TIMESTAMPTZ,
    last_seen_version TIMESTAMPTZ,            -- Shopify updated_at we last applied
    PRIMARY KEY (shop_id, entity_type, internal_id),
    UNIQUE (shop_id, entity_type, shopify_gid)
);
```

The mapping table is what makes every operation idempotent. Before creating a product on Shopify, the worker checks the mapping; if a mapping exists, it updates instead of creating. To survive a crash between "Shopify created the product" and "we saved the mapping", the internal ID is also written to Shopify (as a variant SKU or a metafield such as `erp.internal_id`), so a retry can find the existing product instead of creating a duplicate.

The store also keeps per-shop **cursors** (the last reconciliation time and the last processed bulk operation) and a reference to each shop's access token, which itself lives in a secret manager.

## 6. Avoiding Sync Loops (Echo Suppression)

Two-way integrations have a classic bug: we push a product update to Shopify, Shopify emits `products/update`, our inbound processor treats it as a change from a merchant and writes it back to our catalog, which emits `VariantUpdated`, which is pushed to Shopify again. At best this wastes API budget; at worst it creates an infinite loop or overwrites a newer edit with an older one.

Defenses, usually combined:

- **Direction by ownership**: for data that only flows one way (catalog, inventory), inbound webhooks for that data are not applied to the core at all. They are used only to detect manual edits in Shopify admin, which are then reverted or flagged.
- **Payload hashing**: when a webhook arrives, compute a hash of the synced fields and compare it with `last_pushed_hash`. If they match, it is our own echo; drop it.
- **Version comparison**: apply an inbound change only if its `updated_at` is newer than `last_seen_version` and it differs from what we last pushed.
- **Origin markers**: where the API allows it, tag writes (for example with an order tag or a metafield) so they can be recognized when they come back.

## 7. Key Flows

### Product Publishing

1. A merchandiser edits a product in our catalog. The catalog service commits the change and an outbox event `ProductChanged` is published.
2. The outbound worker loads the full product (variants, options, images, prices per market) and maps it to Shopify's model, including its limits on options and variants per product.
3. It sends one `productSet` mutation, which creates or updates the product and its variants in one call keyed by our IDs, so retries are safe. Images are uploaded by URL from our CDN, not through our servers.
4. The worker stores the returned Shopify IDs and payload hash in the mapping table.

For an initial load or a full catalog refresh, per-product mutations would take hours. Instead, the worker writes a JSONL file, uploads it with Shopify's staged uploads, and runs a **bulk mutation** (`bulkOperationRunMutation`), then reads the result file to fill in the mapping table.

### Inventory Synchronization

Inventory is the hardest flow because it is high volume, time sensitive, and directly causes overselling when it is wrong.

**What we send.** Our inventory service computes **available to promise (ATP)** per SKU per location:

```text
ATP = on_hand − reserved_for_open_orders − safety_stock(channel)
```

The quantity pushed to Shopify is the ATP minus a **channel buffer**. For a fast-moving item with 500 units, the buffer might be 5 units; for an item with 3 units left, the item might be shown as out of stock on Shopify and kept for our own storefront, depending on business rules. The buffer is what absorbs the seconds of lag between a sale on one channel and the update on another.

**Mapping locations.** Each of our warehouses maps to a Shopify location. Shopify tracks inventory per inventory item per location, so the worker sends `inventorySetQuantities` with the absolute `available` quantity for a batch of items at a location. Sending absolute values instead of deltas makes the write idempotent: retrying "set to 42" is safe, while retrying "subtract 1" is not. Where both sides can change stock (for example a POS sale at a store that we also track), use the mutation's compare-and-set option, which only applies the change if the current Shopify quantity is still what we expected, and re-read on a mismatch.

**Sales on Shopify.** When a Shopify order is placed, Shopify decrements its own available count immediately at checkout, which protects Shopify from overselling against itself. Our side learns about the sale through `orders/create`, reserves the stock in our inventory service, and publishes `StockLevelChanged`, which updates every **other** channel. The Shopify store receives a new absolute value that already includes its own sale, so the numbers converge.

**Sales elsewhere.** An order on our own storefront reserves stock in our inventory service synchronously (as part of our checkout), then the change flows to Shopify within seconds through the outbound worker.

**Flash sales.** During a spike, coalescing per variant and prioritizing decreases keep the API budget focused on the items that are actually selling. For known high-demand drops, a larger buffer or a dedicated allocation of units to each channel ("Shopify gets 300 units of the new sneaker") removes the race altogether.

### Order Import

```text
Shopify checkout ──▶ orders/create webhook ──▶ ingress (verify, ack)
      ──▶ inbound processor (dedupe, fetch full order) ──▶ OMS.ImportOrder
      ──▶ OMS creates order (idempotent on shopify_order_id)
      ──▶ Inventory reserves stock ──▶ WMS receives pick request
```

- The OMS stores the Shopify order ID with a unique constraint, so a duplicated webhook or a reconciliation pass that finds the same order cannot create a second order.
- Orders are imported only when they are in a state that should be fulfilled (paid, or authorized with payment terms), and risk analysis from Shopify can hold an order for manual review.
- Taxes, discounts, and the final price come from Shopify as the record of what the customer was charged; our OMS does not recalculate them. Money stays in Shopify Payments; our ledger records the order totals for accounting.
- Shopify splits fulfillment work into **fulfillment orders** per location. The OMS tracks which fulfillment orders it accepted so that it can report back against the right ones.

### Fulfillment, Cancellation, and Refunds

1. The warehouse ships a parcel. The fulfillment service emits `ShipmentDispatched` with carrier and tracking number.
2. The outbound worker creates a fulfillment on the matching Shopify fulfillment order (`fulfillmentCreate`) with tracking info. Shopify sends the shipping confirmation email to the customer.
3. Partial shipments create partial fulfillments, line by line.
4. A cancellation or refund approved in our OMS is executed through the Shopify API (`orderCancel`, `refundCreate`), because Shopify holds the payment. The resulting `refunds/create` webhook confirms it, and the OMS marks the refund as completed only then.

Each of these is a small distributed transaction across our system and Shopify. Rather than a two-phase commit, each step is an idempotent action with a recorded state, and a failed step is retried or compensated, following the [Saga Pattern](https://donny-nguyen.github.io/2024/10/30/saga-pattern.html).

## 8. Reconciliation: Assume Sync Will Drift

No matter how careful the real-time path is, the two systems will drift: a webhook is lost, a mutation fails after its retries, someone edits a product in Shopify admin, a bug ships for an hour. A design that relies only on events will slowly accumulate wrong data. So the design includes **reconciliation jobs** as a first-class component:

- **Orders (every 5 to 15 minutes)**: query Shopify for orders updated since the last cursor (minus an overlap window) and import any that our OMS does not have. This catches lost `orders/create` webhooks within minutes.
- **Inventory (hourly, and on demand)**: run a bulk query (`bulkOperationRunQuery`) that exports every inventory level as a JSONL file, compare it with our expected values, and push corrections for any differences above zero.
- **Catalog (nightly)**: bulk export products and variants, compare content hashes with our catalog, and repair or flag differences, including products created manually in Shopify that are not mapped.
- **Fulfillments (hourly)**: find our shipped orders that are still unfulfilled on Shopify.

Every difference found is a metric. A steady trickle of drift is normal; a sudden jump means the real-time path is broken, and that is often the fastest alert you will get.

## 9. Multi-Store and Tenancy

Supporting several Shopify stores (or offering the integration as a product to many merchants) makes the integration service multi-tenant:

- Every table, queue, cache key, and metric is keyed by `shop_id`.
- Each store has its own OAuth access token (installed as a custom or public app), stored in a secret manager and rotated or revoked on `app/uninstalled`.
- Rate limiting and circuit breaking are per store, so one large store running a flash sale cannot starve the others.
- A configuration per store defines its currency and markets, location mapping, channel buffers, and which products it sells.

## 10. Data Storage Choices

| Data | Store | Why |
| --- | --- | --- |
| Products, orders, customers, inventory (core) | PostgreSQL, one database per service | Transactional, relational, owned by each service |
| ID mappings, cursors, payload hashes | PostgreSQL (integration service) | Unique constraints enforce idempotency |
| Webhook dedupe keys | Redis with TTL, or a PostgreSQL table | Fast lookup of recently seen IDs |
| ATP counters | Redis, backed by PostgreSQL | Fast reads for storefronts and the outbound worker |
| Domain and integration events | Kafka | Ordering per key, replay after outages, fan-out to channels |
| Bulk operation files | Object storage (S3) | Large JSONL files, kept for audit and debugging |
| Failed sync items | Dead-letter topic + table | Visible on the dashboard and retryable |

## 11. Observability

Sync problems are silent: nothing crashes, but a product shows the wrong price or a customer receives no tracking email. The dashboard needs integration-specific signals:

- **Sync lag** per shop and entity type: time from the domain event to a successful Shopify write, and from a Shopify webhook to our OMS.
- **API budget usage** per shop and the rate of throttled requests.
- **Queue depth** per shop and **dead-letter count** by error type.
- **Webhook health**: deliveries per topic per minute; a topic that drops to zero during business hours is an alert.
- **Drift rate** found by each reconciliation job.
- **Oversell count**: orders that could not be fully allocated, the metric that tells you whether the channel buffers are right.

## 12. Main Trade-offs

- **Single source of truth vs. editing in both places**: Letting merchandisers edit in Shopify admin is convenient, but every field editable on both sides needs conflict rules and creates surprising overwrites. Strict ownership is simpler and safer; relax it field by field only when there is a clear business need.
- **Webhook payloads vs. re-fetching**: Using the webhook payload is cheap but can apply stale or out-of-order data. Re-fetching is always correct but costs API budget. A good default is to re-fetch for orders (low volume, high value) and use payloads plus version checks for high-volume, low-risk updates.
- **Real-time accuracy vs. API budget**: Pushing every stock change immediately spends the bucket on noise. Coalescing for a few seconds and keeping a safety buffer gives almost the same oversell protection for a fraction of the calls.
- **Buffer size vs. lost sales**: A larger channel buffer means fewer oversells but more items shown as sold out while still in stock. Tune it per product velocity, not globally.
- **Build vs. buy**: Integration platforms and connector apps exist and are a good start for a single store with simple rules. A custom integration service pays off when you have multiple stores, a real warehouse and OMS, custom allocation rules, and strict latency targets.
- **Modular monolith vs. microservices**: The core does not have to be microservices. A [modular monolith](https://donny-nguyen.github.io/2026/08/22/ecommerce-backend-with-spring-boot.html) with an outbox table works well, as long as the Shopify integration stays a separate module behind events.

## Key Takeaways

- Decide the system of record for every entity (and, when needed, every field) before designing the sync. Most sync bugs are ownership bugs.
- Isolate Shopify behind an integration service, an anti-corruption layer, so its API, versions, and outages never leak into the core.
- Treat webhooks as fast, unordered, at-least-once hints: verify, acknowledge quickly, deduplicate, and check versions.
- Design outbound writes around the per-store API budget: queue per shop, prioritize, coalesce, batch, and use bulk operations for large loads.
- Make every write idempotent with an ID mapping table and absolute values instead of deltas, and suppress echoes of your own writes.
- Protect inventory with ATP, channel buffers, and allocation for hot items, because real-time sync is never instant.
- Assume drift and reconcile continuously; the drift rate is one of the best health signals the integration has.
