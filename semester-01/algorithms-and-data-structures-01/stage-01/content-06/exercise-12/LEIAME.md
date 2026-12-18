<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-11/LEIAME.md">Anterior</a> | <a href="../exercise-13/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 12 · Custos de embalagem e armazenagem

## Descrição

A atividade estima o custo de embalar e armazenar uma produção de bolas até a Copa do Mundo de 2018, contexto usado no enunciado. As bolas defeituosas são descartadas antes do cálculo de caixas e galpões. Como embalagens e espaços são contratados por inteiro, qualquer sobra exige uma caixa ou um galpão adicional.

## Enunciado

Leia a produção total de bolas, a quantidade defeituosa, o preço de cada caixa, os meses até a Copa e o aluguel mensal de um galpão. Cada caixa comporta até 10 bolas e cada galpão até 850 caixas. Calcule o custo total de embalagem mais o custo de armazenamento durante o período. Conte também a última caixa e o último galpão, mesmo incompletos.

## Solução

Arredondar as quantidades de caixas e galpões para cima com Math.ceil e somar os custos de embalagem e aluguel.

Arquivo fonte: [C06ex12.java](src/C06ex12.java)
