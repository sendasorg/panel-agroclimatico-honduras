# AGENTS.md

Guía para agentes (y personas) que trabajan en este repositorio. Qué es el
panel y cómo correrlo está en [README.md](README.md).

## Dónde vive el trabajo

Sendas reparte el trabajo en cuatro lugares. Pon cada cosa en su lugar y
enlaza en vez de copiar. Las reglas canónicas están en
[Product development process](https://app.notion.com/p/36178a9eb78680acba18d98209f7219c) en Notion; esta sección es la copia para
agentes, y esa página manda si no coinciden.

- **Issues de producto** (lo que la gente va a notar): Linear, equipo
  Technology, proyecto [Panel agroclimático de Honduras](https://linear.app/sendasorg/project/panel-agroclimatico-de-honduras-39dd1bc11ee9).
- **Desgloses técnicos, bugs que solo afectan a ingeniería y seguimientos:**
  GitHub issues de este repositorio. Un bug que un usuario notaría va en
  Linear, sin importar cómo se encontró. Si un issue de GitHub corresponde a
  uno de Linear, enlázalos en ambos sentidos. Los agentes abren issues de
  GitHub libremente; en Linear los dejan en Triage y una persona los acepta.
- **Diseño, de producto y técnico** (RFCs, especificaciones): Notion. Enlaza el
  documento desde aquí; no lo copies.
- **Documentación para agentes** (instalación, pruebas, despliegue, reglas que
  importan): este repositorio, en `AGENTS.md` y el README.

Mantenlos sincronizados:

- Un PR que cambia el comportamiento actualiza en el mismo PR lo que afecte del
  README, `AGENTS.md` y la configuración del proyecto (dependencias, scripts,
  CI).
- Los seguimientos técnicos van como GitHub issues, no como TODOs en el código.
- Si el trabajo cambia una decisión de producto, anótalo en el issue de Linear.
  Si contradice el documento de diseño, actualízalo o pregunta.
