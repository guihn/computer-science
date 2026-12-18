<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-03/LEIAME.md">Anterior</a> | <a href="../exercise-05/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 04 · Exercício de classificação por IMC

## Descrição

A atividade pratica condições encadeadas usando uma tabela didática de IMC. O programa recebe nome, altura em metros e peso em quilogramas, calcula a razão entre peso e altura ao quadrado e seleciona uma classificação. A mensagem deve associar o nome ao resultado obtido pelas faixas do exercício.

## Enunciado

Leia nome, altura e peso e informe a classificação definida nesta atividade. Calcule IMC = peso / altura² e aplique:

| IMC | Classificação&nbsp;do&nbsp;exercício |
| --- | --- |
| Menor que 18 | Desnutrida |
| De 18 até menos de 20 | Abaixo do peso |
| De 20 a 25 | Peso ideal |
| Acima de 25 até 27 | Acima do peso |
| Acima de 27 | Obesa |

## Solução

Dividir o peso pelo quadrado da altura e escolher a mensagem correspondente por comparações sucessivas.

### Observações da implementação

A classificação e as mensagens pertencem ao programa didático. Para IMC acima de 27, a mensagem difere do rótulo do slide.

Arquivo fonte: [C06ex04.java](src/C06ex04.java)
