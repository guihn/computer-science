<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-02/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 01 · Função definida por partes

## Descrição

O programa avalia uma função definida por partes, escolhendo a expressão conforme x seja menor, igual ou maior que 4. Nos dois intervalos abertos, o numerador é o mesmo e o denominador muda para uma raiz quadrada diferente. No ponto x = 4, o resultado é definido diretamente como zero.

## Enunciado

Leia x e calcule e imprima f(x) conforme a definição:

$$f(x)=\begin{cases}\dfrac{5x+3}{\sqrt{16-x^2}}, & x<4 \\ 0, & x=4 \\ \dfrac{5x+3}{\sqrt{x^2-16}}, & x>4\end{cases}$$

## Solução

Calcular as duas expressões e selecionar a primeira para x < 4, zero para x = 4 ou a segunda para x > 4.

### Observações da implementação

As duas expressões são avaliadas antes da condição. Algumas entradas produzem argumento negativo na raiz quadrada ou denominador zero.

Arquivo fonte: [C06ex01.java](src/C06ex01.java)
