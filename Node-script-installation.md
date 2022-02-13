There is script *nodeLauncher.sh* for simplifying installation. It will asks you questions and fill *.env* file properly. 
Based on you answers proper components will be activated. If you change your decision later, you can change these settings manually in <a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-configuration">Node configuration</a>

### Usefull parameters ###
There are multiple parameters which are described in scripts help:
`./nodeLauncher.sh -h ` 

**Update images**
- Docker will by default download images once. If you want to update images, you can run `./nodeLauncher.sh -u`

**Reset node**
- `./nodeLauncher.sh -r` will reset all locally saved data. Use only if you want to remove node. Afterwards it is still needed to remove node in Auroral NM.

**HTTP basic auth credentials**
- `./nodeLauncher.sh -a  <username>` add user credentials 
- `./nodeLauncher.sh -d  <username>` delete user credentials 

<div align="right">
<a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-requirements">⬅️</a>
<div align="right">
<a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-manual-installation">➡️</a>
</div>