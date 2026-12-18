<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-12/">Previous</a> | <a href="../exercise-14/">Next</a></td>
</tr>
</table>

# Exercise 13 · Game duration

## Description

The program calculates elapsed time between the start and end of a game played on the same day. Hours and minutes are read into four integer variables, and the difference must be presented in those units. When the ending minutes are smaller than the starting minutes, the calculation must borrow an hour.

## Statement

Read starting hour, starting minute, ending hour and ending minute into separate integer variables. Assume the game ended on the day it began. Calculate the duration and display “The game lasted xxx hours and yyy minutes”.

## Solution

Subtract the times and borrow one hour when the minute difference is negative.

Source file: [C06ex13.java](src/C06ex13.java)
