<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-05a/">Previous</a> | <a href="../exercise-07/">Next</a></td>
</tr>
</table>

# Exercise 06 · Parity and divisibility totals

## Description

The program performs three analyses on the same sequence of ten integers. Parity is reported after each input, while a sum of multiples of 4 and a count of multiples of 3 are maintained until the end. A number can contribute to both totals if it meets both divisibility criteria.

## Statement

Read 10 integers and report whether each is even or odd. At the end, print the sum of numbers divisible by 4 and the count of numbers divisible by 3. Use integer remainders to test divisibility.

## Solution

Use remainders to classify each number and maintain the sum and count inside the loop.

### Implementation notes

The original else if makes the divisibility checks exclusive. Numbers divisible by both 4 and 3 enter the sum but are omitted from the multiples-of-3 count.

Source file: [C08ex06.java](src/C08ex06.java)
