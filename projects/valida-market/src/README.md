<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../">Index</a> | <a href="../">Parent folder</a></td>
</tr>
</table>

# Application source files

The four Python modules start the local server, coordinate lot analysis and connect the official Google client. Static assets, prompts and verification tools are grouped below.

[`iniciar.py`](iniciar.py) handles startup, [`app.py`](app.py) coordinates the workflow and [`google_login.py`](google_login.py) connects Gemini. The project page explains the modules and their contracts. [`gestao.py`](gestao.py) validates writeoffs and calculates weekly totals.

| Folder | Content |
| --- | --- |
| [static](static/) | Page behavior and styling |
| [templates](templates/) | Application page |
| [prompts](prompts/) | Implemented prompts |
| [tests](tests/) | Deterministic tests |
| [scripts](scripts/) | Integration and distribution tools |
| [ci](ci/) | Automated verification |
| [evidencias](evidencias/) | Execution records |

Execution details: [Execution](../#execution).

Flask dependencies: [requirements.txt](requirements.txt).

Pinned official components: [COMPONENTES_FIXADOS.json](COMPONENTES_FIXADOS.json).

Optional local configuration: [.env.example](.env.example).

Source file: [Iniciar.bat](Iniciar.bat)

Source file: [iniciar.sh](iniciar.sh)
