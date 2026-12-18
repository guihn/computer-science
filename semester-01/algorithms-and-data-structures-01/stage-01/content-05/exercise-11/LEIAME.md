<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-10/LEIAME.md">Anterior</a></td>
</tr>
</table>

# Exercício 11 · Campos de um número de cheque

## Descrição

O programa interpreta um número de cheque de nove dígitos como três campos de tamanho fixo. Os primeiros três identificam o banco, os três seguintes identificam a agência e os últimos três representam o sequencial. A saída deve nomear cada campo, mostrando como um único valor numérico pode conter informações independentes.

## Enunciado

Leia um número de cheque composto por código do banco, código da agência e sequencial, com três dígitos em cada parte. Extraia e imprima os três campos separadamente. Por exemplo, 999888777 representa banco 999, agência 888 e sequencial 777.

## Solução

Extrair os três grupos com operações de divisão inteira e resto.

Arquivo fonte: [C05ex11.java](src/C05ex11.java)
