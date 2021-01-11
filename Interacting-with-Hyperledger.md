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

The certificates for connecting to the hyperledger network inside the VM are in [this git repository](https://github.com/TU-ADSP/HyperHyper/tree/master/hyperledger-test/src/main/resources).

# Interact with the _asset-transfer-basic_ example chain code
## Set up your shell environment
In order to interact with the example chain code, one has to set up a connection with one of the "Organization" nodes. This is done through a handful of environment variables. I wrote a shell script that sets all of these for you, so that you just have to execute one command to get to a shell environment that is suited to interact with the chain code. In order to set up the environment for communication with the node of organization "Org1" you have to execute the following:
```
$ source hyperledgerEnvSetup.sh Org1
```
The `source` command is needed here, otherwise your shell will not adopt the exported environment variables. If you instead want to prepare interaction with Org2, just replace Org1 with Org2 in the command.

After your shell environment is set up, you can execute the `peer` command to interact with the node. Your shell will complain that it does not know the `peer` command if your environment is not set up properly. peer outputs json, so it is often nice to pipe it into `jq` for formatting and color. Some examples you can execute are:
```
$ peer chaincode query -C mychannel -n basic -c '{"Args":["GetAllAssets"]}' | jq
[
  {
    "ID": "asset1",
    "color": "blue",
    "size": 5,
    "owner": "Tomoko",
    "appraisedValue": 300
  },
  {
    "ID": "asset2",
    "color": "red",
    "size": 5,
    "owner": "Brad",
    "appraisedValue": 400
  },
  {
    "ID": "asset3",
    "color": "green",
    "size": 10,
    "owner": "Jin Soo",
    "appraisedValue": 500
  },
  {
    "ID": "asset4",
    "color": "yellow",
    "size": 10,
    "owner": "Max",
    "appraisedValue": 600
  },
  {
    "ID": "asset5",
    "color": "black",
    "size": 15,
    "owner": "Adriana",
    "appraisedValue": 700
  },
  {
    "ID": "asset6",
    "color": "white",
    "size": 15,
    "owner": "Michel",
    "appraisedValue": 800
  }
]

$ peer chaincode query -C mychannel -n basic -c '{"Args":["ReadAsset","asset6"]}' | jq
{
  "ID": "asset6",
  "color": "white",
  "size": 15,
  "owner": "Michel",
  "appraisedValue": 800
}
```

## The _hyperBasicShell_
I implemented a small wrapper around this peer command so that you can interact with this example chain code even more easily. It works like a small shell with autocompletion and history and it knows all the commands that the chain code understands. To start it up, simply execute `hyperBasicShell` on the VM. You do **not** need to set up your shell environment like in the previous chapter. The program does this itself when you tell it to connect to an organization. You can not execute any chain code commands if you didn't first connect to an organization. Example interaction:
```
$ hyperBasicShell
 > ReadAsset asset1
Please connect to an Org first!
 > connect Org1
 > ReadAsset asset1
{
  "ID": "asset1",
  "color": "blue",
  "size": 5,
  "owner": "Tomoko",
  "appraisedValue": 300
}

 > GetAllAssets
[
  {
    "ID": "asset1",
    "color": "blue",
    "size": 5,
    "owner": "Tomoko",
    "appraisedValue": 300
  },
  {
    "ID": "asset2",
    "color": "red",
    "size": 5,
    "owner": "Brad",
    "appraisedValue": 400
  },
  {
    "ID": "asset3",
    "color": "green",
    "size": 10,
    "owner": "Jin Soo",
    "appraisedValue": 500
  },
  {
    "ID": "asset4",
    "color": "yellow",
    "size": 10,
    "owner": "Max",
    "appraisedValue": 600
  },
  {
    "ID": "asset5",
    "color": "black",
    "size": 15,
    "owner": "Adriana",
    "appraisedValue": 700
  },
  {
    "ID": "asset6",
    "color": "white",
    "size": 15,
    "owner": "Michel",
    "appraisedValue": 800
  }
]
```