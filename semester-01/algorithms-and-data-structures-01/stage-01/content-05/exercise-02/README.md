<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-01/">Previous</a> | <a href="../exercise-03/">Next</a></td>
</tr>
</table>

# Exercise 02 · Sphere area and volume

## Description

From a single radius, the program calculates two measurements of a sphere: its surface area and volume. Each result uses a different power of the radius, squared for area and cubed for volume. The exercise uses the specified value of π and presents the two measurements separately.

## Statement

Read a sphere's radius R, then calculate and print its surface area and volume. Use π = 3.1416 and these formulas:

$$A = 4\pi R^2 \qquad V = \frac{4}{3}\pi R^3$$

## Solution

Apply 4πr² for the surface area and (4/3)πr³ for the volume, using floating point division.

Source file: [C05ex02.java](src/C05ex02.java)
