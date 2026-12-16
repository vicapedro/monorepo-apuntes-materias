```mermaid
architecture-beta
    service Internet(cloud)
    group redA[192.168.1.0]
    
    service server(server)[Server] in redA
    service router(logos:carbon:router)[router] in redA
    service switch[switch] in redA
    service pc[pc] in redA

    Internet:B -- T:router
    router:B -- T:switch
    switch:B -- T:pc
    switch:B -- T:server

    align row server pc
```