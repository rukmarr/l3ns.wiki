### Installation

* L3NS uses Docker as the containerisation platform, so you'll need to install it first (https://docs.docker.com/engine/install/)
* There is an additional setup required in order to use Docker/L3NS without sudo (https://docs.docker.com/engine/install/linux-postinstall/)
* Install l3ns: `pip3 install l3ns`


### After-install check

L3NS uses python scripts both to define virtual network topology and to manage model's state. The simplest model can be found at `examples/basic_docker_lab.py`.  You can run the script to launch a network with two nodes in a single subnet with no applications running on board.  In this case network is running in the interactive mode, waiting for the keypress to stop the model.  Docker client can be used in a separate terminal to access the shell in one of containers (via docker exec) and check  whether ping will reach another one. 


### Kademlia

To see how an app can be launched in L3NS we'll use Kademlia DHT via l3ns/kademlia Docker image. To build docker image run:
```
	cd images/kademlia
	docker build -t l3ns/kademlia . 
```   
This image provides a simple kademlia server/client that connects to a given host and saves some data every few seconds. To launch a virtual network using this image, launch `examples/kademlia/docker_2.py`. This will launch 2 docker containers, server and a client. You can use docker log command to see the logs of both. 


### Larger examples  
Another script, `examples/kademlia/docker_large.py`, allows user to provide an argument that'll determine the virtual network size. In this example all of the nodes will share the same subnet. Just like before, they'll establish a DHT and try to write/read some data every few seconds.





