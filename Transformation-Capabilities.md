# Transformation Capabilities
BLF is an extract, transform and load program. While the extraction is providing access to blockchain related logging data and needs to be handled mostly blockchain specific, the transformation and load capabilities are generic for all blockchains. For effective usability of BLF a range of transformation capabilities are provided and are also easily extendable.

To get a good impression about the transformation capabilities BcqL provides, please check out and run the manifest file "TransformationCapabilities.bcql". It can be executed without any connection to a blockchain node.

## Library of methods and operators

Here we provide an overview of all transformation operations useable in the manifest files to this date (12/02/2021):
<table> 
<tr><td>Operation</td><td>Syntax BcqL</td><td>Return Type BcqL</td><td>Return Type Java</td><td>Callback in Java</td></tr>
<tr><td>Integer</td><td>add(int summand1, int summand2);</td><td>int</td><td>BigInteger</td><td>BigInteger add method</td></tr>
<tr><td>Integer</td><td>subtract(int subtrahend, int minuend);</td><td>int</td><td>BigInteger</td><td>BigInteger subtract method</td></tr>
<tr><td>Integer</td><td>multiply(int factor1, int factor2);</td><td>int</td><td>BigInteger</td><td>BigInteger multiply method</td></tr>
<tr><td>Integer</td><td>divide(int dividend, int divisor);</td><td>int</td><td>BigInteger</td><td>BigInteger divide method</td></tr>
<tr><td>String</td><td>length(string str);</td><td>int</td><td>BigInteger</td><td>String lenght() method with BigInteger casting</td></tr>
<tr><td>String</td><td>split(string str, string regex);</td><td>string[]</td><td>List&lt;String&gt;</td><td>String split method and collecting in a List</td></tr>
<tr><td>String</td><td>match(string str, string regex);</td><td>bool</td><td>Boolean</td><td>String matches method</td></tr>
<tr><td>String</td><td>replaceFirst(string str, string regex, string replacement);</td><td>string</td><td>String</td><td>String replaceFirst method</td></tr>
<tr><td>String</td><td>replaceAll(string str, string regex, string replacement);</td><td>string</td><td>String</td><td>String replaceAll method</td></tr>
<tr><td>List</td><td>contain(type[] list, type element);</td><td>bool</td><td>Boolean</td><td>List contain method</td></tr>
<tr><td>List</td><td>add(type[] list, type element);</td><td>null</td><td>void</td><td>List add method</td></tr>
<tr><td>List</td><td>remove(type[] list, type element);</td><td>null</td><td>void</td><td>List remove method</td></tr>
<tr><td>List</td><td>get(type[] list, int index);</td><td>type</td><td>Object</td><td>List get method</td></tr>
<tr><td>List</td><td>clear(type[] list);</td><td>null</td><td>void</td><td>List clear method</td></tr>
<tr><td>List</td><td>reduceToSum(int[] list);</td><td>int</td><td>BigInteger</td><td>Reduces the list with the BigInteger add method via a stream</td></tr>
<tr><td>List</td><td>reduceToProduct(int[] list);</td><td>int</td><td>BigInteger</td><td>Reduces the list with the BigInteger multiply method via a stream</td></tr>
<tr><td>List</td><td>reduceToString(string[] list);</td><td>string</td><td>String</td><td>Reduces the list with the String concat method via a stream</td></tr>
<tr><td>Reader</td><td>readIn(string fileName);</td><td>string[]</td><td>List&lt;String&gt;</td><td>Uses the BufferedReader to import a file in the project directory</td></tr>
<tr><td>BitMapping</td><td>mapBits(int value, int from, int to, int[] values);</td><td>type</td><td>T</td><td>Specific method for compression purposes in the Ethereum Generator</td></tr>
<tr><td>ValueDirectory</td><td>mapValue(type value, type defaultTarget, type[] sourceValues, type[] targetValues);</td><td>type</td><td>T</td><td>Specific method for compression purposes in the Ethereum Generator</td></tr>
</table>

*when type is used in this table, the following bcql types are implied: bool; int; string; address

## How to add a new method/operator

The local path of the library in the project is ./src/main/java/blf/library. There you can find all classes relevant for transformation purposes.


The first step before adding a new method to the Map registeredMethods is to decide if the operation relates to the ones already implemented. E.g. if the method should operate on a bcql string type, then probably the best way is to add it to the class StringOperations in the package types. If it does not, a new class (and package) can be introduced.


In the respective class a new public static method needs to be created. This method should always have as parameters _Object[] parameters_ and _ProgramState state_. _parameters_ holds as the name implies all parameters the method needs to operate and _state_ needs to be passed for exception logging. For the return value it should to be checked how the program internally represents the BcqL types. You can refer this from the above-noted table.


In most of the already existing classes it is possible to use the helper method operate, if your operation can be performed through a lambda function. If If you decide to use it, it should be noted that this method overloaded in some classes (see ListOperations/StringOperations) and parameter amount and types should match the functional interface in the overloaded method (e.g. 2 String parameters -> BiFunction<String, String, T>). If the helper method is not provided in the class in the needed form, it can be added.  The method for checking valid parameters also needs to be added then. For more than three parameters you should probably abstain of using this helper function.


In case the method is implemented without the helper method operate, consider the following procedure:
* check if the parameters are valid (mull check / length check / type check / etc.) and if not let _state_ exception handler handle the exception
* optional: cast all the parameters to their respective type and assign them to variables
* perform the actual operation or callback in a try/catch block, letting the state exception handler handle the case of an exception
* return null or an empty Object when an exception occured


When the method is created, you can add the callback in the Library class. The best way for it is to create a new MethodSignature when using the method addMethod. There you state the _methodName_ you can use this new method under in BcqL as well as the returnType and parameters which correspond to the BcqL types. For the latter constants are provided at the top of the file. Finally the method addMethod expects the method reference to the newly created method. 


There can be several callbacks for different BcqL types on the same method. For this check out the different List Operations.


To keep track of new methods added to the library it would be helpful to add them to the above-noted table as well as adding them to the manifest file TransformationCapabilities as a hands on example.
