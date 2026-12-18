<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-03/">Previous</a></td>
</tr>
</table>

# Exercise 04 · Football teams and states

## Description

This exercise associates a football team name with its Brazilian state. Several names can lead to the same answer, forming groups of cases in a multiple selection. The program must use the exercise table's mapping and display the entered team's state.

## Statement

Read a team name from the table and report its state:

| Teams | State |
| --- | --- |
| América, Atlético, Cruzeiro, Villa Nova | Minas Gerais |
| Botafogo, Flamengo, Fluminense, Vasco | Rio de Janeiro |
| Corinthians, Palmeiras, Santos, São Paulo | São Paulo |
| Grêmio, Internacional, Juventude | Rio Grande do Sul |
| Náutico, Santa Cruz, Sport | Pernambuco |

## Solution

Convert the input to uppercase and match it against the grouped team names in switch.

Source file: [C07ex04.java](src/C07ex04.java)
