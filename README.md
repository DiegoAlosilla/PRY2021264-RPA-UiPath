# RPA de QA configurable con Excel

Un proyecto de UiPath Studio que ejecuta las filas de `Automatizacion.xlsx` en orden. Cada fila indica el elemento de la web, la acción y, cuando corresponde, el dato que debe usar. Los ejemplos de Angular y React alimentan el mismo `Main.xaml`.

## 1. Instala los requisitos

| Requisito | Instalación |
| --- | --- |
| Windows 11 de 64 bits | Usa una sesión de escritorio interactiva. |
| UiPath Studio, Robot y Assistant | Instálalos del mismo canal e inicia sesión con una cuenta habilitada para ejecutar. El proyecto tiene compatibilidad **Windows**. [Instalador Community](https://download.uipath.com/connected-installer/latest/community/UiPathPlatform.msi) · [Opciones de instalación](https://docs.uipath.com/studio/standalone/latest/user-guide/install-studio) |
| Google Chrome y extensión de UiPath | En Studio, abre **Inicio → Herramientas → Extensión de Chrome** y habilítala en Chrome. El flujo clásico navega usando la interfaz de Chrome en español. [Descargar Chrome](https://www.google.com/chrome/) · [Extensión de UiPath](https://docs.uipath.com/studio/standalone/2025.10/user-guide/extension-for-chrome) |
| Excel y Word de escritorio | Excel lee las tablas de entrada. Word crea el informe y lo exporta a PDF. [Instalar Microsoft 365 de escritorio](https://support.microsoft.com/office/4414eaaf-0478-48be-9c42-23adc4716658) |

El proyecto usa actividades de UiPath y Office. Puedes ejecutarlo con estos requisitos, sin instalar Python.

Las versiones de actividades se restauran desde `project.json`. Excel **2.12.3**, System **22.4.4**, UI Automation **22.4.8** y Word **1.13.3**. La instalación de referencia usa Studio/Robot **26.0.197-cloud.24027**, Chrome **139.0.7258.155** y Microsoft 365 de escritorio **16.0.20625.20108**. Son las versiones de la prueba. Usa versiones vigentes que mantengan compatibilidad con la extensión.

## 2. Abre el proyecto en UiPath Studio

1. Clona el repositorio o extrae el ZIP completo en una carpeta local con permiso de escritura.
2. En UiPath Studio, elige **Abrir proyecto local** y selecciona el archivo **`project.json`** de la raíz. Espera a que se restauren las actividades.
3. En el panel **Proyecto**, abre **`Main.xaml`**.

## 3. Prepara los archivos de Input

La carpeta activa es **`Input/`**, junto a `project.json`. Viene preparada con la demostración corta de Angular. Para ejecutar el recorrido completo de una plataforma, copia los tres archivos de **`Ejemplos/React/`** o **`Ejemplos/Angular/`** a `Input/`, reemplazando los archivos activos.

| Archivo | Para qué sirve |
| --- | --- |
| `Automatizacion.xlsx` | La hoja **URLs** indica dónde iniciar, en **B2**. La tabla **CARACTERISTICAS** contiene los pasos, localizadores, acciones y momentos en que se captura evidencia. |
| `Datos.xlsx` | La tabla **DATA** contiene pares **ID → DATA**, como `correo_demo`, `clave_demo` o `archivo_importacion`. Una fila de automatización usa **ID_DATOS** para buscar ese valor. |
| `Importacion.xlsx` | Archivo de ejemplo que se selecciona en el formulario web. El valor de `archivo_importacion` indica su nombre. Puedes usar otros archivos dentro de `Input/` si la web los acepta y los referencias desde **DATA**. Solo se requiere al ejecutar una carga. |

El ejemplo de **Angular** registra una cuenta de ensayo. Si lo repites, usa un correo sintético nuevo y cambia el identificador `session` de la URL para empezar con otra sesión. El ejemplo de **React** entra con la cuenta sintética ya preparada en `Datos.xlsx`. Conserva la URL de ese ejemplo para abrir su sesión de ensayo. Usa los tres archivos de una sola carpeta, porque el archivo de Angular lleva **type** y el de React lleva **color**.

### Criterios de los ejemplos

Cada Automatizacion.xlsx de Ejemplos/Angular y Ejemplos/React contiene 40 criterios de aceptación. La columna I (Historia de Usuario) identifica el criterio con un nombre descriptivo. Sus filas consecutivas detallan las acciones en orden y la columna J indica el resultado esperado. La última fila de cada criterio marca la captura.

Copia también el Datos.xlsx del mismo ejemplo porque sus valores son los que referencian los pasos. Las verificaciones de catálogo vacío e importación se prepararon en sesiones de ensayo con el catálogo vacío. Para repetirlas, usa una sesión limpia en Angular o una cuenta de prueba con catálogo vacío en React.

### Lo que muestra el QA en Excel

Abre **CARACTERISTICAS**. Cada fila indica una acción. Por ejemplo, en Angular:

| B · TAG | C · ATRIBUTE | D · ATRIBUTE-VALUE | E · ACCION | F · ID_DATOS | Qué hace |
| --- | --- | --- | --- | --- | --- |
| `selector` | `#username` | `none` | `click` | `none` | Coloca el cursor en el campo de correo. |
| `xpath` | `//*[@id="username"]` | `none` | `input` | `correo_demo` | Escribe el correo de la tabla **DATA**. |
| `input` | `id` | `password` | `input` | `clave_demo` | Busca `input[id="password"]` e ingresa la clave. |
| `selector` | `form button.btn-primary` | `none` | `click` | `none` | Pulsa Ingresar. |

En Chrome, haz clic derecho sobre el elemento y elige **Inspeccionar**. En el panel Elementos, usa **Copiar → Copiar selector** y pégalo en **C** con `TAG=selector`. Puedes usar `#idDelBoton` si existe un ID único o un selector como `button[type="submit"]` si identifica al botón correcto. Con `TAG=xpath`, pega en **C** un XPath absoluto de Chrome con posiciones, como `/html/body/div[2]/button[1]`, o uno simple por atributo, como `//*[@id="username"]`.

Las acciones del flujo son `click`, `input`, `select`, `delay`, `upload` y `alert`. En una carga, una fila `click` abre el selector de archivos y una fila `upload` busca en **DATA** el nombre del archivo. Si la web tiene un botón de confirmación, añade su `click` en otra fila. Marca **SCREENSHOT = Si** en los pasos que quieras documentar. Agrega las filas dentro de las tablas de Excel, conserva sus encabezados y guarda los cambios.

### Usar otra web

1. Cambia **URLs!B2** por la URL de inicio de la web de prueba.
2. En **CARACTERISTICAS**, define los pasos y pega los localizadores de esa web. Conserva un ID numérico distinto por paso.
3. Edita **DATA** para añadir los valores que vas a escribir y coloca en **Input** los archivos de carga que hagan falta.
4. Ejecuta el mismo `Main.xaml` desde Studio. Este flujo cubre las acciones compatibles que estén definidas en la hoja.

## 4. Ejecuta y revisa Output

Con **Main.xaml** abierto, despliega el botón ▶ de Studio y elige **Ejecutar archivo**. Mantén el equipo desbloqueado durante la navegación y la captura.

En **`Output/<fecha-hora-id>/`** encontrarás **`Automatizacion.docx`** y, al finalizar, **`Automatizacion.pdf`**. Cada captura incluye el paso y su resultado esperado. Compara la captura con lo esperado para registrar el resultado de la prueba. Si la ejecución se interrumpe, el panel **Salida** de Studio muestra el paso en curso y el mensaje de error. Cada ejecución crea una carpeta propia.


## Validación técnica

El 26 de noviembre de 2026 se ejecutaron las demostraciones iniciales de Angular y React con UiPath. Ambos completaron el acceso, cargaron los dos productos de `Importacion.xlsx` y generaron Word y PDF.

También se abrió el mismo proyecto en Studio contra un formulario local distinto. Se cambiaron `Automatizacion.xlsx` y `Datos.xlsx`. El robot usó un XPath con índice para escribir en el segundo campo, pulsó el botón indicado por ID y capturó la confirmación en el informe de `Output`.
