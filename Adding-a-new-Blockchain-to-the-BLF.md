here we will explain what needs to be done to add a new blockchain to the BLF. 

# Overview

To integrate a new blockchain into the BLF two topics need to be considered: extraction and validation. In the following we take a look at the different components that need to be implemented to make each of them work.

# Extraction

To extract information the following components need to be implemented:
* BlockchainListener
* BlockchainInstructions
* BlockchainState
* BlockchainVariables

## BlockchainListener

This component will be, next to the state, the main piece of your implementation. Here you can decide how to handle the information parsed from the users manifest files. 

Your BlockchainListener will extend the BaseBlockchainListener. The BaseBlockchainListener implements already a lot of functionality so you don't have to do it again. If you want to read more about the BaseBlockchainListener class [read here]. You can decide which methods you want to overwrite to make it work with your blockchain.

Let's look at an example. Let's suppose we want to implement logging for a new blockchain Cubeset. Cubset is a regular blockchain that chains signed blocks one after another. To log information about these blocks you want to iterate over a them. In the manifest file a BlockScope is defined for this purpose. If you want to read more about the block scope or the manifest [[click here|The Manifest]]. One of the methods you can overwrite from the BaseBlockchainListener is the exitScope method. It will be called whenever a scope is left. 

```java
public class CubesetListener extends BaseBlockchainListener {
    @Override
    public void exitScope(BcqlParser.ScopeContext ctx) {
        final BcqlParser.BlockFilterContext blockFilterCtx = ctx.filter().blockFilter();
        if (blockFilterCtx != null) {
            handleBlockFilterScopeExit(blockFilterCtx);
        }
    }

    private void handleBlockFilterScopeExit(BcqlParser.BlockFilterContext blockCtx){
        final HyperledgerBlockFilterInstruction cubesetBlockFilterInstruction = new CubesetBlockFilterInstruction();
        this.composer.addInstruction(hyperledgerBlockFilterInstruction);
    }
}
```

## BlockchainInstructions


## BlockchainState
The BlockchainState component is responsible for holding information about the extracted blocks, transactions and events. Instructions can write and read from the state to store or excess information. 

 
## BlockchainVariables
The BlockchainVariables are a set of key value pairs that specify the information that are found within the blocks, transaction and logs of the blockchain you implement. 