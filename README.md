# 🎓 UPV Get Ready (`upv-scraper-project`)

Aplicación web desarrollada con **Streamlit** para ayudar al estudiantado de la **Universitat Politècnica de València (UPV)** a explorar las asignaturas de su titulación, extraer automáticamente sus guías docentes y generar una planificación de estudio personalizada mediante Inteligencia Artificial.

---

## ✨ Funcionalidades principales

- **Exploración guiada de la oferta académica (Web Scraping con Playwright):**
  - Selección entre los **15 centros** de la UPV (`ETSINF`, `ETSII`, `ETSIT`, `EPSA`, `EPSG`, `FADE`, etc.).
  - Obtención en tiempo real de las **titulaciones** disponibles en cada centro.
  - Listado de los **cursos / años** de la titulación seleccionada.
  - Extracción de las **asignaturas** del curso con su código, nombre, carácter, cuatrimestre, créditos y enlace.
- **Extracción de guías docentes y exportación a JSON:**
  - Descarga el contenido completo de la guía docente (*"Resumen completo guía docente"*) de cada asignatura.
  - Permite descargar toda la información estructurada junto con sus metadatos en un archivo `upv_data_study.json`.
- **Planificador de estudio con IA (Google Gemini):**
  - Analiza el JSON extraído mediante `google-genai` (modelo `gemini-3.5-flash-lite`) para generar un resumen y plan de estudio en **Markdown** (`upv_study_plan.md`) listo para usar en **Obsidian** (u otras plataformas), incluyendo carga de créditos por cuatrimestre, evaluación de carga cognitiva, checklists y consejos previos al inicio del curso.

---

## 🛠️ Tecnologías utilizadas

- **Python** (`>= 3.14`)
- **[Streamlit](https://streamlit.io/)** — Interfaz web interactiva
- **[Playwright](https://playwright.dev/python/)** — Automatización de navegador (Chromium) para scraping de la web de la UPV
- **[Google GenAI SDK](https://pypi.org/project/google-genai/)** — Generación del plan de estudio con Gemini
- **[uv](https://docs.astral.sh/uv/)** — Gestión de dependencias y empaquetado (`uv_build`)

---

## 📁 Estructura del proyecto

```text
upv-scraper-project/
├── app.py                              # Aplicación principal de Streamlit (vistas Initial y Table)
├── setup.py                            # Instalación automatizada de Chromium para Playwright
├── packages.txt                        # Dependencias del sistema para Chromium (útil en Streamlit Cloud)
├── pyproject.toml                      # Metadatos y dependencias del proyecto
├── uv.lock                             # Lockfile de dependencias
├── .streamlit/
│   ├── config.toml                     # Configuración de Streamlit
│   └── secrets.toml                    # Claves secretas locales (no subir al repositorio)
├── src/
│   └── upv_scraper_project/
│       ├── __init__.py
│       ├── constants.py                # Listado de centros de la UPV y sus abreviaturas
│       ├── scraper.py                  # Clase UPVScraper con la lógica de scraping
│       └── ia_planner.py               # Generación del plan de estudio en Markdown con Gemini
└── tests/
    └── main.py
```

---

## 🚀 Instalación y uso

### 1. Requisitos previos

- **Python 3.14** o superior.
- **[uv](https://docs.astral.sh/uv/)** instalado (recomendado) o `pip`.
- Una clave de API de **Google Gemini** para utilizar el planificador con IA.

### 2. Clonar e instalar dependencias

```bash
git clone <url-del-repositorio>
cd upv-scraper-project
uv sync
```

*(Opcional)* Si deseas instalar los navegadores de Playwright manualmente:

```bash
uv run playwright install chromium
```

> **Nota:** La propia aplicación ejecuta `setup_playwright()` al iniciarse para asegurar que Chromium esté instalado. En entornos Linux (como Streamlit Community Cloud), el archivo `packages.txt` incluye las librerías del sistema necesarias para Chromium.

### 3. Configurar la API Key de Gemini

Crea o edita el archivo `.streamlit/secrets.toml` y añade tu clave de API:

```toml
GEMINI_API_KEY = "tu_clave_de_api_de_gemini"
```

### 4. Ejecutar la aplicación

```bash
uv run streamlit run app.py
```

---

## 📖 Flujo de uso en la aplicación

1. **Pestaña `Initial`:**
   - Selecciona tu **centro** de la UPV y pulsa **Search all titulations**.
   - Elige tu **titulación** y pulsa **Search all courses (years)**.
   - Selecciona el **curso/año** (se recomienda elegir un curso específico en lugar de *"Asignaturas Alfabéticamente"*) y pulsa **Search all subjects**.
2. **Pestaña `Table`:**
   - Revisa la tabla con las asignaturas extraídas.
   - Pulsa **Extract Teaching Guides** para recopilar las guías docentes completas.
   - Descarga los datos en formato JSON (**Download JSON**) o pulsa **Scheduler by LLM** para generar y descargar tu plan de estudio en Markdown (**Download AI Summary (.md)**).

---

## 👤 Autor

- **Lucas** — [GitHub](https://github.com/lucasdt456) · `virgillitolucas430@gmail.com`
