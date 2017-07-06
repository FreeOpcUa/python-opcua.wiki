## Supported Features

| __**Service**__             |                            | Server               | Client               | Comment              |
|:----------------------------|:--------------------------------|:--------------------:|:--------------------:|:---------------------|
| Discovery       |                                 |                      |                      |                      |
|                             | FindServers()    |  :white_check_mark:  |   :white_check_mark:      |                      
|                             | GetEndpoints()   |   :white_check_mark: | :white_check_mark:   |                      |
|                             | RegisterServer()   |                      |                      |                      |
| Secure Channel  |                                 |                      |                      |                      |
|                             | OpenSecureChannel()             |                      |                      |                      |
|                             | CloseSecureChannel()            |                      |                      |                      |
| Session         |                                 |                      |                      |                      |
|                             | CreateSession()                 |                      |                      |                      |
|                             | CloseSession()                  |                      |                      |                      |
|                             | ActivateSession()               |                      |                      |                      |
|                             | Cancel()                        |                      |                      |                      |
| Node Management |                                 |                      |                      |                      |
|                             | AddNodes()                      |                      |                      |                      |
|                             | AddReferences()                 |                      |                      |                      |
|                             | DeleteNodes()                   |                      |                      |                      |
|                             | DeleteReferences()              |                      |                      |                      |
| View            |                                 |                      |                      |                      |
|                             | Browse()                        |                      |                      |                      |
|                             | BrowseNext()                    |                      |                      |                      |
|                             | TranslateBrowsePathsToNodeIds() |                      |                      |                      |
|                             | RegisterNodes()                 |                      |                      |                      |
|                             | UnregisterNodes()               |                      |                      |                      |
| Query           |                                 |                      |                      |                      |
|                             | QueryFirst()                    |                      |                      |                      |
|                             | QueryNext()                     |                      |                      |                      |
| Attribute       |                                 |                      |                      |                      |
|                             | Read()                          |                      |                      |                      |
|                             | Write()                         |                      |                      |                      |
|                             | HistoryRead()                   |                      |                      |                      |
|                             | HistoryUpdate()                 |                      |                      |                      |
| Method          |                                 |                      |                      |                      |
|                             | Call()                          |                      |                      |                      |
| MonitoredItems  |                                 |                      |                      |                      |
|                             | CreateMonitoredItems()          |                      |                      |                      |
|                             | DeleteMonitoredItems()          |                      |                      |                      |
|                             | ModifyMonitoredItems()          |                      |                      |                      |
|                             | SetMonitoringMode()             |                      |                      |                      |
|                             | SetTriggering()                 |                      |                      |                      |
| Subscription    |                                 |                      |                      |                      |
|                             | CreateSubscription()            |                      |                      |                      |
|                             | ModifySubscription()            |                      |                      |                      |
|                             | SetPublishingMode()             |                      |                      |                      |
|                             | Publish()                       |                      |                      |                      |
|                             | Republish()                     |                      |                      |                      |
|                             | DeleteSubscriptions()           |    |   |                      |
|                             | TransferSubscriptions()         | :new_moon:                     |   :new_moon:                   |                      |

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

