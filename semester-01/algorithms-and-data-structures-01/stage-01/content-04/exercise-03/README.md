<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-02/">Previous</a> | <a href="../exercise-04/">Next</a></td>
</tr>
</table>

# Exercise 03 · Pollutant fine table

## Description

The program builds an environmental fine table from parameters chosen by the user. Two emission limits and three fine amounts define the lower, middle and upper bands. The output presents the complete table; this exercise does not read a company's emissions to calculate an individual fine.

## Statement

An environmental department applies fines according to pollutant emissions. Request the two limits and three variable fine amounts, then display these rules:

| Emissions | Fine |
| --- | --- |
| Up to the first limit | First fine amount |
| Above the first limit through the second | Second fine amount |
| Above the second limit | Third amount per unit of pollutant emitted |

## Solution

Read the table parameters and display its three emission bands without calculating a fine for a specific company.

Source file: [C04ex03.java](src/C04ex03.java)
