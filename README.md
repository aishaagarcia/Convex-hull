# Visualizador de Envolvente Convexa (Convex Hull)

Este proyecto es una aplicación de escritorio desarrollada en Python que calcula y visualiza la **envolvente convexa** (Convex Hull) de un conjunto de puntos bidimensionales. Utiliza el algoritmo clásico de **Marcha de Jarvis** (también conocido como *Gift Wrapping*).

##  Características

* **Interfaz Gráfica (GUI):** Construida con `tkinter` para facilitar la interacción del usuario.
* **Lectura de Datos:** Permite cargar dinámicamente archivos `.csv` con las coordenadas de los puntos.
* **Cálculo Robusto:** Implementa la Marcha de Jarvis manejando casos extremos matemáticos, como puntos colineales (eligiendo siempre el más lejano mediante la distancia al cuadrado).
* **Visualización:** Genera un gráfico claro de los puntos dispersos y el polígono resultante utilizando `matplotlib`.

##  Requisitos previos

El código utiliza en su mayoría bibliotecas estándar de Python (`csv`, `tkinter`, `typing`), pero requiere la instalación de un paquete externo para la graficación. 

Asegúrate de tener Python 3.x instalado y ejecuta el siguiente comando para instalar las dependencias necesarias:

```bash
pip install matplotlib pandas
