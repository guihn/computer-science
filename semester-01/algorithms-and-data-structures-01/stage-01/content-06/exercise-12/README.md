<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-11/">Previous</a> | <a href="../exercise-13/">Next</a></td>
</tr>
</table>

# Exercise 12 · Packaging and warehouse costs

## Description

This exercise estimates the cost of packaging and storing a production of balls until the 2018 World Cup, the setting used in the statement. Defective balls are discarded before calculating boxes and warehouses. Because packaging and storage are purchased in whole units, any remainder requires an additional box or warehouse.

## Statement

Read total ball production, the defective quantity, the price per box, months until the World Cup and monthly rent per warehouse. Each box holds up to 10 balls and each warehouse up to 850 boxes. Calculate the total packaging cost plus storage cost over the period. Count the last box and warehouse even when partly filled.

## Solution

Round box and warehouse counts upward with Math.ceil, then add packaging and rental costs.

Source file: [C06ex12.java](src/C06ex12.java)
