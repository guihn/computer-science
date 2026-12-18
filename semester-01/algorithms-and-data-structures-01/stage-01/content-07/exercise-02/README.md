<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-01/">Previous</a> | <a href="../exercise-03/">Next</a></td>
</tr>
</table>

# Exercise 02 · Grade categories

## Description

This exercise turns three partial grades into a letter category. It first calculates the arithmetic mean and discards its fractional part. The integer part determines a category from the table, practicing multiple selection with discrete values.

## Statement

Read three integer grades between 0 and 10. Calculate the final grade as the integer part of their arithmetic mean and print the category:

| Final&nbsp;grade | Category |
| --- | --- |
| 9 or 10 | A |
| 8 | B |
| 7 | C |
| 5 or 6 | D |
| 1, 2, 3 or 4 | E |

The statement's table does not define a category for a zero final grade.

## Solution

Use integer division for the mean and select the output text with switch.

### Implementation notes

The code contains an additional message for a zero mean and validates the final mean rather than each input grade. The zero message is not defined in the slide table.

Source file: [C07ex02.java](src/C07ex02.java)
