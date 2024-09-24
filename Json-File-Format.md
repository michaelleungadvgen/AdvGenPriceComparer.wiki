Here’s a structure for your GitHub project wiki page explaining the file formats:

---

# File Formats for Price Tracking Project

## 1. **Discovery.json**
The `Discovery.json` file is a list of servers that are actively sharing price information. It serves as a decentralized way to discover servers in the peer-to-peer network.

### Example Format:
```json
[
    {
        "server": "http://server1.example.com",
        "location": "Australia",
        "lastUpdated": "2024-09-23T12:00:00Z"
    },
    {
        "server": "http://server2.example.com",
        "location": "USA",
        "lastUpdated": "2024-09-22T10:30:00Z"
    }
]
```

### Fields:
- **server**: The server URL sharing the price information.
- **location**: The geographical location of the server.
- **lastUpdated**: The last time the server information was updated.

---

## 2. **Shop.json**
The `Shop.json` file contains information about stores selling specific products. It helps link product data to physical or online stores.

### Example Format:
```json
[
    {
        "shopID": "12345",
        "shopName": "Supermarket ABC",
        "location": "123 Main St, Brisbane, Australia",
        "contact": "1234-567-890"
    },
    {
        "shopID": "67890",
        "shopName": "Supermarket XYZ",
        "location": "456 Market St, Sydney, Australia",
        "contact": "9876-543-210"
    }
]
```

### Fields:
- **shopID**: Unique identifier for the store.
- **shopName**: Name of the store.
- **location**: Address or geographical location of the store.
- **contact**: Contact details for the store.

---

## 3. **Goods.json**
The `Goods.json` file contains detailed information about the products being tracked, such as product name, description, and category.

### Example Format:
```json
[
    {
        "productID": "001",
        "productName": "Milk 1L",
        "category": "Dairy",
        "brand": "Brand A",
        "description": "Full cream milk, 1 litre"
    },
    {
        "productID": "002",
        "productName": "Bread",
        "category": "Bakery",
        "brand": "Brand B",
        "description": "Whole wheat bread, 500g"
    }
]
```

### Fields:
- **productID**: Unique identifier for the product.
- **productName**: Name of the product.
- **category**: Category of the product (e.g., Dairy, Bakery).
- **brand**: Brand name of the product.
- **description**: A brief description of the product.

---

## 4. **price-{timestamp}.json**
The `price-{timestamp}.json` file contains the actual price information of products, along with the time the price was recorded.

### Example Format:
```json
{
    "timestamp": "2024-09-23T12:00:00Z",
    "prices": [
        {
            "shopID": "12345",
            "productID": "001",
            "price": 2.50,
            "currency": "AUD"
        },
        {
            "shopID": "67890",
            "productID": "002",
            "price": 3.20,
            "currency": "AUD"
        }
    ]
}
```

### Fields:
- **timestamp**: The date and time when the price information was recorded.
- **prices**: A list of price data for each product in various stores.
  - **shopID**: The store ID (matches `Shop.json`).
  - **productID**: The product ID (matches `Goods.json`).
  - **price**: The price of the product.
  - **currency**: The currency in which the price is listed.

---

