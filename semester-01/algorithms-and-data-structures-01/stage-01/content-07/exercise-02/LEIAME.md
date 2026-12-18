<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-01/LEIAME.md">Anterior</a> | <a href="../exercise-03/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 02 · Conceitos das notas

## Descrição

A atividade transforma três notas parciais em um conceito por letra. Primeiro é calculada a média aritmética, cuja parte decimal deve ser descartada. A parte inteira determina uma das categorias da tabela, permitindo praticar seleção múltipla com valores discretos.

## Enunciado

Leia três notas inteiras entre 0 e 10. Calcule a nota final como a parte inteira da média aritmética e imprima o conceito:

| Nota&nbsp;final | Conceito |
| --- | --- |
| 9 ou 10 | A |
| 8 | B |
| 7 | C |
| 5 ou 6 | D |
| 1, 2, 3 ou 4 | E |

A tabela do enunciado não define conceito para a nota final zero.

## Solução

Usar divisão inteira na média e selecionar o texto de saída com switch.

### Observações da implementação

O código contém uma mensagem adicional para média zero e valida a média final em vez de cada nota de entrada. A mensagem para zero não está definida na tabela do slide.

Arquivo fonte: [C07ex02.java](src/C07ex02.java)
