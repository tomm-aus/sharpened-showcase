![Sharpened: online orders for shops that cut and weigh](images/banner.jpg)

# Sharpened

Online ordering for butchers, fishmongers and other fresh food shops. It takes the order, then helps the shop cut it, weigh it, pack it and hand it over.

**[sharpened.com.au](https://sharpened.com.au)**

This repository is a tour of the product and how it is built. The source code is private.

## The problem

Most online stores are finished when the customer pays. For a butcher, that is when the work starts.

- Nobody knows the price of a leg of lamb until it is on the scales.
- Customers ask for things that are not on the menu.
- The biggest weeks of the year come down to two or three days of packing.

## What it does

### Order now, weigh later

Customers order by weight and see an estimate. When staff weigh the item, the price is corrected, and the customer pays for what they get.

![The weigh screen, with the new price beside the estimate](images/admin-weigh.jpg)

### Special requests

If it is not in the shop, the customer types what they want. It goes on the same order as everything else, and the shop prices it. About 1 in 8 orders had one at Christmas 2026.

### Counter mode

A tablet view for the busy days: who is next, what is left to weigh, what is still owing, and who is already on it. Staff can split into teams and pack at the same time.

![The packing screen on a tablet](images/counter-pack-order.jpg)

### Stock that matches how food is sold

One turkey breast can sell as a 2 kg piece, a stuffed roast or part of a hamper. They all draw from the same stock, so the shop does not sell what it does not have.

![Inventory, with the sizes that share one stock line](images/admin-inventory.jpg)

### A checkout for collection days

Deposits, pickup times with limits, and clear words about what happens when the weight changes.

![Checkout with a collection calendar and a deposit](images/storefront-checkout.jpg)

## Christmas 2026

The first Christmas on Sharpened, from mid November to 24 December:

| | |
|---|---|
| Orders | nearly 800 |
| Food | almost 3.5 tonnes |
| Oysters | 1,152 |
| Special requests | 138 |
| Most orders in one hour | 62 |
| Orders packed over the two biggest days | 531 |
| Median server response on the busiest day | 60 ms |

The response time is measured at our servers for Australian traffic, with cached files left out. It does not include the customer's connection.

## How it is built

![Architecture: visitors reach Cloudflare, a tunnel links it to the private network, and an edge router sends them to the shop website, admin or operations portal. Those use a Rust API with PostgreSQL and Redis. A Rust worker handles background jobs.](images/architecture.jpg)

**The tunnel is the front door.** The apps in this picture have no public port. The edge router opens a connection out to Cloudflare, and every visitor comes in through that connection. One tunnel serves every shop, so a shop can bring its own domain without a new server.

**Slow work has its own service.** The worker sends the emails and texts, builds the reports and checks refunds. The API also talks to the payment providers and to file storage.

The marketing site, [sharpened.com.au](https://sharpened.com.au), is separate and is not in the diagram.

- **Backend:** Rust, with gRPC and Protocol Buffers. The same definitions generate the Rust and TypeScript types, so the apps and the API cannot drift apart.
- **Frontend:** TypeScript and React, in one repository with the backend.
- **Data:** PostgreSQL. Each shop's data is kept apart by the database itself with row level security, and not only by application code.
- **Tests:** more than 4,000 automated tests. The backend tests run against a real database.
- **Size:** about 200,000 lines of Rust and 290,000 of TypeScript, not counting generated code.

### Decisions worth a mention

- **Money is whole cents and weight is whole grams.** No decimals to round in the wrong direction.
- **The estimate and the final price are separate.** The original order stays on record after it is weighed.
- **Isolation fails closed.** A query with no shop set returns nothing.
- **Slow work leaves the request.** Emails, texts and reports go to a queue, so a slow provider does not hold up a checkout.

## About

Built in Australia by [Rubber Ducked](https://rubberducked.com.au).

The shop, names and orders in the pictures are made up. Text and images are © Rubber Ducked, all rights reserved.
