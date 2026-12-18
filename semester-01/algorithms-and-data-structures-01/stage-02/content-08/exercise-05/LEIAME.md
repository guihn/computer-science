<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-04/LEIAME.md">Anterior</a> | <a href="../exercise-05a/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 05 · Apuração de votos

## Descrição

O programa apura uma eleição simulada com cem eleitores e três candidatos. Cada voto é identificado por um código numérico e acrescentado ao total do candidato correspondente. Depois da leitura, a comparação dos três totais determina o vencedor nas condições simplificadas do enunciado.

## Enunciado

Apure os votos dos 100 eleitores de uma cidade, todos participantes da eleição. Use os códigos 1 para Fulano, 2 para Ciclano e 3 para Beltrano. Imprima a quantidade de votos de cada candidato e o nome do vencedor. Considere que não há votos brancos, nulos ou empates.

## Solução

Contar cada código válido e comparar os totais. Decrementar o contador do laço para repetir uma entrada inválida.

Arquivo fonte: [C08ex05.java](src/C08ex05.java)
