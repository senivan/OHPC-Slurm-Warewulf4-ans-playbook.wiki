## 1. Add node
To add the node first we add it to Warewulf provisioning using the next command
```bash
wwctl node add --image=rocky-9 --profile=nodes --netname=default --ipaddr="future ip address" --hwaddr="mac adress" "name for the node"
```
And rebuild the overlays
```bash
wwctl overlay build
wwctl configure --all
```

Then we need to add the new node in the `/etc/slurm/slurm.conf`
Look for line like `NodeName=...`
After it you can add your own line similar to the previous that describes the node processing power. Line format: [Slurm Docs](https://slurm.schedmd.com/slurm.conf.html#SECTION_NODE-CONFIGURATION)

After this node should work like others

## 2. Add a user
To only add user for slurm jobs:
```bash
useradd -m "username"
wwctl overlay build
```
Give some time(~5 minutes) for the changes to propagate, and you should be able to run jobs with the new user.
