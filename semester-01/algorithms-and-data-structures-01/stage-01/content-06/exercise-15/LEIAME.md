<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-14/LEIAME.md">Anterior</a> | <a href="../exercise-16/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 15 · Conta de televisão por assinatura

## Descrição

O programa compõe uma conta mensal de TV a cabo com cobrança fixa, consumo diário, serviços extras e imposto municipal. O pacote determina o preço fixo e a regra do pay-per-view, enquanto a cidade determina o percentual de imposto. A atividade exige aplicar o limite de cobrança do pacote Basic antes de calcular o imposto sobre o subtotal.

## Enunciado

Solicite código do pacote, dias de pay-per-view, valor dos extras e cidade. Calcule a conta pelas tabelas:

| Pacote | Código | Mensalidade | Pay-per-view |
| --- | --- | --- | --- |
| Basic | 1 | R$65,00 | R$1,20 por dia, limitado a R$65,00 |
| Advanced | 2 | R$104,00 | R$2,10 por dia |
| Premium | 3 | R$137,00 | Isento |

| Cidade | Imposto |
| --- | --- |
| Belo Horizonte | Isento |
| São Paulo | 1% |
| Rio de Janeiro | 1,5% |
| Demais cidades | 2% |

Some mensalidade, pay-per-view e extras; aplique o imposto sobre essa soma e acrescente-o ao valor da conta.

## Solução

Selecionar as taxas por cidade e pacote, limitar o pay-per-view Basic a R$65 e aplicar o imposto da cidade sobre o subtotal.

Arquivo fonte: [C06ex15.java](src/C06ex15.java)
