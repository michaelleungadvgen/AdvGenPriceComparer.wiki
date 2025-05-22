# Server Discovery in AdvGenPriceComparer

In the **AdvGenPriceComparer** project, a core principle is **decentralization and transparency**. To achieve this, we leverage a **peer-to-peer (P2P) network** for server discovery, ensuring that pricing information remains accessible and verifiable without relying on a central authority. This page outlines how servers are discovered and how pricing data flows within this distributed system.

---

## The Role of the P2P Network in Discovery

Our pricing data is hosted on individual servers, which collectively form a **P2P network**. This network is not just for data exchange but also for the **discovery of other active pricing servers**. Each server acts as both a client and a host, capable of serving pricing information and discovering new peers.

---

## Client-Side Initial Discovery

For a client application (e.g., the **WinUI** or **Blazor Web App**) to begin tracking and querying price information, it needs a starting point. Clients will be configured with an **initial, pre-defined list of known server addresses**. This list serves as the **bootstrap mechanism** for entering the P2P network.

When a client launches:

- It attempts to connect to the servers on its initial list.
- Upon successful connection to any of these initial servers, the client can then query for pricing data.
- Crucially, these connected servers will also provide the client with a list of other known active servers within the P2P network.  
  This allows the client to expand its knowledge of available data sources beyond its initial list.

---

## Server-Side Information Exchange

The servers themselves are constantly engaged in a **discovery and information exchange process** within the P2P network. This ensures that the network remains robust and up-to-date with available pricing data.

### Key aspects of server-side exchange:

- **Peer Handshaking**: When a server connects to another peer, they exchange information about their known active peers and the pricing data they host.
- **Data Synchronization**: Servers periodically synchronize pricing data with their peers.  
  This ensures that even if a client connects to a different server, they will eventually receive consistent and up-to-date information.
- **Redundancy and Resilience**: The P2P nature means that if one server goes offline, clients can discover and connect to other available servers.  
  New servers can join the network and quickly become integrated by connecting to existing peers.

---

## Distributed Hash Table (DHT) for Server Discovery

To further enhance the **efficiency and scalability** of server discovery, especially as the network grows, servers will utilize a **Distributed Hash Table (DHT)**.  
A DHT provides a decentralized lookup service, allowing any server to find the network address of another server by querying a unique identifier.

### How the DHT will function for server discovery:

- **Self-Registration**: Each server, upon joining the network, will register its unique identifier  
  (e.g., a hash of its network address or a generated GUID) and its current network address with the DHT.  
  This registration process involves communicating with a subset of known DHT nodes, which then propagate this information throughout the distributed table.

- **Peer Lookup**: When a server needs to discover new peers or locate a specific server  
  (e.g., to request specific pricing data), it can query the DHT using a relevant identifier.  
  The DHT will then direct the querying server to the appropriate peer(s).

- **Dynamic Updates**: The DHT will be designed to handle dynamic changes in the network, such as servers joining or leaving.  
  Servers will periodically re-register their presence, and the DHT will have mechanisms to prune inactive entries.

- **Complementary to Handshaking**: The DHT will complement the existing peer handshaking mechanism.  
  While handshaking allows for direct peer-to-peer exchange of known active servers,  
  the DHT provides a more structured and scalable way to discover servers across the entire network—  
  especially for initial broad discovery or when a server needs to find a peer it doesn't already know about.

---

## Conclusion

By implementing this **P2P server discovery mechanism**, augmented by a **Distributed Hash Table**,  
we aim to build a **highly resilient, transparent, and community-driven system** that empowers consumers with **verifiable price change information**.
