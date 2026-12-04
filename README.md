A repository demonstrating a proof-of-concept anti-corruption layer protecting from an unreliable third party system.

The repository contains:
- legacy-commerce-api - the unreliable third party API the anti-corruption layer will protect the system from.

The logical system model is:

```mermaid
flowchart
Customer -->|buys| Product
Customer -->|receives| Contract
Contract -->|for bought| Product
Customer -->|is billed against| Contract
Contract -->|with billing rules defined in| Subscription
```

The data model is:
```mermaid
flowchart
Customer -->|1..1| Contract
Contract -->|n..1| Product
Contract -->|n..1| Subscription
```

The API model is:
```
API Resources

Product
id
name
description
price
createdAt
updatedAt

Subscription
id
name
description
createdAt
updatedAt

Contract
id
User
Product
Subscription
createdAt
updatedAt
```

Endpoints
```
GET /customers

GET /products

GET /subscriptions

GET /contracts
GET /contracts/:id
POST /contracts
PUT /contracts/:id
DELETE /contracts/:id
```
