# Práctica 1: Modelos Seq2Seq con Atención

Este repositorio contiene las soluciones para la Práctica 1 de la asignatura, centrada en la implementación, evaluación y análisis de modelos `sequence-to-sequence` (seq2seq) con y sin mecanismos de atención para diversas tareas de procesamiento del lenguaje natural.

## Contenido de los Notebooks

A continuación se describe el contenido de cada uno de los notebooks de la práctica.

### `Ejercicio1.ipynb` - Explicación del Modelo de Atención de Bahdanau

En este notebook se realiza un análisis detallado del mecanismo de atención de Bahdanau, tal como se implementa en la práctica. Se explican los siguientes componentes con apoyo del código:
- **EncoderRNN**: Cómo procesa la secuencia de entrada para generar anotaciones.
- **BahdanauAttention**: El cálculo de los pesos de atención y el vector de contexto.
- **AttnDecoderRNN**: Cómo el decodificador utiliza el contexto para generar la secuencia de salida en cada paso.
- **Visualización de la Atención**: Se explica cómo interpretar los mapas de calor de atención para entender en qué partes de la entrada se "enfoca" el modelo al traducir.

### `Ejercicio2.ipynb` - Comparativa de Modelos con y sin Atención

Este ejercicio compara el rendimiento de dos modelos de traducción de francés a inglés:
1.  Un modelo **seq2seq básico sin atención**.
2.  Un modelo **seq2seq con atención de Bahdanau**.

Ambos modelos se entrenan con los mismos hiperparámetros (256 nodos ocultos, 100 épocas) para realizar una comparación justa. El análisis final demuestra la superioridad del modelo con atención para capturar dependencias a largo plazo y producir traducciones más coherentes.

### `Ejercicio3.ipynb` - Traductores para Italiano y Castellano

Ampliando el trabajo del ejercicio anterior, aquí se construyen dos nuevos traductores con atención de Bahdanau utilizando los datasets de Anki:
-   **Italiano a Inglés**.
-   **Castellano a Inglés**.

Se utiliza el mismo enfoque de preprocesamiento, entrenamiento y evaluación para ambos idiomas, demostrando la versatilidad de la arquitectura seq2seq con atención en diferentes pares de lenguajes romances.

### `Ejercicio4.ipynb` - Aplicación a la Corrección de Errores Gramaticales

En este notebook, se adapta la arquitectura encoder-decoder con atención a una tarea diferente: la **corrección de errores gramaticales**.
- **Problema**: "Traducir" una frase con errores a su versión corregida.
- **Dataset**: Se utiliza el dataset `SpellGram`.
- **Análisis**: Se justifica la elección del dataset y se analiza el rendimiento del modelo. Se destaca la necesidad de aumentar el tamaño de la capa oculta (a 512 nodos) para capturar las complejas relaciones contextuales necesarias para esta tarea, que resulta ser más desafiante que la traducción.

