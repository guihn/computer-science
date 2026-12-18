<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-04/">Previous</a></td>
</tr>
</table>

# Exercise 05 · Employee record from a text file

## Description

The program turns a record stored in a text file into a dialog presentation. It reads personal and employment fields in file order, groups the identification documents and formats the salary. The exercise explores reading a resource outside the code and assembling an employee record from its data.

## Statement

Read a person's name, CPF, identity document, voter registration, driver's license, salary and employer from a text file named `ficha.txt`. Display the employee record in a dialog box with labeled name, documents, employer and salary fields.

## Solution

Read the classpath resource in field order, consume the pending line break before the company name and format the salary.

### Implementation notes

The statement names the input file ficha.txt; the implementation reads /FirstStage/ficha-funcional.txt. Currency formatting and decimal parsing depend on the runtime locale.

Source file: [C04ex05.java](src/C04ex05.java)

## Required resource

[ficha-funcional.txt](src/FirstStage/ficha-funcional.txt)

The text file contains the record fields consumed by the program. Its location under FirstStage matches the absolute resource name in the source.

The employee record uses fictional data. The filename and its reference in the code were updated for privacy.
