# todo 

docker@default:~$ docker run  --hostname my-rabbit --name some-rabbit -e RABBITMQ_DEFAULT_VHOST=my_vhost -p 15672:15672 -p 5672:5672 -p 25672:25672 rabbitmq:3-management

A amqp receive node that worked

192.168.99.100:5672
read from: queue
q name: aegQ
topic is blank
virtual host: my_vhost



# Get repo  (todo fix text)

```
#fist time do...

tonyg@ADMINIB-H00357J MINGW64 ~/Documents/GitHub
$ git clone https://github.com/tonygilkerson/demo-node-ping-pong.git demo-node-ping-pong

# otherwise just do this...

$ cd ~/Documents/GitHub/node-demo-ping-pong

````

# Build ppongsvr Container (todo fix text)

Note, currently doing build on boot2docker VM.  Native docker is coming to Windows soon :-)

```
tonyg@ADMINIB-H00357J MINGW64 ~/Documents/GitHub/demo-node-ping-pong/mkContainers (master)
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
docker@default:~$ cd /c/Users/IBM_ADMIN/Documents/GitHub/demo-node-ping-pong/mkContainers/

docker@default:/c/Users/IBM_ADMIN/Documents/GitHub/demo-node-ping-pong/mkContainers$ 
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


***

# Create RabbitMQ exchange

```
{
  "id": "/rabbitmq",
  "cmd": null,
  "cpus": 0.5,
  "mem": 250,
  "disk": 0,
  "instances": 1,
  "constraints": [
    [
      "hostname",
      "UNIQUE"
    ]
  ],
  "container": {
    "type": "DOCKER",
    "volumes": [],
    "docker": {
      "image": "rabbitmq:3-management",
      "network": "BRIDGE",
      "portMappings": [
        {
          "containerPort": 15672,
          "hostPort": 0,
          "servicePort": 10101,
          "protocol": "tcp",
          "labels": {}
        },
        {
          "containerPort": 5672,
          "hostPort": 0,
          "servicePort": 10102,
          "protocol": "tcp",
          "labels": {}
        },
        {
          "containerPort": 25672,
          "hostPort": 0,
          "servicePort": 10103,
          "protocol": "tcp",
          "labels": {}
        }
      ],
      "privileged": false,
      "parameters": [
        {
          "key": "hostname",
          "value": "my-rabbit"
        },
        {
          "key": "name",
          "value": "some-rabbit"
        }
      ],
      "forcePullImage": false
    }
  },
  "env": {
    "RABBITMQ_DEFAULT_VHOST": "my_vhost"
  },
  "labels": {
    "HAPROXY_GROUP": "external, internal"
  },
  "portDefinitions": [
    {
      "port": 10101,
      "protocol": "tcp",
      "labels": {}
    },
    {
      "port": 10102,
      "protocol": "tcp",
      "labels": {}
    },
    {
      "port": 10103,
      "protocol": "tcp",
      "labels": {}
    }
  ]
}

This is similar to the following docker command:
$ docker run --hostname my-rabbit --name some-rabbit -e RABBITMQ_DEFAULT_VHOST=my_vhost -p 15672:15672 -p 5672:5672 -p 25672:25672 rabbitmq:3-management

```


#

go to [[demo]] page...