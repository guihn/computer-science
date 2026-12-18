<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-07/">Previous</a> | <a href="../exercise-09/">Next</a></td>
</tr>
</table>

# Exercise 08 · Weight interval from BMI

## Description

This exercise uses height to find both endpoints of a weight interval defined by a classroom table. Instead of calculating BMI from a known weight, the program isolates weight in the formula and uses indexes 20 and 25. The output identifies the person and displays the minimum and maximum in kilograms.

## Statement

Read the name and height in metres. Calculate and print the minimum and maximum weights for the exercise's BMI interval of 20 through 25, using BMI = weight / height². In the exercise table, indexes below 20 fall below that band and indexes above 25 fall above it.

## Solution

Multiply squared height by 20 and 25 to obtain the two endpoints.

Source file: [C06ex08.java](src/C06ex08.java)
