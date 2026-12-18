<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-02/LEIAME.md">Anterior</a> | <a href="../exercise-04/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 03 · Totais de aprovados e reprovados

## Descrição

O programa amplia a classificação individual de alunos com uma contagem geral da turma. Cada nota e quantidade de faltas determina aprovação ou reprovação e atualiza o contador correspondente. Ao final das cinquenta leituras previstas, os totais devem mostrar a distribuição dos resultados.

## Enunciado

Leia nota final e faltas de 50 alunos. Informe a situação de cada um: aprovado com nota ≥ 65 e faltas ≤ 16, ou reprovado nos demais casos. Ao final, imprima quantos alunos foram aprovados e quantos foram reprovados.

## Solução

Manter contadores separados ao aplicar a condição nota ≥ 65 e faltas ≤ 16 a cada registro.

### Observações da implementação

O laço processa três alunos, correspondendo ao exemplo reduzido do slide, em vez da turma completa de 50.

Arquivo fonte: [C08ex03.java](src/C08ex03.java)
