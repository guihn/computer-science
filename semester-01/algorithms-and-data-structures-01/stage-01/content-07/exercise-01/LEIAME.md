<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-02/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 01 · Prêmios de loteria esportiva

## Descrição

O programa determina o prêmio de uma aposta a partir da quantidade de acertos em 13 jogos. As faixas menores resultam em ausência de prêmio ou em um novo cartão, enquanto 11, 12 e 13 acertos correspondem a valores em dinheiro. A saída deve identificar o apostador e o prêmio associado ao seu total.

## Enunciado

Leia o nome do apostador e sua quantidade de acertos. Calcule e imprima o prêmio conforme a tabela da atividade:

| Acertos | Prêmio |
| --- | --- |
| Até 5 | Nenhum |
| De 6 a 10 | Outro cartão |
| 11 | R$100,00 |
| 12 | R$1.000,00 |
| 13 | R$50.000,00 |

## Solução

Tratar as faixas baixas de acertos com if e selecionar o prêmio de 11, 12 ou 13 acertos com switch.

Arquivo fonte: [C07ex01.java](src/C07ex01.java)
