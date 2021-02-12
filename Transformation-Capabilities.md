# Transformation Capabilities
BLF is an extract, transform and load program. While the extraction is providing access to blockchain related logging data and needs to be handled mostly blockchain specific, the transformation and load capabilities are generic for all blockchains. For effective usability of BLF a range of transformation capabilities are provided and are also easily extendable. 

## Library of methods and operators
The local path of the library in the project is ./src/main/java/blf/library. There you can find all classes relevant for transformation purposes.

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