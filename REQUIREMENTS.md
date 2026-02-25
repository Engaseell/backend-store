# Project Requirements Documentation

## Database Schema

### 1. Users Table
| Column   | Type    | Description                |
|----------|---------|----------------------------|
| id       | serial  | Primary Key                |
| username | varchar | Unique username            |
| password | varchar | Hashed password (Security) |

### 2. Products Table
| Column   | Type    | Description                |
|----------|---------|----------------------------|
| id       | serial  | Primary Key                |
| name     | varchar | Product name               |
| price    | integer | Product price              |
| category | varchar | Product category (Optional)|

### 3. Orders Table
| Column   | Type    | Description                                |
|----------|---------|--------------------------------------------|
| id       | serial  | Primary Key                                |
| status   | varchar | Order status (active/complete)             |
| user_id  | bigint  | Foreign Key (References Users table)       |

### 4. Order_Products Table (Joining Table)
| Column     | Type    | Description                                |
|------------|---------|--------------------------------------------|
| id         | serial  | Primary Key                                |
| order_id   | bigint  | Foreign Key (References Orders table)      |
| product_id | bigint  | Foreign Key (References Products table)    |
| quantity   | integer | Number of items ordered                    |

---

## API Endpoints Documentation
- **Products**: Index, Show, and Create (Token Required).
- **Users**: Index, Show (Token Required), and Create.
- **Orders**: Current Order by User (Token Required).