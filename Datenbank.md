# Database Requirements (ADR)

## Use Case

Selection of a suitable database for the online shop **AutoTeile26** and documentation of the decision-making basis.

---

## Status

**Proposed**

---

## Assigned

- volknichtx (Maurice Volkening)
- andre-ehret

---

# Context

The project **AutoTeile26** is a web-based online shop for car parts.  
Customers should be able to browse different car parts, add them to a shopping cart, and complete the payment process using an online payment solution (PayPal).

The system requires persistent data storage, especially for:

- User accounts
- Shopping carts
- Product data
- Orders
- Payment information
- Order status

Since payment processes are involved, **transaction-safe and consistent data storage** is essential. Incorrect or inconsistent data states (e.g., duplicate orders or lost payment information) must be avoided.

Additionally, the database should:

- support multiple concurrent users,
- be well documented,
- integrate easily into the existing tech stack,
- and remain scalable for future extensions.

---

# Considered Options

The following database systems were considered:

- PostgreSQL
- MySQL/MariaDB
- SQLite
- MongoDB

---

# Decision Basis

The selection was based on a weighted decision matrix.  
Special focus was placed on:

- ACID and transaction safety,
- multi-user capability,
- stability in payment-related scenarios,
- maintainability and documentation.

Rating scale:

- **1 = poor**
- **5 = very good**

Weighted value = score × weighting.

---

# Decision Matrix

| Criterion | Weight | PostgreSQL | MySQL/MariaDB | SQLite | MongoDB |
|---|---|---|---|---|---|
| ACID / Transaction Safety (Payment) | 30 % | 5 | 4 | 3 | 2 |
| Cost / License (Open Source) | 15 % | 5 | 5 | 5 | 4 |
| Suitability for Multi-User Operation | 20 % | 5 | 5 | 2 | 4 |
| Learning Curve / Team Onboarding | 15 % | 2 | 4 | 5 | 3 |
| Adoption & Documentation | 10 % | 5 | 5 | 4 | 5 |
| Integration with Web / Backend Technologies | 10 % | 5 | 4 | 4 | 3 |
| Weighted Overall Score | 100 % | 4.55 | 4.45 | 3.60 | 3.25 |

---

# Justification of the Ratings

## PostgreSQL

PostgreSQL provides very strong ACID guarantees and high stability for transactions.  
Especially in payment-related scenarios, this is an important factor because data consistency must always be ensured.

Additionally, PostgreSQL offers:

- strong constraint mechanisms,
- excellent support for relational data,
- high stability in multi-user environments,
- as well as very good documentation and community support.

Since an online shop heavily relies on relational data (users, products, shopping carts, orders, payments), PostgreSQL is particularly well suited.

---

## MySQL/MariaDB

MySQL/MariaDB is also widely used and well documented.  
With the InnoDB engine, ACID transactions are supported.

Compared to PostgreSQL, however, the system provides slightly less strict default mechanisms and less flexibility for more complex relational requirements.

Nevertheless, MySQL/MariaDB remains a solid solution for traditional web applications.

---

## SQLite

SQLite is very easy to set up and does not require a separate database server.

It is well suited for smaller applications or local development environments.  
However, since SQLite is file-based, there are limitations regarding concurrent multi-user access and scalability.

Therefore, SQLite is only conditionally suitable for a production online shop with multiple simultaneous users.

---

## MongoDB

MongoDB is a document-oriented NoSQL database.

It offers high flexibility for unstructured data but is less suitable for highly relational data models with complex transactions.

Since payment and ordering processes require consistent relational data structures, MongoDB was rated as less suitable.

---

# Consequences

## Positive

- High transaction safety for payment processes
- Very good data consistency
- Good scalability
- Open-source solution without license costs
- Excellent documentation and community support
- Good integration into modern web applications

## Negative / Considerations

- Higher learning curve compared to SQLite
- Setup and administration are somewhat more complex
- Team members require basic knowledge of PostgreSQL and relational database design

---

# Decision

For the project **AutoTeile26**, **PostgreSQL** is selected as the database system.

PostgreSQL best fulfills the project requirements, especially regarding:

- transaction safety,
- consistent payment processing,
- multi-user operation,
- and relational data modeling.

Since the project processes payments via PayPal and orders must be stored reliably, a stable ACID-compliant database is required.

PostgreSQL provides the best overall solution and is therefore proposed as the preferred database system.