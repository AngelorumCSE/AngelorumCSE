<p>
<picture>
  <source media="(max-width: 600px)" srcset="img/cabecera-movil.png">
  <img src="img/cabecera.png" alt="Ángel Soler, ingeniero de IA. Mis proyectos se prueban en el navegador, sin instalar nada. Al lado, un chat que contesta cuánto cuesta la fibra, una pieza con defectos, el precio de una gasolinera, un 4 escrito a mano y una grabación manipulada">
</picture>
</p>

Soy ingeniero informático y curso el Máster en Inteligencia Artificial de la UNIR. Programo sobre todo en Python. Estoy en Málaga y me puedes escribir a [angel.soler.encinas@gmail.com](mailto:angel.soler.encinas@gmail.com).

*[Read this in English](#in-english)*

## Proyectos

<a href="https://asistente-tervalia.vercel.app"><img align="right" width="390" src="img/chat.gif" alt="Grabación del chat: contesta cuánto cuesta la fibra de 600 megas, enseña qué ha leído y, cuando le preguntan por algo que no está en la documentación, abre una incidencia"></a>

### [Asistente de soporte por voz y por chat](https://github.com/AngelorumCSE/agente-voz-soporte)

Atiende a los clientes de una operadora de fibra inventada. Contesta con la documentación de la empresa y, si ahí no está la respuesta, abre una incidencia para que la mire una persona.

**En 52 de 60 preguntas de prueba encuentra el apartado que las contesta.** Buscando por palabras, en 30.

El chat está hecho con LangChain y FastAPI. La versión por voz usa ElevenLabs y una API en AWS Lambda.

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900)
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-01A88D)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?logo=elevenlabs&logoColor=white)

<a href="https://asistente-tervalia.vercel.app"><img height="38" src="img/boton-chat.svg" alt="Probar el chat"></a>
<a href="https://github.com/AngelorumCSE/agente-voz-soporte"><picture><source media="(prefers-color-scheme: dark)" srcset="img/codigo-oscuro.svg"><img height="38" src="img/codigo-claro.svg" alt="Ver el código"></picture></a>

<br clear="right">

<a href="https://precios-carburantes.vercel.app"><img align="right" width="430" src="img/radar.png" alt="Mapa de Madrid con el precio de la gasolina 95 en cada gasolinera. La más barata, a 1,249 euros el litro, sale en verde"></a>

### [Radar de carburantes](https://github.com/AngelorumCSE/radar-carburantes)

Un mapa con las gasolineras más baratas cerca de ti y el precio de cada una día a día.

**Unas 11.500 gasolineras y 43.000 precios al día.** Cada mañana, un proceso en Airflow recoge los precios oficiales, comprueba que están bien y los guarda en BigQuery. Funciona solo y no cuesta nada.

![Airflow](https://img.shields.io/badge/Airflow-017CEE?logo=apacheairflow&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![S3](https://img.shields.io/badge/S3-569A31)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

<a href="https://precios-carburantes.vercel.app"><img height="38" src="img/boton-mapa.svg" alt="Abrir el mapa"></a>
<a href="https://github.com/AngelorumCSE/radar-carburantes"><picture><source media="(prefers-color-scheme: dark)" srcset="img/codigo-oscuro.svg"><img height="38" src="img/codigo-claro.svg" alt="Ver el código"></picture></a>

<br clear="right">

<a href="https://inspeccion-piezas.vercel.app"><img align="right" width="430" src="img/piezas.png" alt="La web da por defectuosa la foto de una pieza, con un 99,96 % de probabilidad. Debajo hay más fotos para probar"></a>

### [Detector de defectos en piezas de fundición](https://github.com/AngelorumCSE/inspeccion-piezas)

Una red neuronal mira la foto de una pieza y dice si tiene defectos.

**Encontró 155 de las 156 piezas defectuosas y no dio por mala ninguna de las buenas.** Son 260 fotos que no había visto. Antes tuve que rehacer el reparto, porque las de examen eran copias de las de entrenamiento.

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?logo=onnx&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

<a href="https://inspeccion-piezas.vercel.app"><img height="38" src="img/boton-foto.svg" alt="Probarlo con una foto"></a>
<a href="https://github.com/AngelorumCSE/inspeccion-piezas"><picture><source media="(prefers-color-scheme: dark)" srcset="img/codigo-oscuro.svg"><img height="38" src="img/codigo-claro.svg" alt="Ver el código"></picture></a>

<br clear="right">

<a href="https://tfg-audio-splicing-demo.streamlit.app/"><img align="right" width="430" src="img/audio.png" alt="El sonido de una grabación de 44 segundos. En rojo, el trozo pegado que encuentra el programa, entre los segundos 34,5 y 38"></a>

### [Detector de audios manipulados](https://github.com/AngelorumCSE/tfg-audio-splicing-demo)

Dice si a una grabación de voz le han pegado un trozo de otra y en qué segundos está. Es mi Trabajo Fin de Grado, con un 9 de nota.

**Casi no falla cuando el trozo se grabó en otro sitio** (AUC de 0,99, donde 1 es perfecto y 0,5 es acertar por azar). Contando todos los casos, el AUC es de 0,72.

![librosa](https://img.shields.io/badge/librosa-4B8BBE)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-FF0D57)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)

<a href="https://tfg-audio-splicing-demo.streamlit.app/"><img height="38" src="img/boton-demo.svg" alt="Probar la demo"></a>
<a href="https://github.com/AngelorumCSE/tfg-audio-splicing-demo"><picture><source media="(prefers-color-scheme: dark)" srcset="img/codigo-oscuro.svg"><img height="38" src="img/codigo-claro.svg" alt="Ver el código"></picture></a>

<br clear="right">

<a href="https://digitos-mnist.streamlit.app"><img align="right" width="430" src="img/digitos.png" alt="La web reconoce la foto de un 4 escrito a mano y enseña los tres pasos: lo encuentra, lo deja en 28 x 28 píxeles y calcula cuál es"></a>

### [Reconocimiento de dígitos escritos a mano](https://github.com/AngelorumCSE/reconocimiento-digitos-manuscritos)

Escribe un número en un papel, hazle una foto y te dice cuál es. También funciona con la webcam.

**Acierta el 99,3&nbsp;% de 10.000 números que no había visto**, y el 98,9&nbsp;% si están torcidos.

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?logo=onnx&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)

<a href="https://digitos-mnist.streamlit.app"><img height="38" src="img/boton-web.svg" alt="Probar la web"></a>
<a href="https://github.com/AngelorumCSE/reconocimiento-digitos-manuscritos"><picture><source media="(prefers-color-scheme: dark)" srcset="img/codigo-oscuro.svg"><img height="38" src="img/codigo-claro.svg" alt="Ver el código"></picture></a>

<br clear="right">

## Con qué trabajo

| Tema | Qué he usado |
|---|---|
| **Asistentes con IA** | LangChain, RAG, *tool calling*, embeddings y ElevenLabs, en el [asistente](https://github.com/AngelorumCSE/agente-voz-soporte) |
| **Datos** | SQL, BigQuery, Airflow, pandas, MongoDB y S3, en el [Radar](https://github.com/AngelorumCSE/radar-carburantes) |
| **APIs** | FastAPI (y antes Flask), en el [asistente](https://github.com/AngelorumCSE/agente-voz-soporte), el [Radar](https://github.com/AngelorumCSE/radar-carburantes) y las [piezas](https://github.com/AngelorumCSE/inspeccion-piezas) |
| **Modelos** | PyTorch, scikit-learn, OpenCV y ONNX, en las [piezas](https://github.com/AngelorumCSE/inspeccion-piezas), los [dígitos](https://github.com/AngelorumCSE/reconocimiento-digitos-manuscritos) y el [audio](https://github.com/AngelorumCSE/tfg-audio-splicing-demo) |
| **Nube** | AWS (Lambda, Bedrock, DynamoDB), Google Cloud (BigQuery) y Vercel |
| **Pruebas y despliegue** | pytest, GitHub Actions y Docker |
| **Web** | JavaScript, React, Node.js y Streamlit |
| **En la carrera y el máster** | Java, C, C++ y MATLAB |

## Más sobre mí

- Colaboré en un proyecto de investigación de la Universidad de Málaga sobre la atención al escuchar inglés, en el que se analizaban señales del cerebro (EEG) con MATLAB e IA.
- Tercer puesto en el Vodafone Innovation Hub de 2022, un reto de programación por equipos.
- Inglés B2 (Cambridge Linguaskill).

## In English

I'm a computer engineer in Málaga, Spain, and I'm taking a master's degree in artificial intelligence. I mostly write Python. The projects are in Spanish, but you can try all of them in the browser.

- **[Support assistant](https://github.com/AngelorumCSE/agente-voz-soporte)** ([try it](https://asistente-tervalia.vercel.app)). Answers customers from the company docs and files a ticket when the answer is not there. A chat with LangChain and FastAPI, and a voice agent with ElevenLabs and AWS Lambda.
- **[Fuel price map](https://github.com/AngelorumCSE/radar-carburantes)** ([try it](https://precios-carburantes.vercel.app)). The cheapest petrol stations around you. Airflow loads 43,000 official prices into BigQuery every morning.
- **[Casting defect detector](https://github.com/AngelorumCSE/inspeccion-piezas)** ([try it](https://inspeccion-piezas.vercel.app)). A ResNet18 that finds 155 of 156 defective parts with no false alarms.
- **[Audio tampering detector](https://github.com/AngelorumCSE/tfg-audio-splicing-demo)** ([try it](https://tfg-audio-splicing-demo.streamlit.app/)). My final degree project. Finds pieces of another recording pasted into a voice recording.
- **[Handwritten digits](https://github.com/AngelorumCSE/reconocimiento-digitos-manuscritos)** ([try it](https://digitos-mnist.streamlit.app)). A small PyTorch network, right on 99.3% of unseen digits.

I have a B2 level of English (Cambridge Linguaskill).

---

<sub>Las fotos de las piezas son de <a href="https://www.kaggle.com/datasets/ravirajsinh45/real-life-industrial-dataset-of-casting-product">Ravirajsinh Dabhi</a>, con licencia CC BY-NC-ND 4.0. El mapa es de OpenStreetMap.</sub>
