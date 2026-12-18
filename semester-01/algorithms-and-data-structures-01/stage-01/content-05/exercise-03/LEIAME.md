<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-02/LEIAME.md">Anterior</a> | <a href="../exercise-04/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 03 · Cálculo de imposto de renda

## Descrição

A atividade simula uma retenção de imposto com regras fixadas para o exercício. O salário e a quantidade de dependentes determinam uma base reduzida por uma dedução por pessoa. Sobre essa base deve ser aplicado o percentual indicado no enunciado para obter o valor retido.

## Enunciado

Solicite o salário e o número de dependentes. Calcule e apresente o imposto de renda pelas regras do exercício:

- Líquido = salário − número de dependentes × R$60,00.
- Imposto de renda = 15% do líquido.

## Solução

Subtrair o desconto por dependentes do salário e aplicar o percentual informado na janela.

### Observações da implementação

O código solicita o percentual do imposto. O enunciado fixa 15%. O valor exibido como líquido é a base de cálculo antes desse imposto.

Arquivo fonte: [C05ex03.java](src/C05ex03.java)
