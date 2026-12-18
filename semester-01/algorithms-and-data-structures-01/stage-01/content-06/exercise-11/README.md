<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-10/">Previous</a> | <a href="../exercise-12/">Next</a></td>
</tr>
</table>

# Exercise 11 · Volleyball match points

## Description

The program converts a volleyball match score into points for each team. It must identify the winner from the sets and distinguish 3–0 or 3–1 wins from a 3–2 win. The output associates both team names with their calculated points.

## Statement

Read both team names and how many sets each won. Apply the exercise scoring rules:

| Winner's&nbsp;score | Winner's&nbsp;points | Loser's&nbsp;points |
| --- | --- | --- |
| 3–0 or 3–1 | 3 | 0 |
| 3–2 | 2 | 1 |

Report each team's points regardless of the order in which the names were entered.

## Solution

Award 3–0 points for 3–0 or 3–1 set scores and 2–1 points for a 3–2 score, with symmetric cases.

### Implementation notes

Unrecognized scores assign 69 points to each team in the implementation.

Source file: [C06ex11.java](src/C06ex11.java)
