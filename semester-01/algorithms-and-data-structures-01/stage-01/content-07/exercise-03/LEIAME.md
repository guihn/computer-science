<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-02/LEIAME.md">Anterior</a> | <a href="../exercise-04/LEIAME.md">Próximo</a></td>
</tr>
</table>

# Exercício 03 · Multa por atraso

## Descrição

O programa simula uma multa por atraso no pagamento de um imposto usando uma tabela didática. Valor do imposto e dias de atraso determinam a faixa e os componentes da penalidade. Algumas faixas usam apenas percentual, enquanto outras acrescentam uma parcela diária; a saída pedida é o valor da multa.

## Enunciado

Leia o valor do imposto e os dias de atraso. Calcule e imprima a multa:

| Dias&nbsp;de&nbsp;atraso | Multa |
| --- | --- |
| Até 5 | Isenta |
| De 6 a 8 | 2% do imposto |
| De 9 a 10 | 10% do imposto + 0,5% do imposto por dia de atraso |
| Acima de 10 | 150% do imposto + R$1,00 por dia de atraso |

## Solução

Usar switch para selecionar isenção, 2%, 10% mais 0.5% por dia ou 150% mais R$1 por dia.

Arquivo fonte: [C07ex03.java](src/C07ex03.java)
