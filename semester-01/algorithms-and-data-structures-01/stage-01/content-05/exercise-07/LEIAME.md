<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-06/LEIAME.md">Anterior</a> | <a href="../exercise-08/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 07 · Função com raízes

## Descrição

A atividade avalia uma expressão que combina divisão, adição, potência e raiz quadrada. O usuário informa x, e o programa deve calcular a função respeitando os agrupamentos da fórmula. O termo x/5 fica dentro da raiz quadrada, junto ao quadrado de x/4 + 1.

## Enunciado

Solicite o valor de x e calcule e imprima:

$$f(x) = \sqrt{\left(\frac{x}{4}+1\right)^2 + \frac{x}{5}}$$

## Solução

Calcular a raiz quadrada de (x/4 + 1)² mais a raiz quinta real de x, preservando o sinal da raiz quinta.

### Observações da implementação

O enunciado usa x/5 dentro da raiz quadrada. O código usa a raiz quinta real de x nesse termo, calculando uma função diferente. Essa diferença não foi alterada no programa.

Arquivo fonte: [C05ex07.java](src/C05ex07.java)
