<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-13/LEIAME.md">Anterior</a> | <a href="../exercise-15/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 14 · Inversão de quatro dígitos

## Descrição

A atividade inverte a ordem dos algarismos de um número inteiro de quatro dígitos. Antes da decomposição, o programa deve verificar se a entrada possui o tamanho exigido. Para uma entrada válida, a saída começa pelas unidades e termina pelos milhares; entradas inválidas recebem uma mensagem explicativa.

## Enunciado

Leia um inteiro de quatro dígitos e imprima-o de trás para frente. Verifique a quantidade de dígitos antes de inverter; se for diferente de quatro, informe “NÚMERO TEM QUE TER 4 DÍGITOS”. Use divisão inteira e resto para decompor o número.

## Solução

Rejeitar valores fora de 1000–9999, extrair os dígitos e concatená-los das unidades aos milhares.

### Observações da implementação

A mensagem original de entrada pede cinco dígitos e alguns títulos indicam Conteúdo 05, embora a validação e a atividade correspondam a quatro dígitos e ao Conteúdo 06.

Arquivo fonte: [C06ex14.java](src/C06ex14.java)
