<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-10/">Previous</a></td>
</tr>
</table>

# Exercise 11 · Cheque number fields

## Description

The program interprets a nine-digit cheque number as three fixed-size fields. The first three identify the bank, the next three identify the branch and the last three form the sequence number. The output must label each field, showing how a single numeric value can contain independent information.

## Statement

Read a cheque number composed of a bank code, branch code and sequence number, with three digits in each part. Extract and print the three fields separately. For example, 999888777 represents bank 999, branch 888 and sequence 777.

## Solution

Extract the three groups with integer division and remainder operations.

Source file: [C05ex11.java](src/C05ex11.java)
