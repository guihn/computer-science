<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-04/LEIAME.md">Anterior</a> | <a href="../exercise-06/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 05 · Conversão de temperaturas

## Descrição

A atividade converte uma temperatura de entrada para duas escalas diferentes. O usuário informa Celsius e recebe os valores correspondentes em Kelvin e Fahrenheit. O exercício exige reorganizar as relações entre as escalas para que ambas as saídas sejam calculadas diretamente a partir da mesma entrada.

## Enunciado

Leia uma temperatura em Celsius e apresente os valores equivalentes em Kelvin e Fahrenheit. As relações adotadas no enunciado são:

$$C = K - 273 \qquad C = \frac{5F - 160}{9}$$

## Solução

Somar 273.15 para Kelvin e calcular 1.8 vezes Celsius mais 32 para Fahrenheit.

### Observações da implementação

A implementação usa 273.15 na conversão para Kelvin. O exemplo do slide usa o deslocamento arredondado 273.

Arquivo fonte: [C05ex05.java](src/C05ex05.java)
