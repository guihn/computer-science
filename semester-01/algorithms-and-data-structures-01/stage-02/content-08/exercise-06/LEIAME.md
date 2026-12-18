<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-05a/LEIAME.md">Anterior</a> | <a href="../exercise-07/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 06 · Paridade e totais de divisibilidade

## Descrição

O programa realiza três análises sobre a mesma sequência de dez inteiros. A paridade é informada a cada leitura, enquanto uma soma de múltiplos de 4 e uma contagem de múltiplos de 3 são mantidas até o final. Um número pode contribuir para os dois acumulados se atender simultaneamente aos critérios de divisibilidade.

## Enunciado

Leia 10 números inteiros e informe se cada um é par ou ímpar. Ao final, imprima a soma dos números divisíveis por 4 e a quantidade de números divisíveis por 3. Use o resto da divisão inteira para verificar as divisibilidades.

## Solução

Usar restos para classificar cada número e manter a soma e a contagem dentro do laço.

### Observações da implementação

O else if original torna exclusivas as verificações de divisibilidade. Números divisíveis por 4 e por 3 entram na soma, mas ficam fora da contagem de múltiplos de 3.

Arquivo fonte: [C08ex06.java](src/C08ex06.java)
