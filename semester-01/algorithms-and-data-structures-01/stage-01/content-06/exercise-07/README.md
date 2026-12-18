<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-06/">Previous</a> | <a href="../exercise-08/">Next</a></td>
</tr>
</table>

# Exercise 07 · Net profit sharing

## Description

The program models profit sharing using rules defined by the exercise. Salary selects a fixed allowance and a percentage, whose sum forms the gross amount. After deducting 25% of that amount, the output must report the employee's net participation.

## Statement

Read the salary and calculate net profit sharing using these rules:

| Salary | Fixed&nbsp;allowance | Salary&nbsp;percentage |
| --- | --- | --- |
| Up to R$300.00 | R$500.00 | 70% |
| Above R$300.00 through R$1,000.00 | R$200.00 | 50% |
| Above R$1,000.00 | Zero | 30% |

Gross participation = fixed allowance + percentage of salary. Tax is 25% of gross participation. Display net participation = gross participation − tax.

## Solution

Choose the fixed allowance and percentage, calculate the gross participation and subtract the exercise tax.

Source file: [C06ex07.java](src/C06ex07.java)
