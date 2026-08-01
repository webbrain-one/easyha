

easyha
======

Isolates business logic from HA basic functions, and monitors different types of software by using a generic API. Meanwhile, it uses a ZooKeeper cluster deployed across multiple data centers to ensure data security and reliability.

## Overall Architecture
### Manager
The main functional module of EasyHA. It initializes business-related information that needs to be monitored from ZooKeeper, and manages multiple businesses and their configuration information.
### Service
Represents the mapping of an actual business in EasyHA. It contains business configuration information and a list of resources. It periodically checks the availability of business-related resources and invokes specific strategy interfaces to recover abnormal resources.
Different types of software are managed by different strategies. Strategies need to implement specified interfaces to monitor specific software. The Service monitors different types of software through these interfaces.
### Node
Contains status information for a specific resource within a business.
### ZooKeeper
Contains EasyHA's status data, lock data, and Service resource data.

### Directory Structure

> /rediscluster ------------- Root directory of HA

> /config	   ------------- System configuration items of HA

> /lock      ------------- HA lock information. The HA instance that acquires the lock provides the service, while others remain in standby.

> /serviceID ------------ Corresponds to a Service object. The value is the Business ID from the DB Product Unit Management in the Dynamic Platform Management Center.

>> /online		-------- List of resources currently online and providing services
			 
>> /offline    -------- List of resources that are faulty and unable to provide services
			 
>> /initialize -------- List of resources pending initialization for monitoring
			 
>> /ip:port	-------- Corresponds to a Node instance


## Strategy
By implementing different Strategy interfaces, EasyHA can monitor and handle failover for various software.

The Strategy interface includes the following methods:

void addNode(Node node);   // Add a Node to be monitored to the service

void removeNode(Node node);   // Remove a Node from the monitoring list

Node getNode(String id);   // Retrieve a Node by ID

Set<Node> listNode();    // List all Nodes in this service

void build();    // Initialize the service

void discover();     // Define methods for discovering new nodes

boolean check();    // Periodically check nodes

void failover(Node node);    // Rules for handling faulty nodes discovered during check
