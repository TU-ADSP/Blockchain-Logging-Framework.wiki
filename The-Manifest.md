# The Manifest

The central piece of your interaction with the Blockchain Logging Framework is the manifest. In the manifest, you describe the type of information you'd like to extract from a blockchain and where to extract it from. You'll also control BLFs behaviour through the options set in this file. Let's have a look at all the possible statements you can use in the manifest step by step.

## Writing a manifest

### Choosing the blockchain

The first statement in every manifest has to be the setting of which blockchain to use. This is very important, since the underlying mechanics of the BLF can change drastically depending on the blockchain that is to be targeted. It can also have an impact on the subsequent statements. The BLF currently supports the Ethereum and Hyperledger blockchains. To set the blockchain type, you use the statement:

```
SET BLOCKCHAIN "Ethereum"
```
or
```
SET BLOCKCHAIN "Hyperledger"
```

This statement is required at the very top of each manifest and allowed exactly once.

### Choosing the output folder

During an extraction with the BLF, multiple files can be created. There will be ones containing your extracted data, and also ones containing a log of the errors that may be encountered during the run. These files have to go somewhere the BLF has write access to. This output folder has to be already created when the BLF is starting an extraction process, it will not be created for you! You can point the BLF to its output folder using the following statement:

```
SET OUTPUT FOLDER "./test_output"
```

Since the error log will be written to this folder, and since errors can happen very early on, this statement is required directly after the `SET BLOCKCHAIN` statement from before.

### Customizing optional settings

There are some optional settings that can be used to change BLFs behaviour. These settings can be changed by statements that follow the setting of the output folder, but before setting the connection in the next step. This is because they can already affect how the program behaves during a connection attempt. The following is a list of these optional statements, through which we will go one by one:

```
SET ABORT ON EXCEPTION true
SET ERROR OUTPUT "./custom_error_folder" "customErrorFilename.log"
SET EMISSION MODE "streaming"
```

#### To abort, or not to abort?

By default, the BLF will not abort when encountering an exception. It will instead try to carry on the rest of its work as best as it can. Let's say you are analyzing 1000 blocks of a blockchain. Just because there was an error extracting information from one block, the BLF might still be able to extract information from the rest of them. If you instead want it to directly abort the mission with an error code, you can use

```
SET ABORT ON EXCEPTION true
```

#### Custom error output location

By default, the BLF will output its errors directly to STDOUT as well as log them in a file called `error.log` which will get saved in the previously set output folder. This behaviour can be customized through the `SET ERROR OUTPUT` statement. It takes one or two string arguments. The first one is required and used to set the output folder of the `error.log` file to a different folder then the output folder for the data. The second one can be used to customize the name of the `error.log` file itself.

```
SET ERROR OUTPUT "./my_other_dir"
```
or
```
SET ERROR OUTPUT "./my_other_dir" "myFancyName.log"
```

#### Customizing output behaviour

The last optional setting is the emission mode of the BLF. Normally, the BLF will output all of its extracted data at once at the very end of the currently running extraction. This emission mode is called `default batching`. It can however be a bit inconvenient to not have any partially extracted data from a run when the BLF fails before it finished, especially when `ABORT ON EXCEPTION` is set. The second emission mode therefore is `safe batching`, which will output the information that it has extracted up to this point at the end of each analyzed block. The data is still all written to one big file, like in `default batching`. The third emission mode is the `streaming` mode. This mode behaves similar to the `safe batching` mode in that it writes the currently gathered data after each block is analyzed. But instead of writing everything to one file, it will create one output file for each block.

The emission mode is set with the statement:
```
SET EMISSION MODE "default batching"
SET EMISSION MODE "safe batching"
// or
SET EMISSION MODE "streaming"
```

## SET CONNECTION

## SET EMISSION MODE

## SET EXCEPTION HANDLING

## BlOCKS

## LOG ENTRIES

## EMIT XES EVENT

## EMIT CSV ROW

## EMIT LOG LINE

