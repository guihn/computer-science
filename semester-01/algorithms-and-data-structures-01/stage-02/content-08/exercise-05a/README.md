<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-05/">Previous</a> | <a href="../exercise-06/">Next</a></td>
</tr>
</table>

# Exercise 05a · Election with ties and invalid votes

## Description

This exercise extends the previous election to handle invalid votes and ties. The program must compare valid and invalid totals and decide whether the ballot can produce a result. If the leaders are tied, a second round restricted to those candidates must continue the count.

## Statement

Extend the election of 100 voters and candidates 1 — Fulano, 2 — Ciclano and 3 — Beltrano. Handle two-way and three-way ties by holding a second round with only the tied candidates. Count votes other than 1, 2 or 3 as invalid. If invalid votes exceed the sum of valid votes, report that the election is cancelled; apply this check to the second round as well.

## Solution

Count and confirm invalid votes, check cancellation and run a new vote count for a leading pair of tied candidates.

### Implementation notes

A three-way tie displays a message about electing the oldest candidate instead of holding the requested second round. A repeated tie also uses that message, without reading ages or identifying an oldest candidate.

Source file: [C08ex05a.java](src/C08ex05a.java)
