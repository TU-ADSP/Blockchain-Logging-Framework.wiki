# The BcQL Manifest

The central piece of your interaction with the Blockchain Logging Framework is the manifest. In the manifest, you describe the type of information you'd like to extract from a blockchain and where to extract it from. You'll also control BLFs behaviour through the options set in this file. Let's have a look at all the possible statements you can use in the manifest step by step.

## Writing a manifest

### Choosing the blockchain

The first statement in every manifest has to be the setting of which blockchain to use. This is very important, since the underlying mechanics of the BLF can change drastically depending on the blockchain that is to be targeted. It can also have an impact on the subsequent statements. The BLF currently supports the Ethereum and Hyperledger blockchains. To set the blockchain type, you use the statement:

```
SET BLOCKCHAIN "Ethereum";
```
or
```
SET BLOCKCHAIN "Hyperledger";
```

This statement is required at the very top of each manifest and allowed exactly once.

### Choosing the output folder

During an extraction with the BLF, multiple files can be created. There will be ones containing your extracted data, and also ones containing a log of the errors that may be encountered during the run. These files have to go somewhere the BLF has write access to. This output folder has to be already created when the BLF is starting an extraction process, it will not be created for you! You can point the BLF to its output folder using the following statement:

```
SET OUTPUT FOLDER "./test_output";
```

Since the error log will be written to this folder, and since errors can happen very early on, this statement is required directly after the `SET BLOCKCHAIN` statement from before.

### Customizing optional settings

There are some optional settings that can be used to change BLFs behaviour. These settings can be changed by statements that follow the setting of the output folder, but before setting the connection in the next step. This is because they can already affect how the program behaves during a connection attempt. The following is a list of these optional statements, through which we will go one by one:

```
SET ABORT ON EXCEPTION true;
SET ERROR OUTPUT "./custom_error_folder" "customErrorFilename.log";
SET EMISSION MODE "streaming";
```

#### To abort, or not to abort?

By default, the BLF will not abort when encountering an exception. It will instead try to carry on the rest of its work as best as it can. Let's say you are analyzing 1000 blocks of a blockchain. Just because there was an error extracting information from one block, the BLF might still be able to extract information from the rest of them. If you instead want it to directly abort the mission with an error code, you can use

```
SET ABORT ON EXCEPTION true;
```

#### Custom error output location

By default, the BLF will output its errors directly to STDOUT as well as log them in a file called `error.log` which will get saved in the previously set output folder. This behaviour can be customized through the `SET ERROR OUTPUT` statement. It takes one or two string arguments. The first one is required and used to set the output folder of the `error.log` file to a different folder then the output folder for the data. The second one can be used to customize the name of the `error.log` file itself.

```
SET ERROR OUTPUT "./my_other_dir";
```
or
```
SET ERROR OUTPUT "./my_other_dir" "myFancyName.log";
```

#### Customizing output behaviour

The last optional setting is the emission mode of the BLF. Normally, the BLF will output all of its extracted data at once at the very end of the currently running extraction. This emission mode is called `default batching`. It can however be a bit inconvenient to not have any partially extracted data from a run when the BLF fails before it finished, especially when `ABORT ON EXCEPTION` is set. The second emission mode therefore is `safe batching`, which will output the information that it has extracted up to this point at the end of each analyzed block. The data is still all written to one big file, like in `default batching`. The third emission mode is the `streaming` mode. This mode behaves similar to the `safe batching` mode in that it writes the currently gathered data after each block is analyzed. But instead of writing everything to one file, it will create one output file for each block.

The emission mode is set with the statement:
```
SET EMISSION MODE "default batching";
SET EMISSION MODE "safe batching";
// or
SET EMISSION MODE "streaming";
```

### Connecting to the blockchain

After all the settings have been set (or not), it is finally time to set up the connection to the blockchain network. This can vary wildly between blockchain types. Let's start with Ethereum.

#### Connecting to Ethereum

Since Ethereum is a public blockchain, connecting to the network is fairly easy. All you need is a running node in the Ethereum network, to which you have access either through its websocket port or through an ipc socket. You can then set up the connection using either:

```
SET CONNECTION "ws://localhost:8546/";
```
or
```
SET IPC CONNECTION "/path/to/geth.ipc";
```

#### Connecting to Hyperledger

Hyperledger is a private blockchain that supports more abstractions than Ethereum, like channels for example. As a consequence, setting up the connection is a bit more complicated. Let's have a look at a connection statement for Hyperledger and go through its parts one by one.

```
SET CONNECTION {
   "hyperledger/connection-org1.yaml",
   "hyperledger/server.key",
   "hyperledger/server.crt",
   "Org1MSP",
   "mychannel"
};
```

The first given parameter is `"hyperledger/connection-org1.yaml"`. It is the path to a file containing the connection profile describing the network. It can be either in Yaml or JSON format. The second and third parameters are also paths to the key and public certificate of the node that the BLF should connect to. The fourth parameter `"Org1MSP"` is the name of the MSP (Membership Service Provider) that provided the server certificate and key. Lastly, parameter `"mychannel"` is used to control which channel the BLF should connect to.

### So far, so connected

After this step, your manifest should look a little bit like one of these:

```
SET BLOCKCHAIN "Ethereum";

SET OUTPUT FOLDER "./test_output";
SET CONNECTION "ws://localhost:8546/";
```
```
SET BLOCKCHAIN "Hyperledger";

SET OUTPUT FOLDER "./test_output";

SET CONNECTION {
   "hyperledger/connection-org1.yaml",
   "hyperledger/server.key",
   "hyperledger/server.crt",
   "Org1MSP",
   "mychannel"
};
```
```
SET BLOCKCHAIN "Hyperledger";

SET OUTPUT FOLDER "./test_output";

SET ABORT ON EXCEPTION true;
SET ERROR OUTPUT "./blf_errors";

SET CONNECTION {
   "hyperledger/connection-org1.yaml",
   "hyperledger/server.key",
   "hyperledger/server.crt",
   "Org1MSP",
   "mychannel"
};
```

These are minimal BcQL manifests. They don't extract anything, but they contain everything that is strictly needed to run the BLF. You can verify that your manifest does not contain any syntactical or semantic errors, by running BLF in manifest validation mode like this:

```
$ java -jar blf-cmd.jar validate myManifest.bcql
```

You can also already run BLF in extraction mode on this manifest, but it won't do anything except establishing a connection to the blockchain network, which can be a very useful thing to test:

```
$ java -jar blf-cmd.jar extract myManifest.bcql
```

If you don't see any errors printed on the screen or in the error.log file in the output folder, BLF was able to successfully establish a connection!

### Comments

At any point in the manifest, you can insert a whole-line comment to document some decision you made. Comments in BcQL manifests start with double slashes `//` at the beginning of the line. Comment lines will be entirely ignored by the BLF.

### Variables and types

Throughout the rest of the manifest, you will frequently encounter variable definitions. You will use them when specifying what kind of data you want to extract from the blockchain, for example. You can also use define your own variables. This comes in handy when you need a value multiple times throughout the manifest.

To define a variable, you need to specify its type. The following types are recognized by the BLF:

| type    | description                           |
| ------- | ------------------------------------- |
| address | solidity address                      |
| bool    | standard boolean, true or false       |
| byte    | single byte                           |
| bytes   | array of bytes (as the solidity type) |
| int     | integer number                        |
| uint    | unsigned integer number               |
| int8    | integer number with 8 bits            |
| intN    | integeer number with N bits           |
| uintN   | unsigned integer with N bits          |
| string  | standard string                       |
| int[]   | array of integers                     |
| string[]| array of strings                      |
| bool[]  | array of booleans (you can do it with every type) |

number of bits can be:
- 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 126, 144, 152, 160, 168, 176, 184, 192, 200, 208, 216, 224, 232, 240, 248, 256

You can then define variables like you are probably used to from C-like languages:

```
int[] myInts = newIntArray();
int theInt = 5;
string myString = "secret content";
```

### Transformation operators

BLF supports some basic transformations on variables. This includes things like common integer operations like adding, subtracting, string operations like splitting at a character or matching against a regex. You can of course also add and remove elements from lists. Even reducing a list of integers by summing them up or taking the product is possible. You should check out all currently supported transformations at our wiki page [Transformation Capabilities](https://github.com/TU-ADSP/Blockchain-Logging-Framework/wiki/Transformation-Capabilities).

### Putting the block in blockchain

Now that you know the basics, it is finally time to get the blocks out of the blockchain. What you need to do first is to define the range of blocks you want to analyze. This is done by defining a block scope. A block scope consists of the `BLOCKS` keyword and numbers for the start- and endblocks. It could look like this:

```
BLOCKS (500) (650) {
    ...
}
```

Every statement that you put inside of the block scope will be executed for every block. The range is inclusive both at the start and at the end. You can use variables in the definition of the block scope:

```
int startBlock = 500;
int endBlock = 650;

BLOCKS (startBlock) (endBlock) {
    ...
}
```

There are also special keywords that you can use instead of integer numbers for the start and end block. These keywords are `CURRENT`, `EARLIEST` and `CONTINUOUS`. If you put the `CONTINUOUS` keyword in place of the end block number, the BLF won't stop analyzing blocks. Using `CURRENT` in place of the startBlock will make the BLF start with the next block that is newly added to the connected blockchain. `EARLIEST` will start with the earliest (oldest) available block.

```
BLOCK (CURRENT) (CONTINUOUS) {
    ...
}
```

### Filtering transactions

If you are analyzing blocks that contain lots of transactions that you don't really need, you can filter out the transactions that are of interest to you by using the transaction filter. The transaction filter takes a list of senders and a list of receivers. All statements inside of its scope will only be executed on the transactions that match these lists. You can provide the `ANY` keyword in either place to specify that you are interested in all possible senders or receivers.

The transaction filter has to be nested inside of a block scope!

```
BLOCKS (0) (100000) {
    TRANSACTIONS ("Sender1", "Sender2", "Sender3") ("Recipient1", "Recipient2", "Recipient3", "Recipient4") {
        ...
    }

    TRANSACTIONS (ANY) ("Recipient11", "Recipient12", "Recipient13", "Recipient14") {
        ...
    }

    TRANSACTIONS () (0x1eD3d2c916cab00631cce4b08a7F880d4Badae94) {
        // empty sender list implies 'ANY'
    }

    TRANSACTIONS (ANY) (ANY) {
        // does not really do that much in regards of filtering
    }
}
```

### Extracting the logs

This is probably the bread and butter of what you are doing. The log entry filter is used to extract logs that a smartcontract has emitted on to the blockchain. You therefore need to define the smartcontract address and the signature of the log entry that you want to extract. This is of course handled differently by different blockchains, so let's take a look at Ethereum and Hyperledger:

#### Extracting logs from Ethereum

For Ethereum, you specify the address of the smartcontract as an `address` type and the log entry signature just like it is defined when emitting the log in Solidity. Let's look at an example:

```
BLOCKS (...) (...) {
    LOG ENTRIES (0x06012c8cf97BEaD5deAe237070F9587f8E7A266d) (Birth(address owner, uint256 kittyId, uint256 matronId, uint256 sireId, uint256 genes)) {
        ...
    }
}
```

This log entry filter analyzes the CryptoKitties smartcontract at address `0x06012c8cf97BEaD5deAe237070F9587f8E7A266d`. If the current block contains transactions the emitted a `Birth` event that matches the given log entry signature, the contents of the scope will be executed. The values of the log will be available inside of the scope through the names of the variables that are given in the signature. For example, inside the scope of this log entry filter, accessing the variable `kittyId` will give you the ID of the CryptoKitty that was born in this event.

#### Extracting logs from Hyperledger

In principle, the log entry filter works the same for the Hyperledger blockchain as it does for Ethereum. The first practical difference is that in Hyperledger, smartcontracts don't have addresses but rather names that are described as simple strings. As a result, in Hyperledger mode, the log entry filter expects a string literal (or string variable) as its first argument.

Furthermore, the emitting of a log is not as strictly defined in Hyperledger as it is in Ethereum. In Hyperledger smartcontracts, one simply emits a byte array that could really contain anything. As a result, the log entry filter can operate in two modes for Hyperledger. Either the payload of the event contained structured data, or it didn't.

##### Extracting non-structured data from Hyperledger logs

If you specify only a single variable in the signature of the log, the log entry filter will try to extract a value of this type from the log payload. For example, if you log the byte representation of a single integer in your smartcontract, you can retrieve it like this:

```
LOG ENTRIES ("contractName") (EventName(int myNumber)) {
    // the integer will be available here when accessing myNumber
}
```

This can be done with any simple type BLF supports, but not with lists, as you wouldn't know from a byte array where one list entry stops and the next one begins. At least not without agreeing to some convention beforehand.

##### Extracting structured data from Hyperledger logs

A common method of wrapping multiple values into a Hyperledger event payload is to use JSON. If you specify multiple variables in the signature, BLF will try to parse a JSON Object from the byte array payload and extract the variables from there. Let's take a look at another example:

```
LOG ENTRIES ("kitties") (Birth(string owner, int newKittenID, int matronID, int sireID, int genes)) {
    ...
}
```

In this example, the log entry filter will look for a JSON object in the event payload that contains the fields `owner`, `newKittenID`, `matronID`, `sireID` and `genes`. It will try to parse the JSON values according to the given types in the signature. It will only do this, if the name of the event is `Birth`. If a variable name is specified which can not be found in the JSON object, an error will be generated.

##### Multiple events in one event

At the time of writing, it is not possible to emit multiple log events in one Hyperledger smartcontract transaction. Some people work around this limitation by wrapping multiple events in a big JSON object which is then emitted once. This is also supported by the BLF. If the current payload that is being analyzed is a JSON object that contains a string key that corresponds to the given event name in the signature, and if the value behind that key is a nested JSON object, this nested object will be used for analysis.

In this case, the event name does not have to match what is given in the signature, since the name specified in the signature will be used as the string key to the nested JSON object.

Concretely, this means that the payload can look like two ways and give the exact same results:
- Hyperledger event name has to be `Birth`
```json
{
    "owner": "Max",
    "newKittenID": 5,
    "matronID": 2,
    "sireID": 3,
    "genes": 2314789241378
}
```
- Hyperledger event name can be anything
```json
{
    "Transfer": {
        ...
    },
    "Birth": {
        "owner": "Max",
        "newKittenID": 5,
        "matronID": 2,
        "sireID": 3,
        "genes": 2314789241378
    }
}
```

### Control flow

At any point in the manifest, you can control whether or not some statements will be executed by using the generic filter. This works like a simple if statement from other programming languages. You give it a boolean expression or a boolean variable and it will either execute the statements inside of its scope or it won't.

```
int theNumber = 5;
IF (theNumber > 3) {
    // this will get executed
}

bool theBoolean = true;
IF (theBoolean) {
    // this too
}

IF (false) {
    // this not
}
```

### Emitting data

All of what we did so far was controlling what, how and when variables are extracted from a blockchain. What follows is how we write their contents to disk. You have three options to do so. The simplest one is the log line emitter. It takes a variable number of string arguments and variables and writes everything into a single line in a file in the output folder. You can write multiple lines by using multiple log line emitters. Imagine all of the following examples to be inside of the log entry filter scope from the examples before. Although you can have emit statements everywhere if they don't need access to the extracted variables.

```
EMIT LOG LINE ("The ID of the new kitty is: ", newKittenID, ". Isn't that a beautiful name?");
EMIT LOG LINE ("It's father is called: ", sireID);
```

If you want a little bit more structure in you output, you can also use the csv emitter. The csv emitter takes two arguments. The first one is a string that describes the name of the table you want to write. This name will be used as the filename of the written csv file in the output folder. The second argument is a list of all variables that you want to log.

```
EMIT CSV ROW ("Birth") (owner, newKittenID, matronID, sireID, genes);
```

Last but not least: you can output your gathered data in XES format. Using the xes event emitter, you can specify the `pid`, `piid`, `eid` and a list of xes variables you want to emit. Specifying `pid`, `piid` and `eid` is optional, but you have to at least write the parantheses so the order can't be confused by the BLF. A xes variable consists of the variable you want to emit, the `as` keyword, a xes type and a name for the emitted variable. This example should hopefully make it clear:

```
EMIT XES EVENT ("Birth")()()(owner as xs:string owner, newKittenID as xs:int newKittenID, matronID as xs:int matronID, sireID as xs:int sireID, genes as xs:int genes);
// or, if you want to change the names
EMIT XES EVENT ("Birth")()()(owner as xs:string thisAppearsAsOwnerVariableNameInTheXesOutput, newKittenID as xs:int andThisAsNameForTheValueNewKittenID);
```

It is also possible to emit just a xes trace instead of a xes event, in which case the `eid` can't be specified:
```
EMIT XES TRACE ()(market)(
    universe as xs:string universe,
    description as xs:string description, 
    extraInfo as xs:string extraInfo, 
    type as xs:string marketType, 
    //outcomes, 
    minPrice as xs:int minPrice, 
    maxPrice as xs:int maxPrice,
    block.number as xs:int blockNumber
);
```

### Where to go from here?

Hopefully you now know enough about the basics of using the BLF. If you want to take a look at some more examples to get an idea on how other people used the BLF, [you can find some example manifests here](https://github.com/TU-ADSP/Blockchain-Logging-Framework/tree/master/src/main/resources). Have fun trying out new things!