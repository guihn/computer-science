<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-08/">Previous</a></td>
</tr>
</table>

# Exercise 09 · Average ages by sex

## Description

This exercise calculates two mean ages for a group whose size is chosen by the user. After the initial count, each record contains a name, age and sex. Separate sums and counts allow the female and male group means to be displayed after all records are read.

## Statement

First request the number of people. Then read each person's name, age and sex, using M for male and F for female. At the end, print the mean age of women and the mean age of men separately.

## Solution

Accumulate ages and counts for the recognized M and F options, then calculate the two floating point averages.

### Implementation notes

The accepted input tokens remain M, Masculino, F and Feminino. A group with no participants produces NaN because there is no zero-count check.

Source file: [C08ex09.java](src/C08ex09.java)
