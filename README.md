# Monitor de Ergonomia con Teachable Machine

Aplicacion web que utiliza la camara del dispositivo y un modelo de reconocimiento de posturas creado con Teachable Machine para clasificar, en tiempo real, si una persona mantiene una postura correcta, una mala postura o no se encuentra frente a la camara.

## Estado actual del proyecto

El proyecto ya cuenta con:

- Interfaz web adaptable para escritorio y dispositivos moviles.
- Acceso a la camara desde el navegador.
- Carga del modelo de poses y sus metadatos.
- Analisis continuo de los puntos clave del cuerpo.
- Clasificacion entre tres estados: postura correcta, mala postura y ausente.
- Visualizacion del video junto con el esqueleto detectado.
- Indicador del estado actual mediante icono, titulo y color.
- Porcentajes de confianza para cada clase del modelo.
- Contador de alertas de mala postura.
- Temporizador acumulado de tiempo con buena postura.
- Mensajes de ayuda y errores para permisos de camara o carga del modelo.
- Compatibilidad con modo claro y modo oscuro segun la preferencia del navegador.
- Diseno accesible con mensajes para lectores de pantalla y soporte de movimiento reducido.

## Funcionamiento

1. La pagina solicita permiso para utilizar la camara.
2. Se carga el modelo local `my_pose_model/model.json`.
3. TensorFlow.js y PoseNet detectan los puntos clave del cuerpo.
4. El modelo clasifica la postura capturada.
5. Cuando la confianza alcanza el 80 %, la interfaz muestra el estado correspondiente.
6. El contador registra cada inicio de una deteccion sostenida de mala postura.
7. El tiempo acumulado aumenta mientras se reconoce una postura correcta.

## Clases entrenadas

El modelo incluye las siguientes clases:

| Clase | Uso en la aplicacion |
|---|---|
| Postura Correcta | Muestra una confirmacion positiva y suma tiempo a la estadistica |
| Mala Postura | Muestra una alerta y aumenta el contador |
| Ausente | Indica que no se detecta a la persona frente a la camara |

Los archivos se generaron con:

- Teachable Machine Pose
- TensorFlow.js
- PoseNet con MobileNetV1
- Resolucion de entrada: `257`
- Umbral de visualizacion del esqueleto: `0.5`
- Umbral de confianza para cambiar el estado: `80 %`

## Estructura del proyecto

```text
my-pose-model/
├── index.html
├── README.md
└── my_pose_model/
    ├── metadata.json
    ├── model.json
    └── weights.bin
```

- `index.html`: contiene la interfaz, los estilos y la logica de captura y prediccion.
- `my_pose_model/model.json`: arquitectura del modelo entrenado.
- `my_pose_model/weights.bin`: pesos entrenados.
- `my_pose_model/metadata.json`: nombres de las clases y configuracion de PoseNet.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- TensorFlow.js `1.3.1`
- Teachable Machine Pose `0.8`
- Canvas API
- MediaDevices Camera API

## Como ejecutar el proyecto

El navegador no permite acceder a la camara desde un archivo abierto directamente mediante `file://`. Ejecuta el proyecto con un servidor local.

### Con Live Server en VS Code

1. Instala la extension **Live Server**.
2. Abre la carpeta del proyecto en VS Code.
3. Haz clic derecho sobre `index.html`.
4. Selecciona **Open with Live Server**.
5. Pulsa **Iniciar monitoreo** y autoriza el acceso a la camara.

### Con Python

Desde la carpeta del proyecto, ejecuta:

```bash
python -m http.server 5500
```

Luego abre `http://localhost:5500` en el navegador.

## Configuracion disponible

En `index.html` pueden ajustarse las siguientes constantes:

```javascript
const UMBRAL = 0.8;
const TAM_MAX = 400;
const CONFIANZA_ESQUELETO = 0.5;
```

- `UMBRAL`: probabilidad minima requerida para aceptar una prediccion.
- `TAM_MAX`: tamano maximo interno del lienzo de la camara.
- `CONFIANZA_ESQUELETO`: confianza minima para dibujar puntos y segmentos del esqueleto.

## Posibles mejoras

- Guardar historial de sesiones y alertas.
- Permitir configurar los tiempos y el umbral de confianza.
- Agregar notificaciones sonoras opcionales.
- Mostrar recomendaciones personalizadas segun la postura.
- Incluir contador de tiempo para cada tipo de postura.
- Entrenar el modelo con mas personas, angulos y condiciones de iluminacion.
- Desplegar la aplicacion en HTTPS para facilitar su uso en otros dispositivos.