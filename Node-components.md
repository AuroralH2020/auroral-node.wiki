
Node contains multiple components:
- **AURORAL agent [REQUIRED]**
  - Custom component that hande all API requests and contains all logic.
- **Redis [REQUIRED]**
  - In-memory data store used for caching and persistance.
- **Nginx [REQUIRED]**
  - Proxy server handling request redirection to agent.
- **AURORAL gateway [REQUIRED]**
  - Java application handling commmunication over XMPP with AURORAL network.
- **Wothive + Triplestore [OPTIONAL]**
  - Semantic storage and semantic services. 
- **AURORAL DLT Client [OPTIONAL] [STILL UNAVAILABLE]**
  - Fabric hyperledger client.
- **Adapter [REQUIRED EXCEPT FOR TESTING]**
  - Connection to underlying smart infrastructure.
  - AURORAL will provide adapters for certain technologies.
  - Can be developed by the user.

WoT, DLT and adapter are under development and are not enabled or included by default.


TODO describe docker-compose files (after WoT changes)

<div align="right">
<a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-requirements">⬅️</a>
<div align="right">
<a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-script-installation">➡️</a>
</div>