<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-05/LEIAME.md">Anterior</a> | <a href="../exercise-06/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 05a · Eleição com empates e votos nulos

## Descrição

A atividade amplia a eleição anterior para tratar votos nulos e empates. O programa deve comparar os votos válidos com os nulos e decidir se a votação pode produzir um resultado. Se houver empate entre líderes, um segundo turno restrito aos candidatos empatados deve continuar a apuração.

## Enunciado

Complemente a eleição de 100 eleitores e dos candidatos 1 — Fulano, 2 — Ciclano e 3 — Beltrano. Preveja empate duplo ou triplo; nesses casos, realize segundo turno apenas com os candidatos empatados. Conte como nulos os votos diferentes de 1, 2 ou 3. Se os nulos superarem a soma dos votos válidos, informe que a eleição está anulada; aplique também essa verificação ao segundo turno.

## Solução

Contar e confirmar votos nulos, verificar a anulação e realizar nova votação para dois candidatos empatados na liderança.

### Observações da implementação

O empate triplo exibe uma mensagem sobre eleger o candidato mais velho em vez de realizar o segundo turno solicitado. Um novo empate também usa essa mensagem, sem ler idades nem identificar o candidato mais velho.

Arquivo fonte: [C08ex05a.java](src/C08ex05a.java)
