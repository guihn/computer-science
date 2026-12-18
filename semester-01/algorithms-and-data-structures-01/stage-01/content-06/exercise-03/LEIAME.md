<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-02/LEIAME.md">Anterior</a> | <a href="../exercise-04/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 03 · Comissão sobre vendas

## Descrição

O programa calcula a remuneração mensal de um vendedor a partir de suas vendas. O salário combina uma parcela fixa e uma comissão que muda por faixa de faturamento. A saída deve apresentar o total a receber, incluindo a parcela fixa em todas as faixas.

## Enunciado

Solicite o total de vendas do mês e calcule o salário como R$240,00 mais a comissão da tabela:

| Vendas&nbsp;mensais | Comissão |
| --- | --- |
| Até R$1.000,00 | Zero |
| Acima de R$1.000,00 até R$10.000,00 | 10% das vendas |
| Acima de R$10.000,00 | R$1.000,00 fixos |

## Solução

Selecionar uma expressão de salário conforme a faixa de vendas mensais.

### Observações da implementação

Para vendas acima de R$10000, o código original atribui salário total de R$1000 e omite a parcela fixa de R$240.

Arquivo fonte: [C06ex03.java](src/C06ex03.java)
