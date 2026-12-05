# ShopSphere Database

ShopSphere uses PostgreSQL as its relational database for storing application data.

## Database Configuration

| Setting | Value |
|---|---|
| Database | shopsphere |
| Username | shopsphere |
| Port | 5432 |
| Database Engine | PostgreSQL 16 |

## Initialization

The `init.sql` file contains the SQL statements used to initialize the ShopSphere database.

It creates the required database tables and inserts initial application data used by the microservices.

## Database Tables

- `products`
- `orders`
- `payments`
- `order_number_seq`

## Kubernetes Deployment

PostgreSQL is deployed in the `shopsphere` namespace using Helm.

Database credentials are managed through a Kubernetes Secret and are not committed to this repository.
