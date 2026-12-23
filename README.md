<div align="center">

# Ángel Soler

**Ingeniero de IA · Python · Datos y APIs**

[![Correo](https://img.shields.io/badge/angel.soler.encinas%40gmail.com-2a78d6?logo=gmail&logoColor=white)](mailto:angel.soler.encinas@gmail.com)
![Málaga, España · en remoto](https://img.shields.io/badge/Málaga%2C_España-en_remoto-52514e?logo=googlemaps&logoColor=white)

</div>

Soy ingeniero informático y ahora curso el Máster en Inteligencia Artificial de la UNIR. Aquí están mis proyectos: un agente de soporte, por voz y por chat, que contesta con la documentación de una empresa, un mapa de gasolineras que se actualiza solo cada mañana y varios modelos de imagen y de audio. Casi todos tienen una demo que se abre en el navegador, sin instalar nada.

*AI engineer in Málaga, Spain. A voice and chat support agent with RAG, a daily data pipeline and a few image and audio models, mostly in Python. [Read this in English](#in-english).*

## Proyectos

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://asistente-tervalia.vercel.app"><img src="img/agente.png" alt="El chat explica cómo tener internet en Nueva York y cuánto cuesta"></a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/AngelorumCSE/agente-voz-soporte">Agente de soporte, por voz y por chat</a></h3>
      <p>Atiende a los clientes de una operadora inventada. Busca la respuesta en la documentación de la empresa (RAG) y, si no la encuentra, abre una incidencia. El de voz usa ElevenLabs y una API en AWS Lambda; el chat está hecho con LangChain y FastAPI.</p>
      <p><b>En 18 de 20 preguntas</b>, la búsqueda del chat trae la página correcta entre los tres primeros resultados. La del agente de voz, en 17; buscando por palabras, en 14. El primer prompt de voz pasó 13 de las 15 simulaciones evaluadas, y de los dos fallos salió el segundo.</p>
      <p><sub>Python · LangChain · FastAPI · ElevenLabs · Amazon Bedrock · AWS Lambda · DynamoDB</sub></p>
      <p><a href="https://asistente-tervalia.vercel.app"><b>Probar el chat</b></a> · <a href="https://github.com/AngelorumCSE/agente-voz-soporte#una-conversación">Ver una conversación por voz</a> · <a href="https://github.com/AngelorumCSE/agente-voz-soporte">Código</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://precios-carburantes.vercel.app"><img src="img/carburantes.png" alt="Mapa de Madrid con el precio de cada gasolinera y, al lado, el histórico de la más barata"></a>
      <h3><a href="https://github.com/AngelorumCSE/radar-carburantes">Radar de carburantes</a></h3>
      <p>Un mapa con las gasolineras más baratas cerca de ti y el precio de cada una día a día. Los datos los recoge cada mañana un ETL en Airflow, que los comprueba y los carga en BigQuery, y la web los pide a una API en FastAPI.</p>
      <p><b>Unas 11.500 gasolineras y 43.000 precios al día</b>, sin pagar nada: todo corre en planes gratuitos.</p>
      <p><sub>Python · Airflow · BigQuery · MongoDB · S3 · FastAPI · Docker · React</sub></p>
      <p><a href="https://precios-carburantes.vercel.app"><b>Abrir el mapa</b></a> · <a href="https://precios-carburantes.vercel.app/docs"><b>Probar la API</b></a> · <a href="https://github.com/AngelorumCSE/radar-carburantes">Código</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://inspeccion-piezas.vercel.app"><img src="img/piezas.png" alt="La demo marcando como defectuosa la foto de una pieza con rebabas"></a>
      <h3><a href="https://github.com/AngelorumCSE/inspeccion-piezas">Detector de defectos en piezas de fundición</a></h3>
      <p>Una ResNet18 que mira la foto de una pieza de fundición y dice si tiene defectos, servida con una API en FastAPI que funciona sin PyTorch.</p>
      <p><b>155 de 156 defectuosas detectadas y ninguna falsa alarma</b> en 260 fotos de prueba, tras descubrir que la partición oficial del conjunto tenía fuga de datos.</p>
      <p><sub>PyTorch · OpenCV · ONNX Runtime · FastAPI · Docker</sub></p>
      <p><a href="https://inspeccion-piezas.vercel.app"><b>Probar la demo</b></a> · <a href="https://github.com/AngelorumCSE/inspeccion-piezas">Código</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://tfg-audio-splicing-demo.streamlit.app/"><img src="img/tfg.png" alt="La demo del detector marcando una grabación como manipulada"></a>
      <h3><a href="https://github.com/AngelorumCSE/tfg-audio-splicing-demo">Detector de manipulaciones de audio</a></h3>
      <p>Detecta y localiza empalmes en grabaciones de voz y genera un informe pericial en PDF con el hash SHA-256 del audio. Trabajo Fin de Grado, calificado con un 9,0.</p>
      <p><b>ROC-AUC de 0,72</b> con validación cruzada por hablante, tras detectar y corregir una fuga de datos, y de <b>0,99</b> cuando el fragmento insertado viene de otro entorno acústico.</p>
      <p><sub>Python · librosa · scikit-learn · SHAP · Streamlit</sub></p>
      <p><a href="https://tfg-audio-splicing-demo.streamlit.app/"><b>Probar la demo</b></a> · <a href="https://github.com/AngelorumCSE/tfg-audio-splicing-demo">Código</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://digitos-mnist.streamlit.app"><img src="img/digitos.png" alt="La web reconociendo la foto de un 4 escrito a mano"></a>
      <h3><a href="https://github.com/AngelorumCSE/reconocimiento-digitos-manuscritos">Reconocimiento de dígitos manuscritos</a></h3>
      <p>Siete métodos comparados en MNIST, de plantillas con SSIM a una red convolucional, y reconocimiento en directo con la webcam y en la web.</p>
      <p><b>99,4&nbsp;%</b> en test y <b>98,9&nbsp;%</b> con dígitos girados y desplazados, frente al 82,5&nbsp;% de una LeNet entrenada sin aumento de datos.</p>
      <p><sub>PyTorch · OpenCV · ONNX Runtime · Streamlit</sub></p>
      <p><a href="https://digitos-mnist.streamlit.app"><b>Probar la demo</b></a> · <a href="https://github.com/AngelorumCSE/reconocimiento-digitos-manuscritos">Código</a></p>
    </td>
  </tr>
</table>

## Lo que me interesa

- Los agentes y el RAG, y sobre todo saber si responden bien. En el de voz puse a un LLM de juez y se le pasaron los dos fallos que sí vieron las simulaciones.
- Medir los modelos sin hacerse trampas. En el TFG y en el de las piezas había datos repetidos entre entrenamiento y prueba, y el resultado parecía mejor de lo que era.
- Que lo que hago se pueda usar: una API, una demo y pruebas que se pasan solas en cada cambio.

## Tecnologías

**Lenguajes**<br>
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

**Inteligencia artificial**<br>
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-01A88D)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?logo=elevenlabs&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?logo=onnx&logoColor=white)
![librosa](https://img.shields.io/badge/librosa-4B8BBE)
![SHAP](https://img.shields.io/badge/SHAP-FF0D57)

**Datos y APIs**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?logo=apacheairflow&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)

**Nube y herramientas**<br>
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900)
![S3 con boto3](https://img.shields.io/badge/S3_(boto3)-569A31)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

**Web**<br>
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)

**En la carrera y el máster**<br>
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?logo=cplusplus&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8)

## Más sobre mí

- Colaboré en un proyecto de investigación de la Universidad de Málaga, junto a Filología Inglesa, sobre la atención en el discurso oral en inglés, en el que se analizaban señales de EEG con MATLAB e IA.
- Tercer puesto en el Vodafone Innovation Hub (2022), un reto de programación por equipos.
- Inglés B2 (Cambridge Linguaskill).

## In English

<details>
<summary><b>Projects and background</b></summary>

I'm a computer engineer based in Málaga, Spain, currently taking a master's degree in Artificial Intelligence at UNIR. These are my projects, and most of them have a demo you can open in the browser.

- **[Support agent, by voice and chat](https://github.com/AngelorumCSE/agente-voz-soporte):** an ElevenLabs voice agent for a made-up fibre and mobile operator. It answers from the company's documentation and opens a ticket when the answer isn't there, through an API on AWS Lambda with Titan embeddings on Bedrock and DynamoDB. There is also a [text chat you can try](https://asistente-tervalia.vercel.app), built with LangChain and FastAPI. Its search puts the right page in the top three for 18 of 20 test questions, against 14 with keyword search.
- **[Radar de carburantes](https://github.com/AngelorumCSE/radar-carburantes):** a React map of the cheapest petrol stations around you, with the daily price history of each one. Every morning an Airflow ETL downloads the prices of every station in Spain, validates them and loads them into BigQuery, and a FastAPI service exposes them, with a MongoDB geospatial search for nearby stations. It runs by itself at no cost.
- **[Casting defect detector](https://github.com/AngelorumCSE/inspeccion-piezas):** a ResNet18 fine-tuned with PyTorch on real industrial photos, exported to ONNX and served by a FastAPI app that runs without PyTorch. It finds 155 of 156 defective parts with no false alarms on 260 test photos, after finding out that the dataset's official split leaked: its test photos were copies of training photos.
- **[Audio tampering detector](https://github.com/AngelorumCSE/tfg-audio-splicing-demo)** (final degree project, graded 9.0/10): locates splices in voice recordings and generates a forensic PDF report with the audio's SHA-256 hash. ROC-AUC 0.72 with speaker-grouped cross-validation, after finding and fixing a data leak, and 0.99 when the inserted segment comes from a different acoustic environment.
- **[Handwritten digit recognition](https://github.com/AngelorumCSE/reconocimiento-digitos-manuscritos):** seven methods compared on MNIST, from SSIM templates to a CNN. 99.4% test accuracy and 98.9% on rotated and shifted digits (82.5% for a LeNet trained without data augmentation), with a real-time webcam demo and a Streamlit app running on ONNX Runtime.

I also took part in a University of Málaga research project on attention in spoken English, which analysed EEG signals with MATLAB and AI, and I have a B2 level of English (Cambridge Linguaskill).

</details>

## Contacto

angel.soler.encinas@gmail.com · Málaga, España (en remoto)
