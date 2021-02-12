# Transformation Capabilities
BLF is an extract, transform and load program. While the extraction is providing access to blockchain related logging data and needs to be handled mostly blockchain specific, the transformation and load capabilities are generic for all blockchains. For effective usability of BLF a range of transformation capabilities are provided and are also easily extendable. 

## Library of methods and operators
The local path of the library in the project is ./src/main/java/blf/library. There you can find all classes relevant for transformation purposes.

Here we provide an overview of all transformation operations useable in the manifest files to this date (12/02/2021):
<table> 
<tr><td>Operation</td><td>Syntax</td><td>Return Type</td><td>Description</td></tr>
<tr><td>Integer Operation</td><td>add(int summand1, int summand2);</td><td>int</td><td>Callback on Java BigInteger add method</td></tr>
<tr><td>Integer Operation</td><td>subtract(int subtrahend, int minuend);</td><td>int</td><td>Callback on Java BigInteger subtract method</td></tr>
<tr><td>Integer Operation</td><td>multiply(int factor1, int factor2);</td><td>int</td><td>Callback on Java BigInteger multiply method</td></tr>
<tr><td>Integer Operation</td><td>divide(int dividend, int divisor);</td><td>int</td><td>Callback on Java BigInteger divide method</td></tr>
<tr><td>String Operation</td><td>length(string str);</td><td>int</td><td>Callback on Java String lenght() method</td></tr>
<tr><td>String Operation</td><td>split(string str, string regex);</td><td>string[]</td><td>Callback on Java String split method and collect in List/<String/></td></tr>
<tr><td>String Operation</td><td>match(string str, string regex);</td><td>bool</td><td>Callback on Java String matches method</td></tr>
<tr><td>String Operation</td><td>replaceFirst(string str, string regex, string replacement);</td><td>string[]</td><td>Callback on Java String replaceFirst method</td></tr>
<tr><td>String Operation</td><td>replaceAll(string str, string regex, string replacement);</td><td>string[]</td><td>Callback on Java String replaceAll method</td></tr>

</table>