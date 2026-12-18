<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-08/LEIAME.md">Anterior</a></td>
</tr>
</table>

# Exercício 09 · Médias de idade por sexo

## Descrição

A atividade calcula duas médias de idade para um conjunto de pessoas de tamanho definido pelo usuário. Após a quantidade inicial, cada registro contém nome, idade e sexo. Somas e contagens separadas permitem apresentar a média do grupo feminino e a do masculino ao final da leitura.

## Enunciado

Solicite primeiro a quantidade de pessoas. Depois, leia nome, idade e sexo de cada uma, usando M para masculino e F para feminino. Ao final, imprima separadamente a idade média das mulheres e a idade média dos homens.

## Solução

Acumular idades e contagens das opções M e F reconhecidas e calcular as duas médias em ponto flutuante.

### Observações da implementação

Os valores de entrada aceitos permanecem M, Masculino, F e Feminino. Um grupo sem participantes produz NaN porque não há verificação de contagem zero.

Arquivo fonte: [C08ex09.java](src/C08ex09.java)
