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

Your BlockchainListener will extend the BaseBlockchainListener. The BaseBlockchainListener implements already a lot so you don't have to do it again. You can decide which parts you want to overwrite to make it work with your blockchain.

Let's look at an example. Let's suppose we want to implement logging for a new blockchain Cubeset.

```java
public class CubesetListener extends BaseBlockchainListener {

    private final Logger logger;
    @SuppressWarnings("FieldCanBeLocal")
    private final HyperledgerProgramState cubesetProgramState;
    private final ExceptionHandler exceptionHandler;

    public HyperledgerListener(VariableExistenceListener analyzer) {
        super(analyzer);

        this.state = new HyperledgerProgramState();
        this.hyperledgerProgramState = (HyperledgerProgramState) this.state;
        this.logger = Logger.getLogger(HyperledgerListener.class.getName());
        this.exceptionHandler = hyperledgerProgramState.getExceptionHandler();
    }

    @Override
    public void enterConnection(BcqlParser.ConnectionContext ctx) {
        final HyperledgerConnectInstruction hyperledgerConnectInstruction = new HyperledgerConnectInstruction();
        this.composer.addInstruction(hyperledgerConnectInstruction);
    }

    @Override
    public void exitBlockFilter(BcqlParser.BlockFilterContext ctx) {
        this.composer.instructionListsStack.add(new LinkedList<>());
    }

    @Override
    public void exitLogEntryFilter(BcqlParser.LogEntryFilterContext ctx) {
        this.composer.instructionListsStack.add(new LinkedList<>());
    }

    @Override
    public void exitTransactionFilter(BcqlParser.TransactionFilterContext ctx) {
        this.composer.instructionListsStack.add(new LinkedList<>());
    }

    @Override
    public void exitScope(BcqlParser.ScopeContext ctx) {
        final BcqlParser.BlockFilterContext blockFilterCtx = ctx.filter().blockFilter();
        final BcqlParser.LogEntryFilterContext logEntryFilterCtx = ctx.filter().logEntryFilter();
        final BcqlParser.TransactionFilterContext transactionFilterCtx = ctx.filter().transactionFilter();

        if (blockFilterCtx != null) {
            handleBlockFilterScopeExit(blockFilterCtx);
        }
        if (logEntryFilterCtx != null) {
            handleLogEntryFilterScopeExit(logEntryFilterCtx);
        }
        if (transactionFilterCtx != null) {
            handleTransactionFilterScopeExit(transactionFilterCtx);
        }
    }

    public void handleTransactionFilterScopeExit(BcqlParser.TransactionFilterContext transactionCtx) {
        final HyperledgerTransactionFilterInstruction hyperledgerTransactionFilterInstruction = new HyperledgerTransactionFilterInstruction();
        this.composer.addInstruction(hyperledgerTransactionFilterInstruction);
    }
   
    public void handleLogEntryFilterScopeExit(BcqlParser.LogEntryFilterContext logEntryCtx) {
        final HyperledgerLogEntryFilterInstruction logEntryFilterInstruction = new HyperledgerLogEntryFilterInstruction();
        this.composer.addInstruction(logEntryFilterInstruction);
    }

    private void handleBlockFilterScopeExit(BcqlParser.BlockFilterContext blockCtx){
        final HyperledgerBlockFilterInstruction hyperledgerBlockFilterInstruction = new HyperledgerBlockFilterInstruction();
        this.composer.addInstruction(hyperledgerBlockFilterInstruction);
    }
}
```

## BlockchainInstructions


## BlockchainState
The BlockchainState component is responsible for holding information about the extracted blocks, transactions and events. Instructions can write and read from the state to store or excess information. 

 
## BlockchainVariables
The BlockchainVariables are a set of key value pairs that specify the information that are found within the blocks, transaction and logs of the blockchain you implement. 