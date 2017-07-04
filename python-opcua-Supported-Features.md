## Supported Features

| __**Service**__             |                                 | Server               | Client               | Comment              |
|:----------------------------|:--------------------------------|:--------------------:|:--------------------:|:---------------------|
| Discovery Service Set       |                                 |                      |                      |                      |
|                             | FindServers()                   |                      |                      |                      |
|                             | GetEndpoints()                  |                      |                      |                      |
|                             | RegisterServer()                |                      |                      |                      |
| Secure Channel Service Set  |                                 |                      |                      |                      |
|                             | OpenSecureChannel()             |                      |                      |                      |
|                             | CloseSecureChannel()            |                      |                      |                      |
| Session Service Set         |                                 |                      |                      |                      |
|                             | CreateSession()                 |                      |                      |                      |
|                             | CloseSession()                  |                      |                      |                      |
|                             | ActivateSession()               |                      |                      |                      |
|                             | Cancel()                        |                      |                      |                      |
| Node Management Service Set |                                 |                      |                      |                      |
|                             | AddNodes()                      |                      |                      |                      |
|                             | AddReferences()                 |                      |                      |                      |
|                             | DeleteNodes()                   |                      |                      |                      |
|                             | DeleteReferences()              |                      |                      |                      |
| View Service Set            |                                 |                      |                      |                      |
|                             | Browse()                        |                      |                      |                      |
|                             | BrowseNext()                    |                      |                      |                      |
|                             | TranslateBrowsePathsToNodeIds() |                      |                      |                      |
|                             | RegisterNodes()                 |                      |                      |                      |
|                             | UnregisterNodes()               |                      |                      |                      |
| Query Service Set           |                                 |                      |                      |                      |
|                             | QueryFirst()                    |                      |                      |                      |
|                             | QueryNext()                     |                      |                      |                      |
| Attribute Service Set       |                                 |                      |                      |                      |
|                             | Read()                          |                      |                      |                      |
|                             | Write()                         |                      |                      |                      |
|                             | HistoryRead()                   |                      |                      |                      |
|                             | HistoryUpdate()                 |                      |                      |                      |
| Method Service Set          |                                 |                      |                      |                      |
|                             | Call()                          |                      |                      |                      |
| MonitoredItems Service Set  |                                 |                      |                      |                      |
|                             | CreateMonitoredItems()          |                      |                      |                      |
|                             | DeleteMonitoredItems()          |                      |                      |                      |
|                             | ModifyMonitoredItems()          |                      |                      |                      |
|                             | SetMonitoringMode()             |                      |                      |                      |
|                             | SetTriggering()                 |                      |                      |                      |
| Subscription Service Set    |                                 |                      |                      |                      |
|                             | CreateSubscription()            |                      |                      |                      |
|                             | ModifySubscription()            |                      |                      |                      |
|                             | SetPublishingMode()             |                      |                      |                      |
|                             | Publish()                       |                      |                      |                      |
|                             | Republish()                     |                      |                      |                      |
|                             | DeleteSubscriptions()           |                      |                      |                      |
|                             | TransferSubscriptions()         |                      |                      |                      |

|                             |                                 |                      |                      |                      |
|:----------------------------|:--------------------------------|:--------------------:|:--------------------:|:---------------------|
| __**Transport Protocol**__  |                                 |                      |                      |                      |
| **Transport**               |                                 | **Server**           | **Client**           | **Comment**          |
|                             | UA-TCP UA-SC UA Binary          |                      |                      | OPC.TCP - Binary     |
|                             | SOAP-HTTP WS-SC UA Binary       |                      |                      | HTTP/HTTPS - Binary  |
|                             | SOAP-HTTP WS-SC UA XML          |                      |                      |                      |
|                             | SOAP-HTTP WS-SC UA XML-UA Binary|                      |                      |                      |
| __**Security Policies**__   |                                 |                      |                      |                      |
| **Policy**                  |                                 | **Server**           | **Client**           | **Comment**          |
|                             | None                            |                      |                      |                      |
|                             | Basic128Rsa15                   |                      |                      |                      |
|                             | Basic256                        |                      |                      |                      |
|                             | Basic256Sha256                  |                      |                      |                      |
| **Authentication**          |                                 | **Server**           | **Client**           | **Comment**          |
|                             | Anonymous                       |                      |                      |                      |
|                             | User Name Password              |                      |                      |                      |
|                             | X509 Certificate                |                      |                      |                      |
|                             | Cancel()                        |                      |                      |                      |


|                                        |                          |                    |
|----------------------------------------|:------------------------:|--------------------|
| __**Server Profiles**__                | **Status**               | **Comment**        |
| Core Server                            |                         | |
| Data Access Server                     |                         | |
| Embedded Server                        |                         | |
| Nano Embedded Device Server            |                         | |
| Micro Embedded Device Server           |                         | |
| Standard DataChange Subscription Server|                         | |
| Standard Event Subscription Server     |                         | |
| Standard UA Server                     |                         | |
| Redundancy Transparent Server          |                         | |
| Redundancy Visible Server              |                         | |
| Node Management Server                 |                         | |
| Auditing Server                        |                         | |
| Complex Type Server                    |                         | |
| __**Client Facets**__                  |                         | |
| Base Client Behaviour                  |                         | |
| AddressSpace Lookup                    |                         | |
| Attribute Read                         |                         | |
| DataChange Subscription                |                         | |
| DataAccess                             |                         | |
| Discovery                              |                         | |
| Event Subscription                     |                         | |
| Method call                            |                         | |
| Historical Access                      |                         | |
| Advanced Type                          |                         | |
| Programming                            |                         | |
| Auditing                               |                         | |
| Redundancy                             |                         | |

