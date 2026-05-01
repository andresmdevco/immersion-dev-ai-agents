# 🤖 Inmersión DEV AGENTES DE AI — Alura Latam

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Y8c3dsvkoM9OOFWAm8wMUdlH_s0ZSJOp)

Notebooks desarrollados durante la **Inmersión en Agentes de IA** de [Alura Latam](https://www.aluracursos.com/), donde se construye paso a paso un agente inteligente capaz de responder preguntas usando documentos propios y búsqueda en internet.

---

## 🧠 ¿Qué se construye aquí?

El proyecto evoluciona a lo largo de las clases en tres etapas:

1. **LLM directo** — Conexión inicial con Gemini 2.5 Flash para generar respuestas.
2. **Sistema RAG** *(Retrieval-Augmented Generation)* — El modelo deja de "inventar" y responde basándose únicamente en documentos PDF propios.
3. **Agente con LangGraph** — Un agente que razona, decide si la pregunta se responde con los documentos locales o con búsqueda web en tiempo real, y entrega la respuesta formateada en Markdown.

---

## 🔄 Pipeline por clase

### Clase 2 — Sistema RAG

```
📄 PDFs → ✂️ Chunking → 🔍 Embeddings → ⚡ FAISS → 📚 Retrieval → 🤖 LLM → 💬 Respuesta
```

El flujo completo paso a paso:

1. 📄 **Carga de PDFs** — lectura de documentos con `PyPDFLoader`
2. ✂️ **Chunking** — división en fragmentos de 400 caracteres con overlap de 40
3. 🔍 **Generación de embeddings** — cada fragmento se convierte en un vector con `gemini-embedding-001`
4. ⚡ **Almacenamiento en FAISS** — los vectores se indexan en el vector store local
5. 📚 **Retrieval** — ante una pregunta, se recuperan los fragmentos más similares semánticamente
6. 🤖 **Generación de respuesta** — Gemini 2.5 Flash responde usando solo el contexto recuperado

### Clase 3 — Agente con LangGraph

```
❓ Pregunta → 🤖 Clasificación → (📄 RAG 🧠 | 🌐 Web) → 📎 Contexto → ✨ LLM → 💬 Respuesta
```

Se extiende el pipeline con dos pasos adicionales:

7. 🌐 **Integración con búsqueda web** — SerpAPI consulta internet en tiempo real
8. 🧭 **Selección automática de fuente** — el agente decide qué ruta tomar:
   - 📄 **RAG** → si la pregunta está relacionada con los documentos cargados
   - 🌐 **Web** → si requiere información externa o de conocimiento general

Esto permite combinar **precisión en datos internos** con **cobertura amplia** en preguntas abiertas.

---

## 📂 Estructura del repositorio

```
📁 raíz del repo
├── 📓 Inmersión_Agentes_de_IA_Alura_Clase_2.ipynb         # RAG con FAISS y Gemini
└── 📓 Inmersión_Agentes_de_IA_Alura_Clase_2_y_3.ipynb    # Agente con LangGraph + búsqueda web
```

---

## 🔧 Stack tecnológico

| Herramienta | Rol |
|---|---|
| `google-genai` / `langchain-google-genai` | LLM y embeddings (Gemini 2.5 Flash + gemini-embedding-001) |
| `LangChain` | Carga de PDFs, chunking y cadena RAG |
| `FAISS` | Vector store para búsqueda semántica |
| `LangGraph` | Orquestación del agente y flujo de decisión |
| `SerpAPI` | Búsqueda en tiempo real en la web |
| `Google Colab` | Entorno de ejecución |

---

## 🗺️ Arquitectura del agente (Clase 3)

```mermaid
flowchart TD
    A([🧑 Usuario]) --> B[🤖 Agente clasificador]
    B --> C{¿De dónde respondo?}
    C -->|Pregunta interna| D[📄 Nodo RAG]
    C -->|Pregunta externa| E[🌐 Nodo Web]
    D --> F[(🗄️ FAISS\nVector Store)]
    F --> G[📎 Fragmentos relevantes]
    E --> H[🔍 SerpAPI\nBúsqueda en tiempo real]
    G --> I[✨ Nodo Markdown\nGemini 2.5 Flash]
    H --> I
    I --> J([💬 Respuesta estructurada])
```

El nodo **Agente** actúa como clasificador: analiza la pregunta y decide si la fuente de verdad son los documentos locales cargados (RAG) o la web. El resultado siempre se entrega formateado con título, subtítulos y listas en Markdown.

---

## 💡 Ejemplos de uso

El agente decide automáticamente cómo responder según la naturaleza de la pregunta:

| Pregunta | Ruta | Motivo |
|---|---|---|
| *"¿Dónde se concentró el mix de productos de Carraruquía?"* | 📄 RAG | Información interna de los documentos |
| *"¿Cuáles son los paquetes de viaje disponibles?"* | 📄 RAG | Datos corporativos en los PDFs |
| *"¿Cuántos mundiales de fútbol tiene Brasil?"* | 🌐 Web | Conocimiento general / tiempo real |
| *"¿Cuál es el tipo de cambio actual del dólar?"* | 🌐 Web | Dato dinámico que requiere internet |

---

## ⚙️ Requisitos y configuración

Los notebooks están diseñados para ejecutarse en **Google Colab**. Antes de correrlos se necesita:

### 1. Claves de API
Configurar los siguientes secrets en Colab (`🔑 Secrets`):

| Secret | Descripción |
|---|---|
| `GEMINI_API_KEY` | API Key de [Google AI Studio](https://aistudio.google.com/) |
| `SERPAPI_API_KEY` | API Key de [SerpAPI](https://serpapi.com/) *(solo Clase 3)* |

### 2. Dependencias
Las dependencias se instalan automáticamente en las primeras celdas de cada notebook:

```bash
pip install google-genai langchain-community pypdf langchain-text-splitters \
            langchain-google-genai faiss-cpu langgraph google-search-results \
            markdown fpdf2
```

### 3. PDFs propios
En la Clase 2 se suben documentos PDF que servirán como base de conocimiento del agente RAG. Los documentos usados originalmente durante el curso fueron proporcionados por Alura Latam como material didáctico (información ficticia generada por IA sobre una empresa llamada *Carraruquía*). Para reproducir el proyecto se puede usar cualquier PDF de su elección.

---

## 🚀 ¿Cómo usar los notebooks?

1. Hacer clic en el badge **Open in Colab** al inicio de este README.
2. Configurar las API Keys en la sección de Secrets de Colab.
3. Ejecutar las celdas en orden.
4. En el punto de carga de PDFs, pueden subir sus propios documentos.
5. En la Clase 3, se puede probar el agente con `ejecutar_agente("tu pregunta aquí")`.

---

## 📚 Conceptos clave aprendidos

- **RAG (Retrieval-Augmented Generation):** técnica que combina búsqueda semántica con generación de texto para que el LLM responda solo con información verificada.
- **Embeddings:** representaciones vectoriales del texto que permiten comparar semánticamente fragmentos de documentos con una pregunta.
- **Vector Store (FAISS):** base de datos optimizada para búsqueda por similitud sobre vectores.
- **LangGraph:** framework para construir agentes como grafos de nodos con estado, donde cada nodo realiza una acción y puede condicionar el flujo.
- **Agente clasificador:** nodo que actúa como router, decidiendo qué herramienta usar según la naturaleza de la pregunta.

---

## 🎓 Créditos

Proyecto desarrollado por **Andrés Muñoz** como parte de la **Inmersión DEV AGENTES DE AI** organizada por [Alura Latam](https://www.aluracursos.com/).
