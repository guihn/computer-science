<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-05/">Previous</a> | <a href="../exercise-07/">Next</a></td>
</tr>
</table>

# Exercise 06 · Distance from a point to a line

## Description

The program calculates the shortest distance between a point and a line in the plane. The line is entered through coefficients A, B and C, while x and y define the point. The calculation combines the absolute value of the line expression at the point with the norm of coefficients A and B.

## Statement

Request A, B and C for the line $Ax+By+C=0$ and the point's x and y coordinates. Calculate and print:

$$d = \frac{\lvert Ax+By+C\rvert}{\sqrt{A^2+B^2}}$$

## Solution

Divide |Ax + By + C| by the square root of A² + B².

### Implementation notes

There is no check preventing A and B from both being zero.

Source file: [C05ex06.java](src/C05ex06.java)
