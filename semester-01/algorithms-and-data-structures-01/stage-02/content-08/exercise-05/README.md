<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-04/">Previous</a> | <a href="../exercise-05a/">Next</a></td>
</tr>
</table>

# Exercise 05 · Election vote count

## Description

The program counts a simulated election with one hundred voters and three candidates. Each vote is identified by a numeric code and added to the corresponding candidate's total. After reading all votes, comparing the three totals determines the winner under the statement's simplified conditions.

## Statement

Count the votes of a city's 100 voters, all of whom participated. Use code 1 for Fulano, 2 for Ciclano and 3 for Beltrano. Print each candidate's vote count and the winner's name. Assume no blank votes, invalid votes or ties.

## Solution

Count each valid candidate code and compare the totals. Decrement the loop counter to retry invalid input.

Source file: [C08ex05.java](src/C08ex05.java)
