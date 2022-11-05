The [Relay Bridge](https://github.com/Azure/azure-relay-bridge) is a new open-source utility that was released by Clemens Vasters the lead of the Azure Messaging Services. One of the interesting services from the Azure Messaging is Azure Relay. This service includes WCF Relay as well as Azure Hybrid Connections. Azure Hybrid connections (AKA Protocol Relay) can setup TCP sockets brokered via the Azure Service Bus. Using this has often required a lot of programming knowledge.  As such, recently, Clemens released the "Relay Bridge" utility to ease consumption.

Deploy Relay Bridge in a spoke vnet for the use-case of SSH/RDP connectivity as a start. If successful, we can bundle this into the ark client install to enable RDP/SSH connectivity. A much cheaper/simpler alternative, if hosted in an Azure function, to Azure Bastion host @ USD144mo.

```
          Home Network/Laptop│          │Private Network B
                             │          │
                             │          │
                             │          │
                   TCP:16161 │          │                    TCP:22
┌──────────┐      ┌────────┐ │          │   ┌────────┐    ┌────────────┐
│  Ark     │      │        │ │          │   │        │    │            │
│  Client  ├──────►azbridge├─┼──────┐ ┌─┼───►azbridge|    |  Linux     |
|          |      |        |        | |     |in spoke├────► Server     │
└──────────┘      └────────┘        │ │     └────────┘    └────────────┘
                                 ┌──▼─┴───┐
                                 │ TCP    |
                                 | Relay  │
                                 └────────┘
                                 Azure Relay
                                  Namespace
```
