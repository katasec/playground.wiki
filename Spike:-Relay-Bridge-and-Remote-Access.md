Deploy [Relay Bridge](https://github.com/Azure/azure-relay-bridge) in a spoke vnet and attempt SSH/RDP connectivity. If amenable, we can bundle this into the ark client install to enable RDP/SSH connectivity:

```
            Private Network A│          │Private Network B
                             │          │
                             │          │
                             │          │
                   TCP:16161 │          │                    TCP:16161
┌──────────┐      ┌────────┐ │          │   ┌────────┐    ┌────────────┐
│  Ark     │      │        │ │          │   │        │    │            │
│  Client  ├──────►azbridge├─┼──────┐ ┌─┼───►azbridge├────► Database   │
│          │      │        │ │      │ │ │   │        │    │            │
└──────────┘      └────────┘        │ │     └────────┘    └────────────┘
                                 ┌──▼─┴───┐
                                 │ Per    |
                                 |Account │
                                 └────────┘
                                 Azure Relay
                                  Namespace
```
