<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-02/">Previous</a> | <a href="../exercise-04/">Next</a></td>
</tr>
</table>

# Exercise 03 · Pass and fail totals

## Description

The program extends individual student classification with class-wide counts. Each grade and absence count determines pass or fail status and updates the corresponding counter. After the fifty required records, the totals must show the distribution of results.

## Statement

Read the final grade and absences of 50 students. Report each student's status: passed with grade ≥ 65 and absences ≤ 16, or failed otherwise. At the end, print how many students passed and how many failed.

## Solution

Maintain separate counters while applying the grade ≥ 65 and absences ≤ 16 condition to each record.

### Implementation notes

The loop processes three students, matching the reduced example in the slide, rather than the full group of 50.

Source file: [C08ex03.java](src/C08ex03.java)
