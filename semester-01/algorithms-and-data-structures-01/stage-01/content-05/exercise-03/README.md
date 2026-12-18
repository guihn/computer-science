<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-02/">Previous</a> | <a href="../exercise-04/">Next</a></td>
</tr>
</table>

# Exercise 03 · Income tax calculation

## Description

This exercise models a tax withholding calculation using fixed classroom rules. Salary and the number of dependents determine a base reduced by a per-person allowance. The specified percentage must then be applied to that base to obtain the withholding amount.

## Statement

Request the salary and number of dependents. Calculate and display income tax using the exercise rules:

- Net base = salary − number of dependents × R$60.00.
- Income tax = 15% of the net base.

## Solution

Subtract the dependent allowance from the salary and apply the percentage entered in the dialog.

### Implementation notes

The code asks for the tax percentage. The statement fixes it at 15%. The displayed net amount is the calculation base before this tax.

Source file: [C05ex03.java](src/C05ex03.java)
