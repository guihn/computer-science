<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a> | <a href="../exercise-04/LEIAME.md">Anterior</a></td>
</tr>
</table>

# Exercício 05 · Ficha funcional de um arquivo texto

## Descrição

O programa transforma uma ficha armazenada em texto em uma apresentação por caixa de diálogo. Ele lê os campos pessoais e profissionais na ordem do arquivo, reúne os documentos e formata o salário. A atividade explora a leitura de um recurso externo ao código e a composição de uma ficha funcional a partir desses dados.

## Enunciado

Leia de um arquivo texto chamado `ficha.txt` o nome, CPF, identidade, título de eleitor, carteira de motorista, salário e empresa de uma pessoa. Apresente a ficha funcional em uma caixa de diálogo, identificando o nome, os documentos, a empresa e o salário.

## Solução

Ler o recurso do classpath na ordem dos campos, consumir a quebra de linha pendente antes da empresa e formatar o salário.

### Observações da implementação

O enunciado chama o arquivo de entrada de ficha.txt; a implementação lê /FirstStage/ficha-funcional.txt. A formatação monetária e a leitura decimal dependem da localidade do ambiente.

Arquivo fonte: [C04ex05.java](src/C04ex05.java)

## Recurso necessário

[ficha-funcional.txt](src/FirstStage/ficha-funcional.txt)

O arquivo texto contém os campos da ficha consumidos pelo programa. Sua localização em FirstStage corresponde ao nome absoluto do recurso no código.

A ficha usa dados fictícios. O nome do arquivo e a referência no código foram atualizados para preservar a privacidade.
