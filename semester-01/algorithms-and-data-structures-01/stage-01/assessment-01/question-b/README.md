<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../question-a/">Previous</a> | <a href="../question-c/">Next</a></td>
</tr>
</table>

# Question B · Armstrong number

## Description

The program checks whether a positive three-digit integer is an Armstrong number. After validating the range from 100 to 999, it extracts hundreds, tens and units and adds the cubes of the three digits. Comparison with the input determines the final message. This description is based on the program's behavior.

## Statement

The original statement for this question is unavailable. The description and solution below document the check implemented in the code.

## Solution

Validate 100–999, extract hundreds, tens and units and compare the sum of their cubes with the original number.

### Implementation notes

The prompt says up to three digits, but the validation accepts exactly three positive digits.

Source file: [D30912B.java](src/D30912B.java)
