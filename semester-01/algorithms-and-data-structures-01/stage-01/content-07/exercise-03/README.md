<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-02/">Previous</a> | <a href="../exercise-04/">Next</a></td>
</tr>
</table>

# Exercise 03 · Late payment fine

## Description

The program models a late tax-payment fine using a classroom table. Tax amount and overdue days determine the band and penalty components. Some bands use only a percentage, while others add a daily component; the requested output is the fine amount.

## Statement

Read the tax amount and overdue days. Calculate and print the fine:

| Overdue&nbsp;days | Fine |
| --- | --- |
| Up to 5 | Exempt |
| From 6 through 8 | 2% of tax |
| From 9 through 10 | 10% of tax + 0.5% of tax per overdue day |
| Above 10 | 150% of tax + R$1.00 per overdue day |

## Solution

Use switch to select exemption, 2%, 10% plus 0.5% per day, or 150% plus R$1 per day.

Source file: [C07ex03.java](src/C07ex03.java)
