## 1. **Discovery Server**
The Discovery Server hosts a file that contains details of peer servers and the URLs to access their data files. Its primary role is to facilitate the discovery of other servers in the network.

### Responsibilities:
- Provides information on peer servers.
- Maintains a list of servers and the URLs for their hosted data.

## 2. **Data Server**
The Data Server is responsible for hosting the pricing data files. These files include detailed pricing information that can be accessed by other servers and clients in the network.

### Responsibilities:
- Hosts price information data files.
- Provides access to pricing data for clients and other servers.

## 3. **Query Server**
The Query Server is designed to contain pricing information and offer query services. Clients can send requests to this server to retrieve specific pricing details.

### Responsibilities:
- Holds the pricing data for queries.
- Responds to client queries for price information.
- Interacts with clients and provides requested pricing data.

## 4. **Clients**
Clients can be mobile applications, Windows applications, or web applications. Their role is to interact with the servers to retrieve price information and display it to the user.

### Responsibilities:
- Fetches server details from the Discovery Server.
- Sends queries to the Query Server for retrieving price data.
- Displays pricing information to users in an intuitive interface.

---

This structure provides an organized overview of how the different components of your system interact with one another, helping developers and contributors understand the project's architecture.