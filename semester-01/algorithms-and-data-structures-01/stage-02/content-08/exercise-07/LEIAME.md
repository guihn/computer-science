<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-06/LEIAME.md">Anterior</a> | <a href="../exercise-08/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 07 · Estatísticas de idades

## Descrição

A atividade produz estatísticas de idade para uma turma de cinquenta alunos. Todas as idades participam da média geral, mas apenas as que atendem aos limites entram nos contadores específicos. Os grupos pedidos são alunos com até 12 anos e alunos com mais de 30 anos.

## Enunciado

Leia nome e idade de 50 alunos. Calcule e imprima quantos têm até 12 anos, quantos têm mais de 30 anos e a média de todas as idades informadas.

## Solução

Acumular todas as idades, manter contadores por faixa e dividir a soma das idades pela quantidade de registros.

### Observações da implementação

A condição original inclui a idade de 30 anos na faixa superior, enquanto o enunciado pede idades acima de 30.

Arquivo fonte: [C08ex07.java](src/C08ex07.java)
