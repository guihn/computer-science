<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a></td>
</tr>
</table>

# Registros de execução

Logs JSON originais e capturas documentam testes de integração e de navegador. T09_inicial registra a falha inicial de extração; T09 registra a repetição corrigida. As saídas registradas são evidências históricas e não são carregadas como respostas da aplicação.

- [T01.json](T01.json)
- [T02.json](T02.json)
- [T03.json](T03.json)
- [T04.json](T04.json)
- [T05.json](T05.json)
- [T06.json](T06.json)
- [T07.json](T07.json)
- [T08.json](T08.json)
- [T09.json](T09.json)
- [T09_inicial.json](T09_inicial.json)
- [T10.json](T10.json)
- [T11.json](T11.json)
- [ajuste_terminologia.json](ajuste_terminologia.json)
- [alerta_real.png](alerta_real.png)
- [auditoria_distribuicao.json](auditoria_distribuicao.json)
- [cliente_google.json](cliente_google.json)
- [componentes_windows.json](componentes_windows.json)
- [conexao_google.png](conexao_google.png)
- [conexao_real.json](conexao_real.json)
- [conferencia_real.png](conferencia_real.png)
- [fluxo_navegador_real.json](fluxo_navegador_real.json)
- [interface.json](interface.json)
- [interface_desktop.png](interface_desktop.png)
- [interface_mobile.png](interface_mobile.png)
- [interface_portatil_windows.png](interface_portatil_windows.png)
- [portabilidade_ci.json](portabilidade_ci.json)
- [recomendacao_real.png](recomendacao_real.png)
- [resumo_llm.json](resumo_llm.json)
- [resumo_llm_inicial.json](resumo_llm_inicial.json)

Arquivo fonte: [testes_deterministicos.txt](testes_deterministicos.txt)

A validação do pacote Windows anterior permanece como evidência histórica; não valida a revisão local atual.

[`gestao_real.json`](gestao_real.json) registra respostas reais P05/P06 e o alerta P04 de conferência, com entradas e baixa sintéticas de teste. [`relatorio_semanal_real.png`](relatorio_semanal_real.png) e [`atendimento_real.png`](atendimento_real.png) mostram a interface correspondente. Resultados anteriores do pacote Windows descrevem a base anterior; a revisão atual também passou na verificação nativa Windows.

## Registros da revisão final

[`limites_p02_sem_calculo.json`](limites_p02_sem_calculo.json) preserva classificações divergentes da política determinística; a aplicação bloqueou esses resultados. [`T08_limite_inicial.json`](T08_limite_inicial.json) e [`T08_limite_com_exemplos.json`](T08_limite_com_exemplos.json) preservam as repetições com falha no fluxo completo. [`limites_p02_reais.json`](limites_p02_reais.json) registra os dez casos aprovados do P02 após o fornecimento do cálculo conferido por Python. Repetições não constituem amostras independentes.

[`gestao_cenarios_reais.json`](gestao_cenarios_reais.json) registra seis casos adicionais de relatório/atendimento com Gemini real. O campo `passou` verifica os contratos de dados e acionamento especificados; não certifica qualidade jurídica ou sanitária. [`gestao_cenarios_antes_guardrail.json`](gestao_cenarios_antes_guardrail.json) preserva as respostas anteriores; a revisão qualitativa reforçou o P06 contra afirmações abrangentes sobre produtos dentro da validade.

[`exportacao_interface.json`](exportacao_interface.json) registra persistência após recarregar a página, downloads JSON iguais aos registros e abertura do calendário. O log de código contém 103 testes aprovados. O ZIP atual passou na execução nativa em Windows; os resultados anteriores continuam identificados como históricos.

## Verificação nativa Windows

O arquivo atual [`validacao_portatil_windows.json`](validacao_portatil_windows.json) identifica o ZIP exato por SHA-256. No Windows 11 Enterprise LTSC, passaram as duas suítes de 103 testes; o portátil foi extraído em caminho com espaços e aberto pelo BAT, com o PATH da aplicação limitado a System32. Navegador, calendário, regressão de edição e resposta sem sessão foram aprovados. [`testes_windows.txt`](testes_windows.txt) e `interface_portatil_windows.png` contêm os registros nativos. O Windows isolado não possuía sessão Google pessoal nem rede externa; as inferências reais foram verificadas separadamente nos testes de integração registrados.

## Outros arquivos

- [atendimento_secao.png](atendimento_secao.png)
- [execucao_portatil_windows.txt](execucao_portatil_windows.txt)
- [inicio_escuro.png](inicio_escuro.png)
- [interface_portatil_windows_anterior.png](interface_portatil_windows_anterior.png)
- [relatorio_secao.png](relatorio_secao.png)
- [resumo_revisao_antes_P02.json](resumo_revisao_antes_P02.json)
- [validacao_portatil_windows_anterior.json](validacao_portatil_windows_anterior.json)
