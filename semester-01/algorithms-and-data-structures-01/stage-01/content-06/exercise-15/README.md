<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-14/">Previous</a> | <a href="../exercise-16/">Next</a></td>
</tr>
</table>

# Exercise 15 · Cable television bill

## Description

The program builds a monthly cable bill from a fixed charge, daily usage, extra services and city tax. The package determines the fixed fee and pay-per-view rule, while the city determines the tax percentage. The Basic package's usage cap must be applied before calculating tax on the subtotal.

## Statement

Request package code, pay-per-view days, extra-service amount and city. Calculate the bill using these tables:

| Package | Code | Monthly&nbsp;fee | Pay-per-view |
| --- | --- | --- | --- |
| Basic | 1 | R$65.00 | R$1.20 per day, capped at R$65.00 |
| Advanced | 2 | R$104.00 | R$2.10 per day |
| Premium | 3 | R$137.00 | Exempt |

| City | Tax |
| --- | --- |
| Belo Horizonte | Exempt |
| São Paulo | 1% |
| Rio de Janeiro | 1.5% |
| Other cities | 2% |

Add the monthly fee, pay-per-view and extras; apply tax to that sum and add it to the bill.

## Solution

Select city and package rates, cap Basic pay-per-view at R$65 and apply city tax to the subtotal.

Source file: [C06ex15.java](src/C06ex15.java)
