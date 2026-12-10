
# Clonación de voz mediante Inteligencia Artificial

## 1. Descripción del proyecto

Este proyecto tiene como objetivo desarrollar un sistema capaz de grabar, transcribir, comparar y clonar voces mediante modelos de inteligencia artificial.

Hemos utilizado modelos preentrenados que se ejecutan localmente, sin necesidad de utilizar APIs de pago.

## 2. Objetivos

- Grabar y almacenar muestras de voz.
- Analizar las características de las grabaciones.
- Transcribir automáticamente el audio.
- Comparar voces mediante embeddings.
- Generar una voz clonada a partir de un texto.
- Evaluar la similitud entre la voz original y la generada.

## 3. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Python 3.12 | Lenguaje de programación |
| Jupyter Notebook | Desarrollo y experimentación |
| Visual Studio Code | Entorno de desarrollo |
| SoundDevice | Grabación de audio |
| SoundFile | Almacenamiento de audio |
| Faster Whisper | Transcripción automática |
| ECAPA-TDNN | Extracción de características de voz |
| Qwen3-TTS 0.6B | Clonación de voz |
| PyTorch | Ejecución de modelos |
| CUDA | Aceleración mediante GPU |
| Librosa | Carga y análisis de audio |
| Matplotlib | Representación gráfica |

## 4. Entorno de ejecución

- Sistema operativo: Windows 11.
- Python: 3.12.
- GPU: NVIDIA GeForce RTX 4050 Laptop.
- Memoria gráfica: 6 GB.
- PyTorch: 2.8.0.
- CUDA de PyTorch: 12.8.
- Entorno Conda: clonacion_voz.

## 5. Estructura del proyecto

- 01_Grabacion.ipynb
- 02_Transcripcion.ipynb
- 03_Comparacion_Voces.ipynb
- 04_Clonacion_Voz.ipynb
- data/
- modelos/
- requirements.txt
- environment.yml
- README.md

## 6. Metodología

### Fase 1. Grabación

Grabamos muestras de voz de 15 segundos con una
frecuencia de muestreo de 24.000 Hz y un canal mono.

Analizamos la forma de onda, la amplitud y el espectrograma.

### Fase 2. Transcripción

Utilizamos Faster Whisper para convertir el audio en texto
y detectar automáticamente el idioma.

### Fase 3. Comparación de voces

Utilizamos ECAPA-TDNN para obtener embeddings de
192 dimensiones y calcular la similitud del coseno.

### Fase 4. Clonación

Utilizamos Qwen3-TTS-12Hz-0.6B-Base para generar
una nueva grabación a partir de una voz de referencia
y un texto diferente.

### Fase 5. Evaluación

Comparamos la voz original con la voz clonada mediante
ECAPA-TDNN y representamos gráficamente los resultados.

## 7. Resultados obtenidos

| Prueba | Resultado |
|---|---|
| Idioma detectado | Español |
| Confianza en el idioma | 97,04 % |
| Dimensiones del embedding | 192 |
| Similitud voz A y voz B | 0,8301 |
| Similitud original y clonada | 0,7509 |
| Clonación de voz | Realizada correctamente |
| Ejecución mediante GPU | Correcta |

## 8. Tratamiento del audio

No hemos aplicado mejoras, filtros, reducción de ruido
ni normalización a las grabaciones originales.

Para la entrada de determinados modelos utilizamos
una frecuencia de 16.000 Hz, sin modificar los archivos
originales.

## 9. Limitaciones

- La transcripción automática puede contener errores.
- La similitud del coseno no representa una probabilidad
  de identidad ni un porcentaje de precisión.
- Los resultados corresponden a un conjunto reducido
  de grabaciones.
- La reproducción exacta del entorno requiere verificar
  las dependencias y la compatibilidad del hardware.

## 10. Consideraciones éticas

La clonación de voz debe realizarse únicamente con
grabaciones propias o con el consentimiento de las
personas participantes.

Las grabaciones y los embeddings no deben utilizarse
para suplantar identidades ni difundirse sin autorización.

## 11. Conclusión

Con este proyecto hemos conseguido desarrollar un sistema
funcional de grabación, transcripción, comparación y
clonación de voz mediante inteligencia artificial.

La voz generada presenta características similares a la
voz original, obteniendo una similitud del coseno de 0,7509.

La evaluación auditiva también ha mostrado un parecido
apreciable con la voz original. Sin embargo, sería necesario
realizar más pruebas para evaluar la calidad y fiabilidad
del sistema de forma general.
