# Tutorial: Extractor Web Estructurado IA

Esta guía paso a paso está pensada para que puedas usar **Extractor Web Estructurado IA** sin necesidad de saber programar. Con esta aplicación puedes tomar información de casi cualquier página web (o de un texto/HTML copiado) y convertirla en datos ordenados listos para copiar en **Tabla, JSON, CSV o Markdown**.

---

## 1. Requisitos previos

Antes de empezar, asegúrate de tener en tu PC con Windows:

1. **Python** instalado (marcar la casilla *Add Python to PATH* durante la instalación).
2. **Al menos uno de estos motores de IA:**
   * **Ollama** (recomendado para uso local y gratis): instalado en tu PC con un modelo descargado (por ejemplo, `qwen2.5:7b`).
   * **FreeLLMAPI** (u otra API compatible con OpenAI): como respaldo o alternativa en la nube.

---

## 2. Estructura de tu carpeta

Tu carpeta `Extractor-Web-IA` debe verse así:

```text
Extractor-Web-IA/
├── iniciar.bat         ← Doble clic para abrir la app
├── main.py             ← Servidor en Python (FastAPI)
├── requirements.txt    ← Lista de librerías necesarias
├── config.json         ← Se crea solo al guardar tus ajustes
└── static/
    └── index.html      ← Interfaz visual en el navegador
```

---

## 3. Cómo iniciar la aplicación

1. Entra a tu carpeta `E:\Internet-Venta-Marketing2\Extractor-Web-IA`.
2. Haz **doble clic en `iniciar.bat`**.
3. La primera vez:
   * Creará un entorno virtual (`.venv`).
   * Instalará las dependencias de Python.
   * Descargará el navegador interno de Playwright (Chromium) para páginas dinámicas. *(Si no quieres esperar, puedes presionar `Ctrl + C` durante esa descarga; el modo HTTP rápido seguirá funcionando).*
4. Se abrirá una ventana negra llamada **`ExtractorWebIA`** — **déjala abierta** mientras uses la app.
5. En unos segundos se abrirá tu navegador en:

   ```text
   http://127.0.0.1:8080
   ```

> **Consejo:** Si cierras la ventana negra o pulsas `Ctrl + C`, la aplicación se apaga.

---

## 4. Activar Ollama y FreeLLMAPI (solo la primera vez)

En la parte superior de la pantalla verás los indicadores de estado y botones de activación:

* **`Ollama: activo / apagado`**
* **`FreeLLMAPI: activo / apagado`**

### Pasos para dejarlos listos automáticamente:

1. Pulsa el botón **`Activar Ollama`** o **`Activar FreeLLMAPI`** según lo que quieras usar.
2. Espera unos segundos y pulsa **`Actualizar estado`** si no se pone en verde de inmediato.
3. En la sección **Motor de IA**, marca las casillas:
   * ☑ **Recordar y activar Ollama al abrir**
   * ☑ **Recordar y activar FreeLLMAPI al abrir**
4. Pulsa **`Guardar configuración`**.

A partir de ese momento, tus ajustes quedarán guardados en `config.json` y la app intentará activar los motores automáticamente cada vez que la abras.

---

## 5. Cómo extraer datos paso a paso

### Opción A: Desde una URL

1. Deja seleccionada la pestaña **`Desde URL`**.
2. Pega la dirección web (ejemplo: `https://ejemplo.com/productos`).
3. Si la página es una tienda moderna o carga su contenido con JavaScript y el modo normal sale vacío, marca la casilla:
   * ☑ **`Usar Playwright (para páginas con JavaScript dinámico / tiendas modernas)`**.

### Opción B: Pegar HTML / Texto

Si una página bloquea descargas automáticas:

1. Abre la web en tu navegador normal.
2. Selecciona y copia el contenido (o haz clic derecho → *Ver código fuente* / *Inspeccionar*).
3. En la app, cambia a la pestaña **`Pegar HTML / Texto`** y pégalo ahí.

### Elegir qué extraer

1. Usa una **plantilla rápida** (un solo clic):
   * **Negocios / Contactos**
   * **Productos / Precios**
   * **Artículo / Resumen**
   * **Enlaces / Recursos**
2. O escribe tu propia instrucción en **`¿Qué datos quieres extraer?`**.
3. *(Opcional)* En **`Campos exactos`**, escribe las columnas que quieres separadas por comas, por ejemplo:

   ```text
   nombre, precio, telefono, email, url
   ```
4. Pulsa **`Extraer datos estructurados`**.

---

## 6. Cómo copiar o descargar los resultados

En el panel derecho puedes cambiar la vista de los mismos datos con un clic:

* **`Tabla`**: ideal para revisar visualmente.
* **`JSON`**: ideal para usar en código, APIs o automatizaciones.
* **`CSV`**: ideal para abrir en Excel o Google Sheets.
* **`Markdown`**: ideal para pegar en Notion, informes o documentación.

Botones disponibles:

* **`Copiar vista`**: copia al portapapeles lo que estés viendo.
* **`Descargar JSON`**: guarda un archivo `extraccion.json`.
* **`Descargar CSV`**: guarda un archivo `extraccion.csv`.

---

## 7. Usar la app desde otros programas (API local)

Si quieres conectar el extractor con scripts, bots o automatizaciones, mientras `ExtractorWebIA` esté abierto puedes enviar una petición `POST` a:

```text
http://127.0.0.1:8080/api/extract
```

Ejemplo del cuerpo JSON:

```json
{
  "url": "https://ejemplo.com/productos",
  "prompt": "Extrae nombre y precio de cada producto",
  "fields": ["nombre", "precio"],
  "use_playwright": false
}
```

---

## 8. Solución de problemas comunes

| Problema | Qué hacer |
| :--- | :--- |
| La página del navegador dice que no puede conectar | Revisa que la ventana negra `ExtractorWebIA` siga abierta y recarga con `Ctrl + F5`. |
| Dice `Ollama: apagado` | Pulsa **`Activar Ollama`** y espera 5 segundos, o abre Ollama manualmente en tu PC. |
| Dice `FreeLLMAPI: apagado` | Asegúrate de tener FreeLLMAPI instalado y abierto; la app detecta su configuración automáticamente si existe. |
| Error `422` o contenido vacío al leer una URL | Activa **`Usar Playwright`**. Si sigue fallando, usa la pestaña **`Pegar HTML / Texto`**. |
| El modelo responde pero dice que no es JSON válido | Cambia a un modelo más capaz (como `qwen2.5:7b` o superior) o especifica los **`Campos exactos`**. |
| Se queda descargando Chromium mucho tiempo | Pulsa `Ctrl + C` para saltarlo y usa el modo HTTP rápido o **Pegar HTML / Texto**. |