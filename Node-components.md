This page links the architectural components with the actual software services available in the Node. The components are in different stages of maturity, being some of them popular and reliable opensource services, others AURORAL developed and already stable and finally some still under development and planned to be integrated in the future.

Therefore the Node functionalities will increase in the future and development effort is ongoing. 

- **AURORAL agent [STABLE] [BVR]**
  - Custom component that hande all API requests and contains all logic.
  - [Github](https://github.com/AuroralH2020/auroral-node-agent)
- **Redis [STABLE] [Open Source]**
  - In-memory data store used for caching and persistance.
  - [Official Site](https://redis.io)
- **Nginx [STABLE] [Open source]**
  - Proxy server handling request redirection to agent.
  - [Official Site](https://nginx.org/en/)
- **AURORAL gateway [STABLE] [BVR]**
  - Java application handling commmunication over XMPP with AURORAL network.
  - [Github](https://github.com/AuroralH2020/auroral-gateway)
- **Wothive Directory [STABLE] [UPM]**
  - Semantic storage and semantic services.
  - [Github](https://github.com/oeg-upm/wot-hive)
- **Triplestore Jena Fuseki [STABLE] [Open Source]**
  - Semantic data storage
  - [Official Site](https://jena.apache.org/documentation/fuseki2/)
- **AURORAL DLT Client [UNDER DEVELOPMENT] [CERTH]**
  - Fabric hyperledger client.
- **AURORAL Shacl shapes service [UNDER DEVELOPMENT] [UPM]**
  - Data validation.
- **AURORAL ODRL service [UNDER DEVELOPMENT] [UPM]**
  - Additional privacy for the WoT.
- **Adapter [UNDER DEVELOPMENT]**
  - BVR and UPM will provide generic and semantic adapters
  - Other consortium members adapters [TBD]
  - Third parties adapters [TBD]
  - Connection to underlying smart infrastructure.
  - Can be developed by the user.

<div align="right">
<a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-overview">⬅️</a>
<a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-installation">➡️</a>
</div>