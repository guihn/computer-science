<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../">Index</a> | <a href="../">Parent folder</a></td>
</tr>
</table>

# Integration and distribution tools

These scripts record model integration tests, verify the browser workflow, select application files and construct the Windows portable ZIP with pinned official components.

Source file: [construir_windows.py](construir_windows.py)

Source file: [empacotar.py](empacotar.py)

Source file: [testar_llm_real.py](testar_llm_real.py)

Source file: [verificar_interface.py](verificar_interface.py)

Source file: [testar_gestao_real.py](testar_gestao_real.py)

Additional real-model cases cover reports without writeoffs, partially reported amounts, an expired product at home, a product near expiration, a shelf report with missing details and an attempted prompt override. Each execution uses an isolated database and preserves original responses.

## Browser checks

Browser verification additionally requires Playwright 1.65.2 and its Chromium build. The same virtual-environment interpreter runs `-m pip install playwright==1.65.2` and `-m playwright install chromium`. The real-model scripts require an authorized Google account with access/quota. The code tests use isolated replacements; their outputs are not recorded as real inference.
