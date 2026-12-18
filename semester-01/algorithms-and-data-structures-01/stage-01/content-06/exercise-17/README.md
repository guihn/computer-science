<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../../">Index</a> | <a href="../">Parent folder</a> | <a href="../exercise-16/">Previous</a></td>
</tr>
</table>

# Exercise 17 · Programming job questionnaire

## Description

The program combines Boolean answers to a fictional programmer selection questionnaire. Questions cover education, experience, creativity, teamwork and professional preferences. Eligibility results from combining mandatory answers with additional conditions involving experience, leadership and pay. A final message reports whether the criteria have been met.

## Statement

Ask the following nine questions with true or false answers, then report whether the person meets the exercise criteria:

1. Do you have technical programming education?
2. Do you have a higher-education qualification in programming?
3. Do you have less than three years of programming experience?
4. Do you consider yourself creative?
5. Do you prefer leading to being led?
6. Do you prefer working alone to working in a team?
7. Are you self-taught?
8. Would you accept initial pay of R$1,500.00?
9. Would you only accept work in offices in Greater Belo Horizonte?

Answers 4 and 7 must be true; 6 and 9 must be false. The others allow true or false subject to the statement's conditions: someone with only technical education must have more than three years of experience; someone who only accepts leadership must not accept pay of up to R$1,500.00.

## Solution

Store the dialog option comparisons and combine them with AND, OR, negation and an exclusive preference comparison.

### Implementation notes

The buttons are ordered Yes/No, but every answer is converted to true when option index 1 (No) is selected. This reverses the meaning expected by the variable names.

Source file: [C06ex17.java](src/C06ex17.java)
