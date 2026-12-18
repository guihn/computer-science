<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-04/">Previous</a> | <a href="../exercise-06/">Next</a></td>
</tr>
</table>

# Exercise 05 · Temperature conversion

## Description

This exercise converts one input temperature to two different scales. The user enters Celsius and receives the corresponding Kelvin and Fahrenheit values. The relationships between scales must be rearranged so both outputs are calculated directly from the same input.

## Statement

Read a temperature in Celsius and display its Kelvin and Fahrenheit equivalents. The statement uses these relationships:

$$C = K - 273 \qquad C = \frac{5F - 160}{9}$$

## Solution

Add 273.15 for Kelvin and calculate 1.8 times Celsius plus 32 for Fahrenheit.

### Implementation notes

The implementation uses 273.15 in the Kelvin conversion. The slide example uses the rounded offset 273.

Source file: [C05ex05.java](src/C05ex05.java)
