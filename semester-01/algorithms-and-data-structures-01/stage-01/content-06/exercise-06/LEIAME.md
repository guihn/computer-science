<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-05/LEIAME.md">Anterior</a> | <a href="../exercise-07/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 06 · Raízes da equação do segundo grau

## Descrição

A atividade calcula as raízes reais de uma equação do segundo grau a partir dos coeficientes A, B e C. O discriminante determina se existem duas raízes distintas, uma raiz repetida ou nenhuma raiz real. O programa deve apresentar apenas o resultado adequado ao caso identificado.

## Enunciado

Solicite A, B e C da função $f(x)=Ax^2+Bx+C$ e calcule e imprima suas raízes reais pela fórmula de Bhaskara:

$$\Delta=B^2-4AC \qquad x=\frac{-B\pm\sqrt{\Delta}}{2A}$$

Distinga os casos de discriminante negativo, nulo e positivo.

## Solução

Calcular o discriminante e informar ausência de raízes reais, uma raiz repetida ou duas raízes distintas.

### Observações da implementação

O programa pressupõe A diferente de zero e não valida essa condição.

Arquivo fonte: [C06ex06.java](src/C06ex06.java)
