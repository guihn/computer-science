<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-09/">Previous</a> | <a href="../exercise-11/">Next</a></td>
</tr>
</table>

# Exercise 10 · Investment redemption exercise

## Description

This exercise models an investment redemption with simple daily interest. Principal, duration and a percentage rate determine the earnings, from which the exercise tax is withheld. The final amount combines the initial principal, earnings and the tax and administration deductions.

## Statement

Request the principal, number of days and daily percentage rate. Convert the rate to a fraction and display earnings, tax and redemption:

- Earnings = principal × daily rate × days.
- Tax = 15% of earnings.
- Redemption = principal + earnings − tax − R$10.00 administration fee.

## Solution

Convert the daily percentage to a fraction, calculate earnings and subtract the tax and administration fee.

Source file: [C06ex10.java](src/C06ex10.java)
