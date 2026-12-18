<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-07/LEIAME.md">Anterior</a> | <a href="../exercise-09/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 08 · Estatísticas de notas e frequência

## Descrição

O programa combina a situação individual dos alunos com duas estatísticas da turma. A média deve considerar somente as notas de quem foi aprovado, enquanto a contagem de faltas excessivas independe da nota. Isso exige separar os critérios de classificação, acumulação de notas e controle de frequência.

## Enunciado

Leia nota final e faltas de 50 alunos. Informe aprovado quando nota ≥ 65 e faltas ≤ 16; caso contrário, informe reprovado. Ao final, imprima a média das notas dos aprovados e a quantidade de alunos com mais de 16 faltas.

## Solução

Classificar cada registro, atualizar as variáveis de nota e frequência e dividir o valor de nota armazenado pela quantidade de aprovados.

### Observações da implementação

O original usa três registros. A atribuição allNotesApproved =+ finalNote substitui o valor anterior em vez de acumulá-lo. A divisão final é inteira e falha quando ninguém é aprovado.

Arquivo fonte: [C08ex08.java](src/C08ex08.java)
