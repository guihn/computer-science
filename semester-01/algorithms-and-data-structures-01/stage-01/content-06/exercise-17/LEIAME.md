<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-16/LEIAME.md">Anterior</a></td>
</tr>
</table>

# Exercício 17 · Questionário para vaga de programação

## Descrição

O programa combina respostas booleanas a um questionário de seleção fictício para programadores. As perguntas cobrem formação, experiência, criatividade, trabalho em equipe e preferências profissionais. A aptidão resulta da combinação das respostas obrigatórias com as condições adicionais sobre experiência, liderança e remuneração. Uma mensagem final informa se os critérios foram atendidos.

## Enunciado

Faça as nove perguntas abaixo, com respostas verdadeiro ou falso, e informe se a pessoa atende aos critérios da atividade:

1. Tem curso técnico de programação?
2. Tem curso superior de programação?
3. Tem menos de três anos de experiência em programação?
4. Considera-se uma pessoa criativa?
5. Prefere liderar a ser liderada?
6. Prefere trabalhar sozinha a trabalhar em equipe?
7. É autodidata?
8. Aceitaria remuneração inicial de R$1.500,00?
9. Só aceitaria trabalhar em escritórios na Grande BH?

As respostas 4 e 7 devem ser verdadeiras; 6 e 9, falsas. As demais admitem verdadeiro ou falso, observando as condições do enunciado: quem tem somente curso técnico deve ter mais de três anos de experiência; quem só aceita liderar não pode aceitar salário de até R$1.500,00.

## Solução

Armazenar as comparações das opções das janelas e combiná-las com E, OU, negação e uma comparação de preferências exclusivas.

### Observações da implementação

Os botões estão na ordem Sim/Não, mas toda resposta vira true quando o índice 1 (Não) é selecionado. Isso inverte o significado esperado pelos nomes das variáveis.

Arquivo fonte: [C06ex17.java](src/C06ex17.java)
