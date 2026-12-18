<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-07/">Previous</a> | <a href="../exercise-09/">Next</a></td>
</tr>
</table>

# Exercise 08 · Grades and attendance statistics

## Description

The program combines individual student status with two class statistics. The mean must include only the grades of students who passed, while the excessive-absence count is independent of grade. This requires separating classification, grade accumulation and attendance criteria.

## Statement

Read the final grade and absences of 50 students. Report passed when grade ≥ 65 and absences ≤ 16; otherwise report failed. At the end, print the mean grade of students who passed and the number of students with more than 16 absences.

## Solution

Classify each record, update the grade and attendance variables and divide the stored grade value by the pass count.

### Implementation notes

The original uses three records. The assignment allNotesApproved =+ finalNote replaces the previous value instead of accumulating it. The final division is integer division and fails when nobody passes.

Source file: [C08ex08.java](src/C08ex08.java)
