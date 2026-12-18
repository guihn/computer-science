<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-01/">Previous</a> | <a href="../exercise-03/">Next</a></td>
</tr>
</table>

# Exercise 02 · Student pass or fail

## Description

This exercise checks the status of up to fifty students using grade and attendance together. Passing requires meeting the minimum grade and staying within the absence limit. The special grade input −1 must end reading before the full class is processed, acting as a sentinel.

## Statement

Read the final grade and absence count of up to 50 students. For each student, report passed when the grade is at least 65 and absences do not exceed 16; otherwise report failed. Stop the repetitions if the entered grade is −1.

## Solution

Read each record inside a loop, interrupt on the implemented negative thresholds and test the grade and attendance together.

### Implementation notes

The original code stops for grade or absences less than or equal to −1. The statement specifies −1 in the grade field.

Source file: [C08ex02.java](src/C08ex02.java)
