<div align="center">

# Ángel Soler

**Inteligencia artificial · Datos · Desarrollo web**

[![Correo](https://img.shields.io/badge/angel.soler.encinas%40gmail.com-2a78d6?logo=gmail&logoColor=white)](mailto:angel.soler.encinas@gmail.com)
![Málaga, España · en remoto](https://img.shields.io/badge/Málaga%2C_España-en_remoto-52514e?logo=googlemaps&logoColor=white)

</div>

Aquí publico los proyectos que voy haciendo: modelos de aprendizaje automático, análisis de audio y de imagen, un pipeline de datos, un agente de voz y alguna aplicación web. La mayoría están en Python y casi todos tienen una demo que se puede probar sin instalar nada.

*Machine learning, audio and image analysis, a data pipeline, a voice agent and a few web apps, mostly in Python. Most of them have a demo you can try.*

## Proyectos destacados

<table>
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
      <a href="https://digitos-mnist.streamlit.app"><img src="img/digitos.png" alt="La web reconociendo la foto de un 4 escrito a mano"></a>
      <h3><a href="https://github.com/AngelorumCSE/reconocimiento-digitos-manuscritos">Reconocimiento de dígitos manuscritos</a></h3>
      <p>Siete métodos comparados en MNIST, de plantillas con SSIM a una red convolucional, y reconocimiento en directo con la webcam y en la web.</p>
      <p><b>99,4&nbsp;%</b> en test y <b>98,9&nbsp;%</b> con dígitos girados y desplazados, frente al 82,5&nbsp;% de una LeNet entrenada sin aumento de datos.</p>
      <p><sub>PyTorch · OpenCV · ONNX Runtime · Streamlit</sub></p>
      <p><a href="https://digitos-mnist.streamlit.app"><b>Probar la demo</b></a> · <a href="https://github.com/AngelorumCSE/reconocimiento-digitos-manuscritos">Código</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://precios-carburantes.vercel.app"><img src="img/carburantes.png" alt="El DAG en Airflow con diez días cargados, todos en verde"></a>
      <h3><a href="https://github.com/AngelorumCSE/radar-carburantes">Radar de carburantes</a></h3>
      <p>ETL diario en Airflow que descarga los precios de todas las gasolineras de España, los valida y los carga en BigQuery. Una API REST en Flask los sirve y busca las gasolineras cercanas con MongoDB.</p>
      <p><b>Unas 11.500 gasolineras y 43.000 precios cada día.</b> Se ejecuta solo cada mañana y no cuesta nada: GitHub Actions, BigQuery, MongoDB Atlas y Vercel.</p>
      <p><sub>Python · Airflow · BigQuery · MongoDB · S3 · Flask · Docker</sub></p>
      <p><a href="https://precios-carburantes.vercel.app"><b>Probar la demo</b></a> · <a href="https://github.com/AngelorumCSE/radar-carburantes">Código</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://gasolineras-cercanas.vercel.app"><img src="img/gasolineras.png" alt="Resultados de una búsqueda de gasolineras en Málaga con el mapa"></a>
      <h3><a href="https://github.com/AngelorumCSE/gasolineras-cercanas">Gasolineras cercanas</a></h3>
      <p>Busca las gasolineras más baratas alrededor de un punto con los precios oficiales y las muestra en un mapa.</p>
      <p><b>De 12&nbsp;MB a unos 16&nbsp;KB</b> por búsqueda: una función serverless descarga solo las provincias que tocan el radio.</p>
      <p><sub>React · Leaflet · Node.js en Vercel · GitHub Actions</sub></p>
      <p><a href="https://gasolineras-cercanas.vercel.app"><b>Probar la demo</b></a> · <a href="https://github.com/AngelorumCSE/gasolineras-cercanas">Código</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AngelorumCSE/agente-voz-soporte"><img src="img/agente.png" alt="El agente busca en la documentación y contesta el precio de la fibra de seiscientos megas"></a>
      <h3><a href="https://github.com/AngelorumCSE/agente-voz-soporte">Agente de voz de soporte</a></h3>
      <p>Atiende por voz a los clientes de una operadora inventada: contesta con la documentación de la empresa y abre una incidencia cuando no encuentra la respuesta. El agente está en ElevenLabs y la API, en AWS Lambda.</p>
      <p><b>17 de 20 preguntas de prueba</b> sacan la página correcta entre los tres primeros fragmentos con embeddings de Titan, frente a 14 con búsqueda por palabras. Todo corre en planes gratuitos de ElevenLabs y AWS.</p>
      <p><sub>Python · ElevenLabs · AWS Lambda · Bedrock · DynamoDB · AWS SAM</sub></p>
      <p><a href="https://github.com/AngelorumCSE/agente-voz-soporte"><b>Código</b></a></p>
    </td>
  </tr>
</table>

## Lo que me interesa

- IA aplicada a señales: voz, audio e imagen.
- Evaluar bien los modelos: validación sin fuga de datos, pruebas de robustez y explicabilidad.
- Llevarlos a algo que se pueda usar: exportación a ONNX, demos web y pruebas automáticas.

## Tecnologías

**IA y datos**<br>
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?logo=onnx&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![librosa](https://img.shields.io/badge/librosa-4B8BBE)
![SHAP](https://img.shields.io/badge/SHAP-FF0D57)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-01A88D)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?logo=elevenlabs&logoColor=white)

**Datos y backend**<br>
![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?logo=apacheairflow&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![S3 con boto3](https://img.shields.io/badge/S3_(boto3)-569A31)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)

**Programación**<br>
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?logo=cplusplus&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)

**Herramientas**<br>
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

## Más sobre mí

- Colaboré en un proyecto de investigación de la Universidad de Málaga, junto a Filología Inglesa, sobre la atención en el discurso oral en inglés, en el que se analizaban señales de EEG con MATLAB e IA.
- Tercer puesto en el Vodafone Innovation Hub (2022), un reto de programación por equipos.
- Inglés B2 (Cambridge Linguaskill).

<details>
<summary><b>In English</b></summary>

This is where I publish the projects I build: machine learning, audio and image analysis, a data pipeline, a voice agent and a few web apps, mostly in Python. Most of them have a demo anyone can try.

- **Audio tampering detector** (final degree project, graded 9.0/10): locates splices in voice recordings and generates a forensic PDF report with the audio's SHA-256 hash. ROC-AUC 0.72 with speaker-grouped cross-validation, after finding and fixing a data leak, and 0.99 when the inserted segment comes from a different acoustic environment.
- **Casting defect detector:** a ResNet18 fine-tuned with PyTorch on real industrial photos, exported to ONNX and served by a FastAPI app that runs without PyTorch. It finds 155 of 156 defective parts with no false alarms on 260 test photos, after finding out that the dataset's official split leaked: its test photos were copies of training photos.
- **Handwritten digit recognition:** seven methods compared on MNIST, from SSIM templates to a CNN. 99.4% test accuracy and 98.9% on rotated and shifted digits (82.5% for a LeNet trained without data augmentation), with a real-time webcam demo and a Streamlit app running on ONNX Runtime.
- **Radar de carburantes:** a daily Airflow ETL that downloads the prices of every petrol station in Spain, validates them and loads them into BigQuery, with a Flask REST API on top and a MongoDB geospatial search for nearby stations. It runs by itself every morning at no cost, on GitHub Actions, BigQuery, MongoDB Atlas and Vercel.
- **Nearby petrol stations:** a React and Leaflet web app whose Vercel serverless function cuts a 12&nbsp;MB download to about 16&nbsp;KB per search.
- **Voice support agent:** an ElevenLabs voice agent for a made-up fibre and mobile operator. It answers from the company's documentation and opens a ticket when the answer isn't there, through an API on AWS Lambda with Titan embeddings on Bedrock and DynamoDB. With embeddings, the right page comes up in the top three for 17 of 20 test questions, against 14 with keyword search.

I also took part in a University of Málaga research project on attention in spoken English, which analysed EEG signals with MATLAB and AI, and I have a B2 level of English (Cambridge Linguaskill).

</details>

## Contacto

angel.soler.encinas@gmail.com · Málaga, España (en remoto)
