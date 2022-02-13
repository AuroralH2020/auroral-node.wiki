
The node can be configured and run following the instructions below:

Docker-compose is the preferred deployment method

**CURRENTLY NOT POSSIBLE**

The manual installation support is not available at the moment, more comprehensive instructions will be made available once all the node components are developed.

### Old instructions

1. Create new *Access Point* in AURORAL neighborhood manager, Access Point section. An Access Point is an AURORAL node identity.
2. Create your *.env* configuration file based on *env.example*.
   -  Create .env file in the root directory and add:
      -  *GTW_ID* from AURORAL neighborhood manager, Access Point *AGID*.
      -  *GTW_PWD* defined in AURORAL neighborhood manager
3.  Update `<platformSecurity><identity>` tag in `gateway/GatewayConfig.xml` with your generated *AGID*, identity obtained in Neighbourhood Manager
4.  Generate certificate pair with script `./gateway/keystore/genkeys.sh` and copy content of *platform-pubkey.pem* to Neighbourhood Manager.
    - Go to Neighbourhood Manager -> Access Point section
    - Click on the *KEY* button next to your Access Point
    - Replace the contents with your *platform-pubkey.pem*. Copy all text including initial and final headers.
5.  Copy proper docker-compose image from docker-compose folder. Described in <a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-components">Node components</a>
6.  Create folders *agent/imports* and *agent/exports* under root folder [OPTIONAL]
    - mkdir agent
    - mkdir imports exports
    - Necessary backup and restore functionality using filesystem.
7.  Configure an adapter (configuration is described in <a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-configuration">Node configuration</a>)
8.  Run *docker-compose up -d*

<div align="right">
<a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-script-installation">⬅️</a>
<a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-configuration">➡️</a>
</div>