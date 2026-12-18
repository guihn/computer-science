<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-05/">Previous</a> | <a href="../exercise-07/">Next</a></td>
</tr>
</table>

# Exercise 06 · Quadratic equation roots

## Description

This exercise calculates the real roots of a quadratic equation from coefficients A, B and C. The discriminant determines whether there are two distinct roots, a repeated root or no real roots. The program must present the result appropriate to the identified case.

## Statement

Request A, B and C for $f(x)=Ax^2+Bx+C$, then calculate and print its real roots using the quadratic formula:

$$\Delta=B^2-4AC \qquad x=\frac{-B\pm\sqrt{\Delta}}{2A}$$

Distinguish negative, zero and positive discriminants.

## Solution

Calculate the discriminant and report no real roots, one repeated root or two distinct roots.

### Implementation notes

The program assumes A is nonzero and does not validate that condition.

Source file: [C06ex06.java](src/C06ex06.java)
