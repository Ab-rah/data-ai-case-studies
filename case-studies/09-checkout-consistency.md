# From a cart snapshot to an order

A shopper can leave an item in a cart while inventory changes. The storefront must distinguish what it last displayed from what the order service can actually commit.

## Architecture

![09-checkout-consistency — Architecture](../docs/diagrams/09-checkout-consistency-1.png)

[Open full-size diagram](../docs/diagrams/09-checkout-consistency-1.png) · [Mermaid source](../docs/diagrams/09-checkout-consistency-1.mmd)

## State across the boundary

The [storefront](https://github.com/Ab-rah/KartZ-UI) keeps the cart drawer and checkout views coordinated through shared React state. The API client handles credentials and refresh. Seller editing and customer ordering use the same catalogue but depend on different permissions.

On the Django side the checkout view uses an atomic block and requests locks for the cart and products. It checks inventory, creates order lines, updates stock and clears the cart. Lock behaviour depends on the database engine. A SQLite development run cannot establish production row-lock behaviour.

## What success means

Payment is simulated. A paid status here means the test branch assigned a mock reference. No bank settlement is involved. Email uses a Celery task. The dispatch is inside the transaction body, so a fast worker could observe the order before commit. A useful follow-up is to enqueue after commit and handle retries idempotently.

**Concurrency test.** Use separate connections to request the last unit from two carts. Reconcile accepted orders, remaining stock and rejected carts. Then delay the worker and confirm that an order can be distinguished from a delivered receipt.

[Back to all case studies](../README.md)
