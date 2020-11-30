# Interact with the Hyperledger test network in the VM
Our local Hyperledger test network runs inside the ElfTestEnv VM as docker containers. You can display all running docker containers using the command:
```
$ sudo docker ps
```
It should show you that we have these three docker containers running, one orderer and two peers:
```
CONTAINER ID        IMAGE                               COMMAND             CREATED             STATUS              PORTS                              NAMES
3cf2b3410ca3        hyperledger/fabric-peer:latest      "peer node start"   3 days ago          Up 3 days           0.0.0.0:7051->7051/tcp             peer0.org1.example.com
e2c4c5f1fa79        hyperledger/fabric-orderer:latest   "orderer"           3 days ago          Up 3 days           0.0.0.0:7050->7050/tcp             orderer.example.com
228c1b5e44f6        hyperledger/fabric-peer:latest      "peer node start"   3 days ago          Up 3 days           7051/tcp, 0.0.0.0:9051->9051/tcp   peer0.org2.example.com
```
As can be seen in the Docker output, some ports are forwarded directly to the VM. You can connect to the orderer through the port `7050` on `localhost` for example.

# Interact with the Hyperledger test network locally
Exactly as is the case with the [OpenEthereum node](https://github.com/TU-ADSP/Blockchain-Logging-Framework/wiki/Interacting-with-the-OpenEthereum-node), you can forward a local port from your developer workstation to the VM in order to interact with the nodes directly. If you'd like to, for example, have the port of the first peer available locally to run some quick tests, you can use the following command:
```
ssh -i /path/to/your/key -L 7051:localhost:7051 -p 22622 -N <username>@elf-testenv.rohrschacht.de
```