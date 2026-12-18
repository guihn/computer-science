<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-08/">Previous</a> | <a href="../exercise-10/">Next</a></td>
</tr>
</table>

# Exercise 09 · Weighted mean

## Description

This exercise calculates a final grade in which three assessments have different importance. Grades must be read in the order of weights 2, 3 and 5 so each contributes correctly to the result. The weighted sum is divided by 10, the sum of the weights, and the final mean is displayed.

## Statement

Read a student's three grades, then calculate and print their weighted mean. Use weights 2, 3 and 5 respectively:

$$M = \frac{2N_1+3N_2+5N_3}{10}$$

## Solution

Multiply each grade by its weight, add the products and divide by the sum of the weights.

Source file: [C05ex09.java](src/C05ex09.java)
