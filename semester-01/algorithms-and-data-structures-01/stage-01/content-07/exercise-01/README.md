<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-02/">Next</a></td>
</tr>
</table>

# Exercise 01 · Sports lottery prizes

## Description

The program determines a betting prize from the number of correct predictions across 13 games. Lower bands produce no prize or another slip, while 11, 12 and 13 correct predictions correspond to cash amounts. The output must identify the bettor and the prize associated with their total.

## Statement

Read the bettor's name and number of correct predictions. Calculate and print the prize using the exercise table:

| Correct&nbsp;predictions | Prize |
| --- | --- |
| Up to 5 | None |
| From 6 through 10 | Another slip |
| 11 | R$100.00 |
| 12 | R$1,000.00 |
| 13 | R$50,000.00 |

## Solution

Handle the low score bands with if statements and select the cash prize for 11, 12 or 13 correct predictions with switch.

Source file: [C07ex01.java](src/C07ex01.java)
