<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-06/">Previous</a> | <a href="../exercise-08/">Next</a></td>
</tr>
</table>

# Exercise 07 · Function with roots

## Description

This exercise evaluates an expression combining division, addition, a power and a square root. The user enters x, and the program must calculate the function while respecting its grouped terms. The x/5 term belongs inside the square root alongside the square of x/4 + 1.

## Statement

Request x, then calculate and print:

$$f(x) = \sqrt{\left(\frac{x}{4}+1\right)^2 + \frac{x}{5}}$$

## Solution

Calculate the square root of (x/4 + 1)² plus the real fifth root of x, preserving the sign of the fifth root.

### Implementation notes

The statement uses x/5 inside the square root. The code instead uses the real fifth root of x, so it evaluates a different function. This difference has not been changed in the program.

Source file: [C05ex07.java](src/C05ex07.java)
