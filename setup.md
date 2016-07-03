# todo 

docker@default:~$ docker run  --hostname my-rabbit --name some-rabbit -e RABBITMQ_DEFAULT_VHOST=my_vhost -p 15672:15672 -p 5672:5672 -p 25672:25672 rabbitmq:3-management

A amqp receive node that worked

192.168.99.100:5672
read from: queue
q name: aegQ
topic is blank
virtual host: my_vhost
