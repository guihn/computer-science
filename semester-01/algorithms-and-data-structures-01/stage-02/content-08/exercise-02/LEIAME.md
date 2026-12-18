<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-01/LEIAME.md">Anterior</a> | <a href="../exercise-03/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 02 · Aprovação ou reprovação de alunos

## Descrição

A atividade verifica a situação de até cinquenta alunos usando nota e frequência em conjunto. A aprovação exige atingir a nota mínima e respeitar o limite de faltas. A entrada especial −1 no campo de nota deve interromper a leitura antes de completar a turma, funcionando como sentinela.

## Enunciado

Leia a nota final e o total de faltas de até 50 alunos. Para cada aluno, informe aprovado quando a nota for pelo menos 65 e as faltas não ultrapassarem 16; nos demais casos, informe reprovado. Interrompa as repetições se a nota digitada for −1.

## Solução

Ler cada registro em um laço, interromper nos limites negativos implementados e testar nota e frequência em conjunto.

### Observações da implementação

O código original encerra quando a nota ou as faltas são menores ou iguais a −1. O enunciado especifica −1 no campo de nota.

Arquivo fonte: [C08ex02.java](src/C08ex02.java)
