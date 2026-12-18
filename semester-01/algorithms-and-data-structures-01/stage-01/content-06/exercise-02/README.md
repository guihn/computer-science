<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-01/">Previous</a> | <a href="../exercise-03/">Next</a></td>
</tr>
</table>

# Exercise 02 · Fine by emission band

## Description

This exercise calculates an environmental fine from a company's emission band. The program reads the quantity of pollutants and must choose between exemption, a fixed fine and a fine proportional to total emissions. Band boundaries must be respected so values at the limits receive the specified treatment.

## Statement

Read pollutant emissions in mg/(t·m²), then calculate and print the fine using the exercise table:

| Quantity | Fine |
| --- | --- |
| Up to 1500 | Exempt |
| Above 1500 through 3500 | R$3,000.00 |
| Above 3500 | R$5,000.00 × pollutant quantity |

## Solution

Prepare the fixed and proportional fines and choose a message using the emission thresholds in the code.

### Implementation notes

The code uses 3000 as the upper limit of the middle band. The statement uses 3500.

Source file: [C06ex02.java](src/C06ex02.java)
