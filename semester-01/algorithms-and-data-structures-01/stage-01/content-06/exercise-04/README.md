<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-03/">Previous</a> | <a href="../exercise-05/">Next</a></td>
</tr>
</table>

# Exercise 04 · BMI classification exercise

## Description

This exercise practices chained conditions using a classroom BMI table. The program reads a name, height in metres and weight in kilograms, calculates weight divided by squared height and selects a category. The message must associate the name with the result from the exercise bands.

## Statement

Read name, height and weight and report the category defined in this exercise. Calculate BMI = weight / height² and apply:

| BMI | Exercise&nbsp;category |
| --- | --- |
| Below 18 | Undernourished |
| From 18 to below 20 | Underweight |
| From 20 through 25 | Ideal weight |
| Above 25 through 27 | Overweight |
| Above 27 | Obese |

## Solution

Divide weight by squared height and choose the corresponding message through successive comparisons.

### Implementation notes

The classification and messages belong to the classroom program. For BMI above 27, its message differs from the slide label.

Source file: [C06ex04.java](src/C06ex04.java)
