<div align="center">

<img src="assets/workflow_overview.png" alt="Vista general del workflow ALUP en n8n" width="100%" />

# ALUP · Sistema multi-agente legal

**Informes de alegaciones para la inspección de sanidad pública, de horas a segundos.**

Cinco agentes de IA en n8n que leen la consulta o el expediente, eligen la normativa aplicable entre 29 documentos y redactan el informe.
Hecho para la inspección de sanidad pública del Ayuntamiento de Madrid.

[Workflow](workflow/alup_workflow.json) · [Arquitectura](docs/arquitectura.md) · [Portfolio](https://marcoscarbajoechalecu.github.io/Portfolio/)

</div>

---

## Por qué

Una inspectora de sanidad pública del Ayuntamiento de Madrid tardaba horas en cada informe de alegaciones: decidir qué legislación aplica al expediente sancionador y cruzar reglamentos europeos, leyes autonómicas, decretos y ordenanzas municipales. En derecho administrativo un error de legislación invalida el expediente, así que no vale una respuesta aproximada.

ALUP reparte el corpus legal entre agentes especializados. Cada uno trabaja con un contexto pequeño y de su materia, y el informe sale en segundos.

## Cómo funciona

```
Chat (texto o PDF) → Clasificador → 5 agentes expertos → Selección TOP 3 → Lectura de PDFs → Informe
```

1. **Entrada.** El workflow arranca con un mensaje de chat. Si trae un PDF adjunto, extrae su texto y lo une a la pregunta.
2. **Clasificación.** Un Text Classifier envía la consulta al agente de su materia.
3. **Agentes expertos.** Cada agente lee los resúmenes de sus documentos (guardados en Airtable) y puntúa su relevancia de 1 a 100. Solo pasan los que llegan a 50.
4. **Priorización.** Un modelo de OpenAI une las propuestas y se queda con los 3 documentos más relevantes.
5. **Lectura.** Descarga esos PDFs de Google Drive, extrae el texto y lo guarda en Redis como memoria temporal de la ejecución.
6. **Respuesta.** El agente final redacta el informe solo con esos documentos y borra la memoria temporal.

<details>
<summary>Las tres fases en n8n</summary>

![Fase 1: entrada y control](assets/fase1_entrada.png)
![Fase 2: clasificación y agentes expertos](assets/fase2_clasificacion.png)
![Fase 3: cerebro del sistema](assets/fase3_cerebro.png)

</details>

## Funcionalidades

- **5 agentes especializados**: delegaciones, animales, higiene y control alimentario, marco legal y consumo, y venta ambulante.
- **29 documentos normativos** repartidos por materia:

  | Área | Documentos |
  | --- | ---: |
  | Delegaciones (distritos y vicealcaldía) | 2 |
  | Animales | 8 |
  | Higiene y control (APPCC, microbiología) | 8 |
  | Marco legal y consumo (etiquetado, licencias) | 8 |
  | Venta ambulante (ley, decreto, ordenanza) | 3 |

- **Puntuación de relevancia** de 1 a 100, con corte en 50 y un máximo de 3 documentos por respuesta.
- **Expedientes en PDF**: el texto del PDF adjunto entra junto con la pregunta.
- **Memoria en Redis** por ejecución, que se borra al terminar.
- **Catálogo en Airtable**: el equipo puede cambiar los resúmenes de la normativa sin tocar el workflow.

## Stack

- **n8n**: orquesta el workflow y los agentes (nodos de LangChain).
- **OpenAI**: análisis y priorización de documentos, y síntesis de la respuesta.
- **OpenRouter**: modelos de los agentes expertos (Claude y Gemini).
- **Redis**: memoria temporal del texto de los documentos.
- **Airtable**: catálogo con el resumen de cada documento normativo.
- **Google Drive**: almacén de los PDFs de la normativa.

## Primeros pasos

Necesitas una instancia de n8n (cloud o self-hosted) y cuentas en los servicios del stack.

1. Clona el repositorio:

   ```bash
   git clone https://github.com/MarcosCarbajoEchalecu/n8n-multi-agent-legal-system.git
   ```

2. En n8n, ve a **Workflows → Import from file** y elige `workflow/alup_workflow.json`.
3. Crea estas credenciales en n8n y asígnalas a sus nodos (el JSON no las incluye):
   - OpenAI API
   - OpenRouter API
   - Redis (host y puerto)
   - Airtable (token personal)
   - Google Drive OAuth2
4. Cambia los recursos que apuntan a mi cuenta:
   - el ID de la carpeta de Drive en el nodo **Buscar Documentos en Google Drive**;
   - la base y la tabla en el nodo **Airtable1** (necesita un campo `Resumen` por documento).
5. Activa el workflow y escribe en el chat de n8n.

Las claves se guardan como credenciales de n8n. No las subas al repositorio.

## Estructura del proyecto

```
n8n-multi-agent-legal-system/
├── workflow/
│   └── alup_workflow.json     # Workflow de n8n para importar
├── docs/
│   └── arquitectura.md        # Decisiones de diseño y flujo de memoria
├── assets/                    # Capturas del workflow por fases
└── README.md
```

## Autor

**Marcos Carbajo Echalecu**

- LinkedIn: [marcos-carbajo](https://www.linkedin.com/in/marcos-carbajo)
- Portfolio: [marcoscarbajoechalecu.github.io/Portfolio](https://marcoscarbajoechalecu.github.io/Portfolio/)

## Licencia

MIT. Consulta el fichero [LICENSE](LICENSE).
