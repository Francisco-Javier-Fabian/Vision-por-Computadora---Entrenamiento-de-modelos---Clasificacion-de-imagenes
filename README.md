# 🌿 Detección y Clasificación de Enfermedades en Plantas de Caña de Azúcar

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-Image%20Processing-green.svg)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange.svg)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-TensorFlow%20%2F%20Keras-red.svg)

## 📌 Descripción del Proyecto
Este repositorio contiene el código y los resultados del **Trabajo Final Integrador** para la cátedra de *Visión por Computadora*. El objetivo principal de este proyecto es aplicar y comparar diversas técnicas de visión artificial y aprendizaje automático para la detección y clasificación automática de enfermedades fitopatológicas en imágenes de hojas de caña de azúcar.

El estudio contrasta metodologías clásicas de extracción manual de características frente a arquitecturas modernas de Aprendizaje Profundo (Deep Learning).

## 📚 Temas y Conceptos Abordados
Durante el desarrollo de este proyecto, se implementaron y evaluaron los siguientes conceptos:

* **Preprocesamiento de Imágenes:** Acondicionamiento del dataset de hojas de caña de azúcar.
* **Extracción de Características Clásicas:** Implementación de Histograma de Gradientes Orientados (HOG).
* **Machine Learning Tradicional:** * Random Forest
    * Support Vector Machine (SVM)
    * AdaBoost
* **Deep Learning (Redes Neuronales Convolucionales - CNN):**
    * Diseño y entrenamiento de CNNs desde cero.
    * Prevención del sobreajuste mediante **Data Augmentation** (aumento de datos).
    * Ajuste de arquitecturas (capas y filtros).
* **Transfer Learning:** Adaptación de modelos pre-entrenados utilizando **MobileNetV2**.
* **Evaluación de Modelos:** Análisis de rendimiento mediante métricas estándar (Accuracy, Precisión, Recall, F1-Score) y Matrices de Confusión.

## 🛠️ Metodología
El flujo de trabajo se dividió en dos grandes enfoques:

1.  **Enfoque Clásico:** Se extrajeron los descriptores HOG de las imágenes preprocesadas y se utilizaron como entrada para entrenar algoritmos de clasificación tradicionales.
2.  **Enfoque Deep Learning:** Se construyeron modelos convolucionales que aprenden las representaciones jerárquicas de las imágenes directamente de los píxeles, evaluando diferentes niveles de complejidad y el impacto del aumento de datos.

## 📊 Resultados Destacados
El análisis comparativo demostró una clara superioridad de los enfoques basados en Deep Learning sobre los métodos tradicionales con HOG:

* El mejor modelo clásico (**Random Forest + HOG**) alcanzó una exactitud del **43.61%**.
* La **CNN Básica** entrenada desde cero superó significativamente este umbral, alcanzando un **58.89%**.
* 🏆 **Mejor Rendimiento:** La implementación de **CNN con Data Augmentation** resultó ser el modelo más robusto, alcanzando una exactitud del **65.56%**, demostrando la vital importancia de estas técnicas para mejorar la generalización del modelo en problemas de este tipo.

Se concluye que los modelos tradicionales carecen de la flexibilidad necesaria para abstraer la complejidad geométrica y cromática de las lesiones foliares en entornos reales.

## 🚀 Próximos Pasos (Trabajo Futuro)
* Refinar el ajuste fino (*fine-tuning*) del modelo MobileNetV2.
* Explorar arquitecturas optimizadas y ligeras para dispositivos de borde (Edge AI).
* Viabilizar la implementación del modelo en tiempo real para aplicaciones directas en el sector agrícola.

## 🎓 Autores e Institución
* **Autores:** Fabian, Francisco Javier | Vildoza, Francisco
* **Carrera:** Licenciatura y Tecnicatura en Ciencia de Datos
* **Institución:** Facultad de Ciencias Exactas y Naturales (FACEN) - Universidad Nacional de Catamarca (UNCa)
* **Cátedra:** Visión por Computadora (Unidad 8)
