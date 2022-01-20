## Trobleshooting ##
- message `Warn UNAUTHORIZED`
    - Check that correct AGID is in GatewayConfig.xml and .env file
    - Check that gateway/keystore/platform-pubkey.pem is properly copied to Auroral NM 
- message `Permission denied`: there is a problem with permissions on Linux machines. You have to change permission to 777
  - *chmod -R 777 ./nginx*
  - *chmod -R 777 ./gateway*
  - *chmod -R 777 ./redis*
- Objects are returing weird value:
    - check if you are not using dummy mode

<div align="right">
<a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-manual-configuration">⬅️</a>
<div align="right">
<a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-agentApi">➡️</a>
</div>