<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-02/">Previous</a> | <a href="../exercise-04/">Next</a></td>
</tr>
</table>

# Exercise 03 · Sales commission

## Description

The program calculates a salesperson's monthly pay from their sales. The salary combines a fixed component and a commission that varies by sales band. The output must show total pay, including the fixed component in every band.

## Statement

Request the month's total sales and calculate salary as R$240.00 plus the commission in this table:

| Monthly&nbsp;sales | Commission |
| --- | --- |
| Up to R$1,000.00 | Zero |
| Above R$1,000.00 through R$10,000.00 | 10% of sales |
| Above R$10,000.00 | Fixed R$1,000.00 |

## Solution

Select a salary expression according to the monthly sales band.

### Implementation notes

For sales above R$10000, the original code assigns a total salary of R$1000 and omits the R$240 fixed component.

Source file: [C06ex03.java](src/C06ex03.java)
