#temp stuff until I get my cluster back up

Use this for now to get me my flows

```
# from a1.docs <or where ever node-red is running>
[vagrant@a1 tmp]$ docker cp [container-id]:/usr/src/app/flows.json /tmp

# from git bash
$ cd ~/git-repos/demo-node-red-on-dcos/mkContainers/noderedsvr/noderedcfg 

$ scp vagrant@a1.dcos:/tmp/flows.json .
vagrant@a1.dcos's password:

```

