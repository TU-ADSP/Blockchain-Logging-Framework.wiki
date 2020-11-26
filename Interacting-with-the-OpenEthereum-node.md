There are two options to interact with OpenEthereum node hosted by the SBE chair of the TU Berlin. 

# Run BLF in the VM

Connect to the VM with ssh.

```bash
$ ssh -i /path/to/your/key -p 22622 <username>@elf-testenv.rohrschacht.de
```

Download, build and execute your code. Make sure to use `ws://localhost:8546` to connect to the node.

# Run BLF locally

Create a tunnel to the VM to forward the remote port to your local machine.

```bash
ssh -i /path/to/your/key -L 8546:localhost:8546 -p 22622 -N <username>@elf-testenv.rohrschacht.de
``` 

Close the connection with [ctrl]-[c]. If you want to fork the tunnel to a background process add `-f`.