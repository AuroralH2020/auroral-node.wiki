The Node client provides a CLI script that allows to install the software in few easy steps. It also provides support to perform some common tasks.

There is script *node_cli* for simplifying installation. It will asks you questions and fill *.env* file properly. 
Based on you answers proper components will be activated. If you change your decision later, you can change these settings manually in <a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-configuration">Node configuration</a>

### Useful parameters ###
There are multiple parameters which are described in scripts help:
`./node_cli.sh -h ` 

**Update images**
- Docker will by default download images once. If you want to update images, you can run `./node_cli.sh -u`

**Reset node**
- `./node_cli -r` will reset all locally saved data (Except back up, see below). Use only if you want to remove or migrate the node. Afterwards it is still needed to remove node in Auroral NM, unless you only plan to migrate the node to a different machine.

**Backup and restore**
Enables the migration of the node to a different machine or just to keep your data safe in case of docker issues.
- `./node_cli -b` will back up your data to a compressed file.
- `./node_cli -a` will restore your data to a docker named volume. 

<div align="right">
<a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-requirements">⬅️</a>
<div align="right">
<a href="https://github.com/AuroralH2020/auroral-node/wiki/Node-manual-installation">➡️</a>
</div>