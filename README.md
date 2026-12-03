# Craft Precise Prompts for AI Models

¡Hola! Soy Oscar. En este repositorio recojo los ejercicios prácticos que desarrollé durante el curso **Craft Precise Prompts for AI Models** de **IBM SkillsBuild**, con el que obtuve la credencial digital de IBM del mismo nombre.

El curso enseña a escribir prompts que consigan exactamente la salida que necesitas de un modelo de lenguaje (LLM) y a convertirlos en plantillas reutilizables. Aquí pongo en práctica esas dos ideas con el modelo **IBM Granite 3.3 8B Instruct**, al que accedo desde Python mediante la API de Replicate.

## 🎯 Objetivos del curso y ejercicios

Cada archivo corresponde a uno de los dos objetivos de aprendizaje del curso.

### 1. Escribir instrucciones para generar resultados específicos a partir de los LLM
*(Write prompts to generate specific output from LLMs)*

Parto de unas notas desordenadas de una reunión de proyecto y pido al modelo un informe semanal de 120 palabras con tres prompts cada vez más precisos:
- **Prompt básico (zero-shot):** solo la tarea. El resultado es un párrafo plano y sin estructura.
- **Prompt estructurado:** añade la audiencia y las secciones (estado actual, tareas completadas, riesgos y próximos pasos).
- **Prompt avanzado:** define rol, tarea, tono y formato. El resultado es un informe profesional listo para compartir.

### 2. Desarrollar plantillas de instrucciones con variables para generar resultados a partir de los LLM
*(Develop prompt templates with variables to generate output from LLMs)*

Parto de un prompt fijo que solo sirve para un proyecto y lo convierto en una plantilla con marcadores (`{client_name}`, `{time_period}`, `{tone}`, `{audience}`, `{output_format}`…). Los valores se guardan en un diccionario y se insertan con `.format()`, de modo que la misma plantilla genera el informe de cualquier proyecto cambiando solo los datos.

## 🧠 Conclusiones
- Una instrucción vaga da una respuesta genérica. Cuanto más contexto, estructura y restricciones tiene el prompt, mejor es la salida.
- Asignar un **rol**, fijar el **tono** y definir el **formato** es lo que más mejora la calidad del texto.
- Las **plantillas con variables** separan la estructura del prompt de los datos, así que el mismo prompt se puede reutilizar y escalar.

## ▶️ Cómo ejecutarlo
Los scripts están pensados para Google Colab:
1. Guarda tu token de Replicate en los *Secrets* de Colab con el nombre `REPLICATE_API_TOKEN`.
2. Ejecuta las celdas en orden.

## 🛠️ Tecnologías
Python · IBM Granite 3.3 8B Instruct · Replicate · Google Colab

## 🏅 Certificación
Credencial digital **Craft Precise Prompts for AI Models**, emitida por IBM SkillsBuild tras superar las evaluaciones del curso con una nota mínima del 80 %.
[Ver credencial en Credly](PEGA_AQUÍ_TU_ENLACE)

---
*Repositorio creado y mantenido por Oscar para documentar mi aprendizaje en IA generativa y prompt engineering.*
