# Install DCOS on Vagrant

For detail instructions see https://dcos.io/docs/1.7/administration/installing/local/

If needed:

* Install vagrant
* Install git 
* Do the following setup
 
```
#Close the vagrant dcos repo
$ cd ~/git-repors
$ git clone https://github.com/dcos/dcos-vagrant

# copy the DCOS install into the dcos-vagrant folder:
$ cd ~/git-repos/dcos-vagrant
$ curl -O https://downloads.dcos.io/dcos/EarlyAccess/dcos_generate_config.sh

# give your user full access to the hosts file to prevent pop-ups
# install hostmanager
$ vagrant plugin install vagrant-hostmanager

# vim aegExport-for-VagrantConfig.sh
#!/bin/bash
export DCOS_CONFIG_PATH=etc/config-1.7.yaml

# then source the file
$ chmod +x aegExport-for-VagrantConfig.sh
$ . ./aegExport-for-VagrantConfig.sh

```

edit the **VagrantConfig.yaml** file and make look like the following:
```
m1:
  ip: 192.168.65.90
  cpus: 2
  memory: 1024
  type: master
m2:
  ip: 192.168.65.95
  cpus: 2
  memory: 1024
  type: master
m3:
  ip: 192.168.65.101
  cpus: 2
  memory: 1024
  type: master
a1:
  ip: 192.168.65.111
  cpus: 4
  memory: 4096
  memory-reserved: 512
  type: agent-private
a2:
  ip: 192.168.65.121
  cpus: 4
  memory: 1536
  memory-reserved: 512
  type: agent-private
a3:
  ip: 192.168.65.131
  cpus: 4
  memory: 1536
  memory-reserved: 512
  type: agent-private
a4:
  ip: 192.168.65.141
  cpus: 4
  memory: 1536
  memory-reserved: 512
  type: agent-private
a5:
  ip: 192.168.65.151
  cpus: 4
  memory: 1536
  memory-reserved: 512
  type: agent-private
a6:
  ip: 192.168.65.161
  cpus: 4
  memory: 1536
  memory-reserved: 512
  type: agent-private
p1:
  ip: 192.168.65.60
  cpus: 2
  memory: 2048
  memory-reserved: 512
  type: agent-public
  aliases:
  - spring.acme.org
  - oinker.acme.org
p2:
  ip: 192.168.65.70
  cpus: 2
  memory: 1024
  memory-reserved: 512
  type: agent-public
p3:
  ip: 192.168.65.80
  cpus: 2
  memory: 1024
  memory-reserved: 512
  type: agent-public
boot:
  ip: 192.168.65.50
  cpus: 2
  memory: 1024
  type: boot
```

# vagrant up!

```
vagrant up m1 a1 a2 a3 p1 boot
```

# Get repo  

First time do this on workstation...
```
### CODE
$ cd ~/git-repos/demo-node-red-on-dcos
$ git clone https://github.com/tonygilkerson/demo-node-red-on-dcos.git demo-node-red-on-dcos

### WIKE
$ cd ~/git-repos/demo-node-red-on-dcos
$ git clone https://github.com/tonygilkerson/demo-node-red-on-dcos.wiki.git demo-node-red-on-dcos.wiki
```

otherwise just do this...
```
$ cd ~/git-repos/demo-node-red-on-dcos
````

# Build Containers

login into boot to docker
```
$ ssh docker@192.168.99.100
docker@192.168.99.100's password:
                        ##         .
                  ## ## ##        ==
               ## ## ## ## ##    ===
           /"""""""""""""""""\___/ ===
      ~~~ {~~ ~~~~ ~~~ ~~~~ ~~~ ~ /  ===- ~~~
           \______ o           __/
             \    \         __/
              \____\_______/
 _                 _   ____     _            _
| |__   ___   ___ | |_|___ \ __| | ___   ___| | _____ _ __
| '_ \ / _ \ / _ \| __| __) / _` |/ _ \ / __| |/ / _ \ '__|
| |_) | (_) | (_) | |_ / __/ (_| | (_) | (__|   <  __/ |
|_.__/ \___/ \___/ \__|_____\__,_|\___/ \___|_|\_\___|_|
Boot2Docker version 1.11.2, build HEAD : a6645c3 - Wed Jun  1 22:59:51 UTC 2016
Docker version 1.11.2, build b9f10c9
docker@boot2docker:~$
```

Make RabbitMQ Container
```
$ cd /c/Users/tonyg/git-repos/demo-node-red-on-dcos/mkContainers/rabbitmq/

$ docker build -t tonygilkerson/rabbitmqsvr:v1 .
$ docker push tonygilkerson/rabbitmqsvr:v1

# verify...
$ docker run --hostname demo-host --name demo-rabbit -e RABBITMQ_DEFAULT_VHOST=demo-vhost -p 156
72:15672 -p 5672:5672 -p 25672:25672 tonygilkerson/rabbitmqsvr:v1
```

Make Node-Red Container
```
$ cd /c/Users/tonyg/git-repos/demo-node-red-on-dcos/mkContainers/noderedsvr/

$ docker build -t tonygilkerson/noderedsvr:v1 .
$ docker push tonygilkerson/noderedsvr:v1

# verify...
$ docker run --name demo-nodered -p 1880:1880 tonygilkerson/noderedsvr:v1
```


# Create RabbitMQ task

```
{
  "id": "/rabbitmq",
  "cmd": null,
  "cpus": 0.5,
  "mem": 250,
  "disk": 0,
  "instances": 1,
  "container": {
    "type": "DOCKER",
    "volumes": [],
    "docker": {
      "image": "tonygilkerson/rabbitmqsvr:v1",
      "network": "BRIDGE",
      "portMappings": [
        {
          "containerPort": 15672,
          "hostPort": 0,
          "servicePort": 10000,
          "protocol": "tcp",
          "labels": {}
        },
        {
          "containerPort": 5672,
          "hostPort": 0,
          "servicePort": 10002,
          "protocol": "tcp",
          "labels": {}
        },
        {
          "containerPort": 25672,
          "hostPort": 0,
          "servicePort": 10003,
          "protocol": "tcp",
          "labels": {}
        }
      ],
      "privileged": false,
      "parameters": [
        {
          "key": "hostname",
          "value": "demo-host"
        },
        {
          "key": "name",
          "value": "demo-rabbit"
        }
      ],
      "forcePullImage": false
    }
  },
  "env": {
    "RABBITMQ_DEFAULT_VHOST": "demo-vhost"
  },
  "labels": {
    "HAPROXY_GROUP": "external, internal"
  },
  "portDefinitions": [
    {
      "port": 10000,
      "protocol": "tcp",
      "labels": {}
    },
    {
      "port": 10001,
      "protocol": "tcp",
      "labels": {}
    },
    {
      "port": 10002,
      "protocol": "tcp",
      "labels": {}
    }
  ]
}

This is similar to the following docker command:
$ docker run --hostname demo-host
  --name demo-rabbit
  -e RABBITMQ_DEFAULT_VHOST=demo-vhost
  -p 15672:15672 -p 5672:5672 -p 25672:25672
  tonygilkerson/rabbitmqsvr:v1

```

# Create Node-RED server task
```
{
  "id": "/noderedsvr",
  "cmd": null,
  "cpus": 0.5,
  "mem": 250,
  "disk": 0,
  "instances": 1,
  "container": {
    "type": "DOCKER",
    "volumes": [],
    "docker": {
      "image": "tonygilkerson/noderedsvr:v1",
      "network": "HOST",
      "portMappings": [
        {
          "containerPort": 1880,
          "hostPort": 0,
          "servicePort": 10004,
          "protocol": "tcp",
          "labels": {}
        }
      ],
      "privileged": false,
      "parameters": [],
      "forcePullImage": false
    }
  },
  "labels": {
    "HAPROXY_GROUP": "external, internal"
  },
  "portDefinitions": [
    {
      "port": 10004,
      "protocol": "tcp",
      "labels": {}
    }
  ]
}


This is similar to the following docker command:
docker run -it --rm -p 1880:1880 tonygilkerson/noderedsvr:v1
```

# Install marathon-lb

Install marathon-lb as an external LB, this will take about 3 minutes.  For more detail see detail instruction at: https://docs.mesosphere.com/1.7/usage/service-discovery/marathon-lb/usage/

```
$ dcos package install marathon-lb
```

***** todo left off here ******

## Verify
To check that marathon-lb is working; find the IP for your public node and navigate to

```
http://<public agent ip>:9090/haproxy?stats     
# such as...
http://p1.dcos:9090/_haproxy_health_check
http://p1.dcos:9090/haproxy?status
```

[[images/haproxy-health-check.PNG]]

Note: Not using an internal load balancer for this project, but did for the ppongsvr project.  See the ppongsvr wiki for more detail (https://github.com/tonygilkerson/demo-node-ping-pong/wiki/demo).










***

# ---- backup stuff DELETE me when not neede ---------------

docker@default:~$ docker run  --hostname my-rabbit --name some-rabbit -e RABBITMQ_DEFAULT_VHOST=my_vhost -p 15672:15672 -p 5672:5672 -p 25672:25672 rabbitmq:3-management

A amqp receive node that worked

192.168.99.100:5672
read from: queue
q name: aegQ
topic is blank
virtual host: my_vhost





# Build ppongsvr Container (todo fix text)


$ ssh docker@192.168.99.100
$ cd /c/tonyg/git-repos/demo-node-red-on-dcos/mkContainers/noderedsvr


Note, currently doing build on boot2docker VM.  Native docker is coming to Windows soon :-)

```
tonyg@ADMINIB-H00357J MINGW64 ~/git-repos/demo-node-ping-pong/mkContainers (master)
$ ssh docker@192.168.99.100
docker@192.168.99.100's password:
                        ##         .
                  ## ## ##        ==
               ## ## ## ## ##    ===
           /"""""""""""""""""\___/ ===
      ~~~ {~~ ~~~~ ~~~ ~~~~ ~~~ ~ /  ===- ~~~
           \______ o           __/
             \    \         __/
              \____\_______/
 _                 _   ____     _            _
| |__   ___   ___ | |_|___ \ __| | ___   ___| | _____ _ __
| '_ \ / _ \ / _ \| __| __) / _` |/ _ \ / __| |/ / _ \ '__|
| |_) | (_) | (_) | |_ / __/ (_| | (_) | (__|   <  __/ |
|_.__/ \___/ \___/ \__|_____\__,_|\___/ \___|_|\_\___|_|
Boot2Docker version 1.9.1, build master : cef800b - Fri Nov 20 19:33:59 UTC 2015
Docker version 1.9.1, build a34a1d5
docker@default:~$ cd /c/tonyg/git-repos/demo-node-ping-pong/mkContainers/

docker@default:/c/tonyg/git-repos/demo-node-ping-pong/mkContainers$
$ cp echov1.js echo.js
$ docker build -t tonygilkerson/ppongsvr:v1 .
$ docker push tonygilkerson/ppongsvr:v1
# verify...
$ docker run -it --rm -p 80:80 tonygilkerson/ppongsvr:v1

# and for v2
$ cp echov2.js echo.js
$ docker build -t tonygilkerson/ppongsvr:v2 .
$ docker push tonygilkerson/ppongsvr:v2
# verify
$ docker run -it --rm -p 80:80 tonygilkerson/ppongsvr:v2

```


go to [[demo]] page...
