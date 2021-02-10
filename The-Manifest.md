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

## SET CONNECTION

## SET EMISSION MODE

## SET EXCEPTION HANDLING

## BlOCKS

## LOG ENTRIES

## EMIT XES EVENT

## EMIT CSV ROW

## EMIT LOG LINE

