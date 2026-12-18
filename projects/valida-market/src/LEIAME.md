<table width="100%">
<tr>
<td align="left" width="5000"><strong>Português</strong> | <a href="./">English</a></td>
<td align="right" width="5000"><a href="../../../LEIAME.md">Índice</a> | <a href="../LEIAME.md">Pasta anterior</a></td>
</tr>
</table>

# Arquivos fonte da aplicação

Os quatro módulos Python iniciam o servidor local, coordenam a análise dos lotes e conectam o cliente oficial Google. Interface, prompts e verificações estão organizados nas pastas abaixo.

[`iniciar.py`](iniciar.py) controla a inicialização, [`app.py`](app.py) coordena o fluxo e [`google_login.py`](google_login.py) conecta o Gemini. A página do projeto explica os módulos e seus contratos. [`gestao.py`](gestao.py) valida as baixas e calcula os totais semanais.

| Pasta | Conteúdo |
| --- | --- |
| [static](static/LEIAME.md) | Comportamento e estilo da página |
| [templates](templates/LEIAME.md) | Página da aplicação |
| [prompts](prompts/LEIAME.md) | Prompts implementados |
| [tests](tests/LEIAME.md) | Testes determinísticos |
| [scripts](scripts/LEIAME.md) | Ferramentas de integração e distribuição |
| [ci](ci/LEIAME.md) | Verificação automatizada |
| [evidencias](evidencias/LEIAME.md) | Registros de execução |

Detalhes da execução: [Execução](../LEIAME.md#execu%C3%A7%C3%A3o).

Dependências do Flask: [requirements.txt](requirements.txt).

Componentes oficiais fixados: [COMPONENTES_FIXADOS.json](COMPONENTES_FIXADOS.json).

Configuração local opcional: [.env.example](.env.example).

Arquivo fonte: [Iniciar.bat](Iniciar.bat)

Arquivo fonte: [iniciar.sh](iniciar.sh)
