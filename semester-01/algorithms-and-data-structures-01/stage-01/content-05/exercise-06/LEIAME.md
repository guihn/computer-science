<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-05/LEIAME.md">Anterior</a> | <a href="../exercise-07/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 06 · Distância de um ponto a uma reta

## Descrição

O programa calcula a menor distância entre um ponto e uma reta do plano. A reta é informada por seus coeficientes A, B e C, enquanto o ponto é definido por x e y. O cálculo combina o valor absoluto da expressão da reta no ponto com a norma dos coeficientes A e B.

## Enunciado

Solicite A, B e C da reta $Ax+By+C=0$ e as coordenadas x e y do ponto. Calcule e imprima:

$$d = \frac{\lvert Ax+By+C\rvert}{\sqrt{A^2+B^2}}$$

## Solução

Dividir |Ax + By + C| pela raiz quadrada de A² + B².

### Observações da implementação

Não há verificação que impeça A e B de serem simultaneamente zero.

Arquivo fonte: [C05ex06.java](src/C05ex06.java)
