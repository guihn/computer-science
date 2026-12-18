<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-02/">Previous</a> | <a href="../exercise-04/">Next</a></td>
</tr>
</table>

# Exercise 03 · Hypotenuse

## Description

The program determines the hypotenuse of a right triangle from the lengths of its two legs. It applies the Pythagorean theorem by adding the squared lengths and taking the square root. This page contains the `C03ex03` solution and the `CalculaHipotenusa` example on which the exercise is based.

## Statement

Adapt the `CalculaHipotenusa` example to the class name `C03ex03`. Enter the lengths of both legs and calculate the hypotenuse. For lengths of 10 and 15, check that the result is approximately 18.0277.

## Solution

Square each leg, add the squares and raise the sum to the power 1/2.

### Hypotenuse

Source file: [C03ex03.java](src/C03ex03.java)

### Additional hypotenuse example

Calculate the hypotenuse inside a try block that closes the Scanner automatically.

The second prompt still says leg 1 although its input is stored in cateto2. The original package is Etapa1.Stage1.

Source file: [CalculaHipotenusa.java](src/CalculaHipotenusa.java)
