<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../">Index</a> | <a href="../">Parent folder</a></td>
</tr>
</table>

# Execution records

Original JSON logs and screenshots document previous integration and browser tests. T09_inicial records the initial extraction failure; T09 records its corrected repetition. Recorded outputs are historical evidence, not application responses generated from local files.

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

Source file: [testes_deterministicos.txt](testes_deterministicos.txt)

Previous Windows package validation is preserved as historical evidence; it does not validate the current local revision.

[`gestao_real.json`](gestao_real.json) records real P05/P06 responses and the P04 shelf-verification alert, using synthetic test entries and a synthetic writeoff. [`relatorio_semanal_real.png`](relatorio_semanal_real.png) and [`atendimento_real.png`](atendimento_real.png) show the corresponding interface. Earlier Windows package results describe the previous baseline; the current revision also passed its native Windows check.

## Final review records

[`limites_p02_sem_calculo.json`](limites_p02_sem_calculo.json) preserves classifications that disagreed with the deterministic policy; the application blocked those results. [`T08_limite_inicial.json`](T08_limite_inicial.json) and [`T08_limite_com_exemplos.json`](T08_limite_com_exemplos.json) preserve the failed full-flow repetitions. [`limites_p02_reais.json`](limites_p02_reais.json) records the ten passing P02 cases after the prompt received the Python-checked calculation. Repetitions do not constitute independent samples.

[`gestao_cenarios_reais.json`](gestao_cenarios_reais.json) records six additional real-model report/customer-service cases. The `passou` field checks the specified route and data contracts; it does not certify legal or food-safety quality. [`gestao_cenarios_antes_guardrail.json`](gestao_cenarios_antes_guardrail.json) preserves the earlier responses; qualitative review strengthened P06 against broad claims about unexpired products.

[`exportacao_interface.json`](exportacao_interface.json) records persistence after page reload, JSON downloads equal to the stored records and calendar opening. The automated code log contains 103 passing tests. The current ZIP passed native Windows execution; earlier Windows results remain historical.

## Native Windows verification

The current [`validacao_portatil_windows.json`](validacao_portatil_windows.json) identifies the exact ZIP by SHA-256. Windows 11 Enterprise LTSC ran both 103-test suites, extracted the portable into a path with spaces and opened it through the BAT with the application PATH restricted to System32. The browser, calendar, edit regression and missing-session response passed. [`testes_windows.txt`](testes_windows.txt) and `interface_portatil_windows.png` contain the native records. The isolated Windows test had no personal Google session or external network; real Google inference was verified separately in the recorded integration tests.

## Additional files

- [atendimento_secao.png](atendimento_secao.png)
- [execucao_portatil_windows.txt](execucao_portatil_windows.txt)
- [inicio_escuro.png](inicio_escuro.png)
- [interface_portatil_windows_anterior.png](interface_portatil_windows_anterior.png)
- [relatorio_secao.png](relatorio_secao.png)
- [resumo_revisao_antes_P02.json](resumo_revisao_antes_P02.json)
- [validacao_portatil_windows_anterior.json](validacao_portatil_windows_anterior.json)
