<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-02/">Next</a></td>
</tr>
</table>

# Exercise 01 · Piecewise function

## Description

The program evaluates a piecewise function by choosing an expression according to whether x is less than, equal to or greater than 4. The two open intervals share a numerator but use different square-root denominators. At x = 4, the result is defined directly as zero.

## Statement

Read x, then calculate and print f(x) according to this definition:

$$f(x)=\begin{cases}\dfrac{5x+3}{\sqrt{16-x^2}}, & x<4 \\ 0, & x=4 \\ \dfrac{5x+3}{\sqrt{x^2-16}}, & x>4\end{cases}$$

## Solution

Calculate the two expressions, then select the first for x < 4, zero for x = 4 or the second for x > 4.

### Implementation notes

Both expressions are evaluated before the conditional. Some inputs produce a negative square-root argument or a zero denominator.

Source file: [C06ex01.java](src/C06ex01.java)
