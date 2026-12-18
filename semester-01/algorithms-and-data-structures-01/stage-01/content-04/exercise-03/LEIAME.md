<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-02/LEIAME.md">Anterior</a> | <a href="../exercise-04/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 03 · Tabela de multas por poluentes

## Descrição

O programa monta uma tabela de multas ambientais a partir de parâmetros definidos pelo usuário. São informados dois limites de emissão e três valores de multa, que compõem as faixas inferior, intermediária e superior. A saída apresenta a tabela completa; esta atividade não recebe a emissão de uma empresa para calcular uma multa individual.

## Enunciado

Uma secretaria ambiental aplica multas conforme a quantidade de poluentes emitidos. Solicite os dois limites e os três valores variáveis da tabela e apresente as regras:

| Quantidade&nbsp;emitida | Multa |
| --- | --- |
| Até o primeiro limite | Primeiro valor de multa |
| Acima do primeiro limite até o segundo | Segundo valor de multa |
| Acima do segundo limite | Terceiro valor por unidade de poluente emitida |

## Solução

Ler os parâmetros da tabela e exibir suas três faixas de emissão sem calcular a multa de uma empresa específica.

Arquivo fonte: [C04ex03.java](src/C04ex03.java)
