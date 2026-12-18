<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-01/LEIAME.md">Anterior</a> | <a href="../exercise-03/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 02 · Multa por faixa de emissão

## Descrição

A atividade calcula uma multa ambiental pela faixa de emissão de uma empresa. O programa recebe a quantidade de poluentes e deve decidir entre isenção, multa fixa e multa proporcional à quantidade total emitida. Os limites das faixas precisam ser respeitados para que valores nas fronteiras recebam o tratamento previsto.

## Enunciado

Leia a quantidade de poluentes emitidos, em mg/(t·m²), e calcule e imprima a multa segundo a tabela do exercício:

| Quantidade | Multa |
| --- | --- |
| Até 1500 | Isento |
| Acima de 1500 até 3500 | R$3.000,00 |
| Acima de 3500 | R$5.000,00 × quantidade de poluentes |

## Solução

Preparar as multas fixa e proporcional e escolher a mensagem pelos limites de emissão do código.

### Observações da implementação

O código usa 3000 como limite superior da faixa intermediária. O enunciado usa 3500.

Arquivo fonte: [C06ex02.java](src/C06ex02.java)
