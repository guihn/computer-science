<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-13/">Previous</a> | <a href="../exercise-15/">Next</a></td>
</tr>
</table>

# Exercise 14 · Reverse four digits

## Description

This exercise reverses the digits of a four-digit integer. Before decomposing it, the program must verify that the input has the required length. For a valid input, output starts with the units and ends with the thousands; invalid inputs receive an explanatory message.

## Statement

Read a four-digit integer and print its digits in reverse order. Check its length before reversing; if it does not have four digits, report “NUMBER MUST HAVE 4 DIGITS”. Use integer division and remainders to decompose the number.

## Solution

Reject values outside 1000–9999, extract the digits and concatenate them from units to thousands.

### Implementation notes

The original input prompt asks for five digits and some dialog titles say Content 05, although the validation and assignment belong to four digits and Content 06.

Source file: [C06ex14.java](src/C06ex14.java)
