# Proyectos Finales: Arquitecturas de Modelos de Lenguaje (LLMs)

Este repositorio contiene los enunciados oficiales para el Proyecto Final del curso. Los alumnos deben elegir **una (1) de las siguientes dos opciones** para desarrollar en equipos. Ambas opciones están optimizadas para ser ejecutadas en la versión gratuita de **Google Colab (GPU Tesla T4)**.

---

## 🧠 OPCIÓN 1: Sistema de Razonamiento Profundo mediante Destilación Cognitiva (Proyecto Deep-Reasoning)

### 1. Descripción General
El objetivo de este proyecto es diseñar, entrenar y optimizar un Modelo de Lenguaje de tamaño contenido (3B parámetros) para que desarrolle capacidades de pensamiento abstracto, planificación y autocrítica paso a paso (*Chain of Thought*). Los equipos emularán el comportamiento de arquitecturas de frontera (como OpenAI o1 o DeepSeek-R1), forzando al modelo a justificar su lógica interna mediante etiquetas semánticas antes de emitir una respuesta final, optimizando además el tiempo de cómputo en inferencia (*Test-Time Compute*).

### 2. Arquitectura del Sistema Obligatoria
El proyecto debe implementarse de forma estricta en un cuaderno de Google Colab estructurado en tres fases:
1. **Pipeline de Ingeniería de Datos (Destilación):** Generación de un dataset sintético estructurado a partir de un modelo de frontera (vía API de libre acceso como Gemini Flash) utilizando técnicas de inyección de prompts para estructurar el pensamiento en etiquetas explícitas: `<thinking>`, `<reflection>`, y `<answer>`.
2. **Alineación por Ajuste Fino (SFT + QLoRA):** Carga de un modelo base eficiente (ej. `Qwen/Qwen2.5-3B-Instruct` o `meta-llama/Llama-3.2-3B-Instruct`) y entrenamiento exclusivo de adaptadores de bajo rango utilizando **Unsloth** o **TRL** para que el modelo aprenda a imitar la estructura de pensamiento profundo. Por restricciones de disco de Colab, es obligatorio guardar/exportar únicamente los pesos del adaptador.
3. **Mecanismo de Escalado en Inferencia (Test-Time Compute):** Implementación de un algoritmo de muestreo paralelo (*Self-Consistency / Majority Voting*) que genere $N$ rutas de pensamiento para un mismo problema y seleccione la respuesta final por consenso semántico.

### 3. Base de Datos y Fuentes Obligatorias
Los alumnos deberán entrenar el modelo utilizando un dominio de razonamiento lógico o matemático estandarizado. Deberán descargar y procesar una de las siguientes fuentes oficiales:
* **Razonamiento Matemático:** **`GSM8K` (Grade School Math Dataset)**. 
  * *Referencia:* Cobbe, K., et al. (2021). *Training Verifiers to Solve Math Word Problems*. arXiv:2110.14168. Disponible directamente en Hugging Face Datasets como `'openai/gsm8k'`.
* **Razonamiento en Código:** **`MBPP` (Mostly Basic Python Problems)**.
  * *Referencia:* Austin, J., et al. (2021). *Program Synthesis with Large Language Models*. arXiv:2108.07732. Disponible en Hugging Face Datasets como `'google-research-datasets/mbpp'`.

### 4. Entregables y Evaluación
* **Código:** Cuaderno `.ipynb` reproducible con las curvas de pérdida del entrenamiento.
* **Métricas de Reporte (LLM-as-a-Judge):** Evaluación ciega automatizada utilizando un LLM externo como juez que califique 50 casos de prueba basándose en: Rigor Lógico del CoT (0-100%), Capacidad de Autocorrección detectada, y Tasa de Victoria (*Win Rate*) del modelo ajustado vs. el modelo base de fábrica.

---

## 🤖 OPCIÓN 2: Sistema Operativo de Agentes Cognitivos para Inteligencia Competitiva (Proyecto Multi-Agent ReAct)

### 1. Descripción General
El objetivo de este proyecto es diseñar e implementar un sistema multi-agente autónomo basado en el paradigma de razonamiento y acción **ReAct (Reasoning and Acting)**. El sistema deberá resolver auditorías complejas o análisis de información técnica interactuando con herramientas del mundo real y bases de datos vectoriales. Los equipos se enfrentarán al reto de coordinar grafos cíclicos de control, mitigar la propagación de alucinaciones y evaluar cuantitativamente la fidelidad de la recuperación de información.

### 2. Arquitectura del Sistema Obligatoria
Dado que este proyecto no actualiza los pesos de la red, la VRAM de la Tesla T4 se utilizará por completo para ejecutar la inferencia local de un modelo de tamaño medio (ej. `Mistral-7B-Instruct-v0.3` o `Llama-3-8B-Instruct` cuantizado en 4-bits) que actuará como el orquestador cognitivo del sistema:
1. **Grafo de Control de Estados (Framework de Agentes):** Uso de **LangGraph** o **CrewAI** para definir al menos 3 agentes con roles diferenciados e interdependientes (ej. *Agente Investigador*, *Agente Auditor de Hechos*, *Agente Redactor*).
2. **Bucle de Ejecución de Herramientas (Tools):** Integración de ejecución de herramientas mediante la sintaxis *Thought -> Action -> Observation*. Los agentes deben invocar dinámicamente una base de datos de conocimiento y herramientas de búsqueda web (ej. API de Tavily o DuckDuckGo Search).
3. **Mecanismo de Guardrails y Concurrencia:** Lógica de control para que el *Agente Auditor* pueda rechazar de forma condicional el reporte del *Agente Investigador*, devolviendo el estado del flujo de trabajo si detecta datos incompletos o alucinaciones.

### 3. Base de Datos y Fuentes Obligatorias
El sistema de agentes debe consultar documentos extensos en tiempo real. Los alumnos deben implementar un motor de almacenamiento vectorial local utilizando **ChromaDB** o **FAISS** indexando el siguiente conjunto de datos disponible públicamente en Hugging Face:
* **Repositorio de Preguntas y Contextos Técnicos:** **`WikiQA`** o el corpus **`Financial-QA`**.
  * *Referencia:* Yang, Y., et al. (2015). *WikiQA: A Challenge Dataset for Open-Domain Question Answering*. Proceedings of EMNLP 2015. Disponible en Hugging Face Datasets como `'wiki_qa'`. Permite simular una base de conocimiento corporativa para auditoría de hechos.

### 4. Entregables y Evaluación
* **Código:** Cuaderno `.ipynb` funcional que dibuje el grafo de agentes y ejecute el flujo de trabajo completo.
* **Métricas de Reporte (RAGAS / LLM-as-a-Judge):** Evaluación cuantitativa sobre un set de 50 consultas complejas midiendo matemáticamente: *Faithfulness* (Fidelidad del agente al contexto), *Answer Relevance* (Relevancia de la respuesta final) y una tabla comparativa que demuestre que el sistema multi-agente supera a un sistema *Naive RAG* tradicional de un solo paso.
