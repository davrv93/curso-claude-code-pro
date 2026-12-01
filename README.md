# Claude Code PRO

Material abierto del curso de [JMD Learning](https://jmd-learn.online): cada sesión en orden, con su grabación, sus videos y el material de la clase.

> Opus 5.5 con un plan de $20. Un solo proyecto de punta a punta, un dashboard BI con IA (DuckDB + API + frontend + chat que convierte preguntas en SQL), construido midiendo tokens en cada paso. Cuatro sesiones en vivo los domingos 15, 22 y 29 de noviembre y 6 de diciembre de 2026, de 2:00 a 3:00 p.m. (hora de Lima), por Zoom.

**4 sesiones** · 3 dictadas · 2 con grabación · 2 con video resumen

## Sesiones

| # | Grupo | Fecha (hora de Lima) | Sesión | Grabación | Videos |
|---|---|---|---|---|---|
| 1 | Grupo 2 | dom 15 nov 2026, 2:00 p. m. | [Sesión 1 · Presupuesto de tokens](#ccp2-01) | [▶ ver](https://us06web.zoom.us/rec/share/AfnD2DbZcwTqcBH9dYAlFg87i_TijIj9XY9q6UhUarwB6d_XJYUQvBYU9Hv7SD0p.0XQ_3XCTIFU6d3lm?pwd=DA9dXgrYFb45s5yjHgAAIAAAAFekUeyGgukPq968DRCSvJbaoJtbWVZ0R0K3przTk3XTgWoXeC43_GkP0DAmQaoyXjAwMDAwNA) | 1 |
| 2 | Grupo 2 | dom 22 nov 2026, 2:00 p. m. | [Sesión 2 · Conducir a Claude para hacer un tablero](#ccp2-02) | [▶ ver](https://us06web.zoom.us/rec/share/hoMOxo_SxonDGFIeppWXU89Jh1Fq_w6zcFtqkWPLivJDgQcT-R1Dd5nn7apIPCH0.RAd7AQ4nUmHzT1mA?pwd=DKEr8vqZj0-bsd_75AAAIAAAALNTK3QXY91tRGi2mUKAu7cDvZisXkyZEe9cmW2ONnId39ts-a5mdTLkAbRuGTCxADAwMDAwNA) | 2 |
| 3 | Grupo 2 | dom 29 nov 2026, 2:00 p. m. | [Sesión 3 · Tu cerebro externo: Claude con memoria, sin programar](#ccp2-03) | — | — |
| 4 | Grupo 2 | dom 6 dic 2026, 2:00 p. m. | [Sesión 4 · Pruebas medidas y despliegue](#ccp2-04) | próxima | — |

<a id="ccp2-01"></a>
### Grupo 2 · Sesión 1 · Presupuesto de tokens

**dom 15 nov 2026, 2:00 p. m.** · 60 min · guía: [claude-code-pro-2/lessons/01-sesion.md](claude-code-pro-2/lessons/01-sesion.md)

Lo que aprendes:
- Leer la ventana de contexto con /context y medir el gasto con /usage y ccusage
- Recortar entrada, salida de comandos y respuestas: CLAUDE.md mínimo, RTK, Caveman y Headroom
- Elegir modelo por tarea y decidir cuándo usar /clear, /compact o una sesión nueva

▶ **Grabación:** [ver en Zoom](https://us06web.zoom.us/rec/share/AfnD2DbZcwTqcBH9dYAlFg87i_TijIj9XY9q6UhUarwB6d_XJYUQvBYU9Hv7SD0p.0XQ_3XCTIFU6d3lm?pwd=DA9dXgrYFb45s5yjHgAAIAAAAFekUeyGgukPq968DRCSvJbaoJtbWVZ0R0K3przTk3XTgWoXeC43_GkP0DAmQaoyXjAwMDAwNA) · código `Y%N86C=8`

🎬 **Videos:**
- [Resumen de la sesión](https://github.com/davrv93/curso-claude-code-pro/releases/download/videos/ccp2-01-resumen.mp4)

🖥️ **Escenas de la clase en vivo:** [claude-code-pro-2/live/ccp2-01/](claude-code-pro-2/live/ccp2-01/)

<a id="ccp2-02"></a>
### Grupo 2 · Sesión 2 · Conducir a Claude para hacer un tablero

**dom 22 nov 2026, 2:00 p. m.** · 60 min · guía: [claude-code-pro-2/lessons/02-sesion.md](claude-code-pro-2/lessons/02-sesion.md)

Lo que aprendes:
- Conducir a Claude en claude.ai: decir la decisión, pedir un plan y cambiar una cosa a la vez
- Entender la mesa de Claude y los manuales (skills), y subir el de tableros
- Construir un tablero de ventas como artifact y comprobar sus cifras

▶ **Grabación:** [ver en Zoom](https://us06web.zoom.us/rec/share/hoMOxo_SxonDGFIeppWXU89Jh1Fq_w6zcFtqkWPLivJDgQcT-R1Dd5nn7apIPCH0.RAd7AQ4nUmHzT1mA?pwd=DKEr8vqZj0-bsd_75AAAIAAAALNTK3QXY91tRGi2mUKAu7cDvZisXkyZEe9cmW2ONnId39ts-a5mdTLkAbRuGTCxADAwMDAwNA) · código `sQXmFf+2`

🎬 **Videos:**
- [Resumen en 1 minuto](https://github.com/davrv93/curso-claude-code-pro/releases/download/videos/ccp2-02-resumen-1min.mp4)
- [Paso a paso](https://github.com/davrv93/curso-claude-code-pro/releases/download/videos/ccp2-02-paso-a-paso.mp4)
- [Video · cómo instalar el plugin Research Academy en claude.ai (1 min, trae el panel Tablero)](claude-code-pro-2/materials/web/instalar-research-academy.mp4)

📂 **Material:**
- [ventas-ejemplo.csv · ventas de 4 boticas (ene–oct 2026) para hacer el tablero en claude.ai](claude-code-pro-2/materials/web/ventas-ejemplo.csv)
- [ventas-boticas-2026.xlsx · los mismos datos en Excel, con formato de tabla](claude-code-pro-2/materials/web/ventas-boticas-2026.xlsx)
- [Research Academy · guía de instalación del plugin (marketplace davrv93/claude-research)](https://github.com/davrv93/claude-research/blob/main/plugins/research-academy/skills/research-academy/references/instalacion.md)
- [build-dashboard.zip · el manual de tableros de Anthropic, para subirlo en claude.ai (Configuración › Capacidades › Skills)](claude-code-pro-2/materials/web/build-dashboard.zip)
- [Opcional (Claude Code) · kit-multiagente.zip · 3 subagentes, la skill build-dashboard, el hook solo-lectura y tokens_a_csv.py (descomprímelo en una carpeta nueva)](claude-code-pro-2/materials/multiagente/kit-multiagente.zip)
- [Opcional (Claude Code) · PROMPTS.md · la versión de la sesión en la terminal](claude-code-pro-2/materials/multiagente/PROMPTS.md)
- [build-dashboard · la skill de dashboards de Anthropic (plugin data, Apache 2.0)](https://github.com/anthropics/knowledge-work-plugins/blob/main/data/skills/build-dashboard/SKILL.md)
- [Opcional · Claude Code · subagentes (ventana propia, herramientas, modelo)](https://code.claude.com/docs/en/sub-agents)
- [Opcional · Claude Code · skills (descripción, carga progresiva, menos de 500 líneas)](https://code.claude.com/docs/en/skills)
- [Opcional · Claude Code · hooks (PreToolUse, código de salida 2)](https://code.claude.com/docs/en/hooks)
- [Anthropic · How we built our multi-agent research system (90,2 % mejor, 15× tokens)](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Anthropic · Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Anthropic Academy · Introduction to subagents (curso gratuito)](https://anthropic.skilljar.com/introduction-to-subagents)

🖥️ **Escenas de la clase en vivo:** [claude-code-pro-2/live/ccp2-02/](claude-code-pro-2/live/ccp2-02/)

<a id="ccp2-03"></a>
### Grupo 2 · Sesión 3 · Tu cerebro externo: Claude con memoria, sin programar

**dom 29 nov 2026, 2:00 p. m.** · 60 min · guía: [claude-code-pro-2/lessons/03-sesion.md](claude-code-pro-2/lessons/03-sesion.md)

Lo que aprendes:
- Medir cuánto cuesta explicarle tu proyecto a un chat nuevo: mensajes y minutos
- Conectar Notion a Claude por MCP, gratis, y entender qué es un MCP
- Escribir con Claude una página corta de contexto (tu cerebro) y usarla para empezar y cerrar cada chat
- Conocer otros conectores gratis (Supermemory, Mem0, DeepWiki) y usarlos también en Claude Code

▶ **Grabación:** no quedó en la nube de Zoom.

📂 **Material:**
- [Notion · la dirección del conector para claude.ai: https://mcp.notion.com/mcp (Personalizar → Conectores → Agregar → Agregar conector personalizado)](https://developers.notion.com/docs/get-started-with-mcp)
- [Ayuda oficial de Claude · cómo agregar un conector personalizado (en inglés)](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- [Supermemory · memoria con grafo por MCP (https://mcp.supermemory.ai/mcp), plan gratis con crédito mensual](https://supermemory.ai/docs/supermemory-mcp/claude-desktop)
- [Mem0 · memoria por MCP en claude.ai (https://mcp.mem0.ai/mcp/), plan gratis](https://docs.mem0.ai/integrations/claude-ai)
- [DeepWiki · pregunta sobre cualquier repositorio público (https://mcp.deepwiki.com/mcp), sin cuenta](https://docs.devin.ai/work-with-devin/deepwiki-mcp)
- [Model Context Protocol · qué es MCP (documentación oficial, en inglés)](https://modelcontextprotocol.io/introduction)

🖥️ **Escenas de la clase en vivo:** [claude-code-pro-2/live/ccp2-03/](claude-code-pro-2/live/ccp2-03/)

<a id="ccp2-04"></a>
### Grupo 2 · Sesión 4 · Pruebas medidas y despliegue

**dom 6 dic 2026, 2:00 p. m.** · 60 min · guía: [claude-code-pro-2/lessons/04-sesion.md](claude-code-pro-2/lessons/04-sesion.md)

Lo que aprendes:
- Escribir pruebas E2E con Playwright y correrlas con Lightpanda en poca RAM
- Detectar «un 200 que miente» y usar evals del chat como prueba de regresión
- Empaquetar con Docker o Podman con tope de memoria y desplegar en un VPS con verificación

## Repositorios que usa el curso

- [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)
- [davrv93/claude-research](https://github.com/davrv93/claude-research)

## Bajar todos los videos

```bash
gh release download videos -R davrv93/curso-claude-code-pro
```

O desde la pestaña **Releases** de este repositorio.

## De dónde sale

El material de cada grupo está en su carpeta (`claude-code-pro-2/`), copiado del LMS de JMD Learning ([davrv93/jmd](https://github.com/davrv93/jmd), commit `c0f75fd4`).
