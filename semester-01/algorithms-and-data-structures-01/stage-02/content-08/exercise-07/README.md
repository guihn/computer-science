<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-06/">Previous</a> | <a href="../exercise-08/">Next</a></td>
</tr>
</table>

# Exercise 07 · Age statistics

## Description

This exercise produces age statistics for a class of fifty students. Every age contributes to the overall mean, but only those meeting the limits enter the specific counters. The requested groups are students aged up to 12 and students older than 30.

## Statement

Read the name and age of 50 students. Calculate and print how many are aged up to 12, how many are older than 30, and the mean of all entered ages.

## Solution

Accumulate all ages, maintain age band counters and divide the total age by the record count.

### Implementation notes

The original condition includes age 30 in the upper group, whereas the statement asks for ages above 30.

Source file: [C08ex07.java](src/C08ex07.java)
