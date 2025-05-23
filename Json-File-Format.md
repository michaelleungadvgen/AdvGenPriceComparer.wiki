

# File Formats for Price Tracking Project

## 1. **Discovery.json**
The `Discovery.json` file is a list of servers actively sharing price information. It serves as a decentralized way to discover servers in the peer-to-peer network. This file is crucial for clients and other servers to locate and connect with peers, whether they're running a full P2P node or simply hosting static price data.

### Example Format:
```json
[
    {
        "id": "fullpeer-server-au-001",
        "type": "full_peer",
        "address": "[https://fullpeer1.example.com](https://fullpeer1.example.com)",
        "location": "Australia",
        "last_seen": "2024-09-23T12:00:00Z",
        "description": "Primary full P2P node in Brisbane"
    },
    {
        "id": "static-data-us-west-001",
        "type": "static_peer",
        "address": "[https://staticdata.us-west.com/prices/](https://staticdata.us-west.com/prices/)",
        "location": "USA",
        "last_updated": "2024-09-22T10:30:00Z",
        "description": "Community-hosted static price data for US region"
    }
]
```
### Fields:
- **`id`** (String, Required): A unique identifier for the server. This could be a UUID, a hash of its address, or a similar globally unique string.
- **`type`** (String, Required): Defines the operational mode of the server. It can be one of two values:
    - **`"full_peer"`**: Indicates a server running the full AdvGenPriceComparer server software, participating in the P2P network, and capable of actively discovering other peers via the Distributed Hash Table (DHT). These servers maintain real-time connections and exchange data dynamically.
    - **`"static_peer"`**: Indicates a server hosting `records.json` (and potentially its own `Discovery.json` or `servers.json`) on a static web server. These peers provide data via simple HTTP GET requests and do not actively participate in real-time P2P discovery.
- **`address`** (String, Required): The base URL or network address where the client or another server can access information from this peer.
    - For `full_peer` types, this is the endpoint for their API or P2P connection.
    - For `static_peer` types, this is the base URL where `price.json` (e.g., `https://staticdata.mywebsite.com/prices/price-{timestamp}.json`) and potentially other related files are hosted.
- **`location`** (String, Optional): The geographical location of the server, which can assist clients in finding geographically relevant data.
- **`last_seen`** (String, Optional for `full_peer`): A timestamp (ISO 8601 format, e.g., `YYYY-MM-DDTHH:MM:SSZ`) indicating the last time this `full_peer` was actively detected or communicated with by another peer. This helps in identifying active nodes.
- **`last_updated`** (String, Optional for `static_peer`): A timestamp (ISO 8601 format) indicating the last time the `price.json` (or other relevant data) on this `static_peer` was updated. This helps clients determine data freshness.
- **`description`** (String, Optional): A human-readable description of the server, its purpose, or the entity hosting it.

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
## 4. **records.json**
The `records.json` file serves as a manifest or index of available `price-{timestamp}.json` files hosted by a particular **`static_peer`**. This allows clients to efficiently discover all historical price data available from a given static source without having to guess file names.

### Example Format:
```json
{
    "generated_at": "2024-05-23T10:34:41Z",
    "price_records": [
        "price-2024-09-23T12-00-00Z.json",
        "price-2024-09-22T10-30-00Z.json",
        "price-2024-09-21T08-00-00Z.json"
    ]
}
```
### Fields:
- **`generated_at`**: (String, Required) A timestamp (ISO 8601 format) indicating when this `records.json` file itself was last generated or updated.
- **`price_records`**: (Array of Strings, Required) A list of filenames (relative to the `address` of the `static_peer` in `Discovery.json`) for all available `price-{timestamp}.json` files.

## 5. **price-{timestamp}.json**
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

