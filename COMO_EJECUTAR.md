# Cómo ejecutar y comprender el proyecto

## 1. Introducción breve

Esta aplicación está construida en Django y permite validar documentos contractuales o anexos contra los datos ingresados por un usuario. El flujo principal consiste en recibir un formulario con datos de una persona, subir uno o varios archivos en formato PDF o DOCX, extraer texto del documento, comparar campos como nombre, documento, cargo, fechas, montos, cargos, auxilios y otros datos, y devolver un resultado por archivo indicando si la información es correcta, similar, incompleta o inconsistente.

El proyecto está organizado como un proyecto Django clásico con una única app principal llamada validar_archivos. La lógica de negocio real está concentrada en la vista principal, las utilidades de extracción y validación, y los extractores especializados por tipo de documento.

## 2. Funcionamiento

El flujo real de la aplicación es el siguiente:

1. La petición entra al proyecto Django a través de la URL raíz definida en [app/app/urls.py](app/app/urls.py). Allí, la ruta vacía redirige a las URLs de la app [app/validar_archivos/urls.py](app/validar_archivos/urls.py).
2. La vista [app/validar_archivos/views.py](app/validar_archivos/views.py) atiende tanto solicitudes GET como POST. Cuando la petición es GET, prepara el formulario y muestra la plantilla [app/templates/validar_documentos.html](app/templates/validar_documentos.html).
3. Cuando la petición es POST, la vista guarda los datos del formulario en la sesión del usuario usando la clave form_data. Esto permite conservar los datos ingresados entre solicitudes.
4. Se valida el formulario con [app/validar_archivos/forms.py](app/validar_archivos/forms.py). Si el formulario es válido, se recorren los archivos subidos y se procesa cada uno por separado.
5. Para cada archivo, la vista identifica el tipo de documento seleccionado (por ejemplo, AUXILIO, CONDICIONES, CONTRATO, MAN_CONF, MEDICAS o RIESGO) y ejecuta lo siguiente:
   - Extrae campos estructurados con [app/validar_archivos/extractores_por_tipo.py](app/validar_archivos/extractores_por_tipo.py), según el tipo del documento.
   - Vuelve a colocar el puntero del archivo al inicio y extrae texto plano con [app/validar_archivos/utils.py](app/validar_archivos/utils.py).
   - Valida el nombre contra el texto del documento usando funciones como validar_nombre y comparadores de similitud.
   - Valida el documento (cédula) usando [app/validar_archivos/buscar_documento_mejorado.py](app/validar_archivos/buscar_documento_mejorado.py), que busca agresivamente números de documento en el texto y detecta inconsistencias internas.
   - Valida campos adicionales como cargo, salario, auxilios, fechas y otros, según el tipo de documento, utilizando las funciones de validación definidas en [app/validar_archivos/utils.py](app/validar_archivos/utils.py).
6. La vista combina los resultados de nombre, documento y campos adicionales en un estado general para cada archivo, que puede ser CORRECTO o INCORRECTO, entre otros estados derivados de la lógica definida en el propio archivo.
7. Finalmente, la vista renderiza la plantilla [app/templates/validar_documentos.html](app/templates/validar_documentos.html) con los resultados de validación listos para mostrarse en la interfaz.

En resumen, la aplicación no usa una base de datos transaccional para el flujo principal; la información se maneja principalmente a través del formulario, los archivos cargados y la sesión del usuario.

## 3. Estructura técnica

| Archivo o carpeta | Rol |
|---|---|
| [app/](app/) | Directorio principal del proyecto Django. |
| [app/app/](app/app/) | Configuración del proyecto Django: settings, URLs, WSGI y ASGI. |
| [app/app/settings.py](app/app/settings.py) | Configuración general del proyecto: aplicaciones instaladas, middleware, plantillas, static files, SECRET_KEY y configuración de carga de archivos. |
| [app/app/urls.py](app/app/urls.py) | URLconf global del proyecto. Define la ruta raíz que incluye las URLs de la app validar_archivos y la ruta de administración. |
| [app/manage.py](app/manage.py) | Punto de entrada para ejecutar comandos de Django como runserver, migrate y collectstatic. |
| [app/validar_archivos/](app/validar_archivos/) | App principal de la lógica del negocio. |
| [app/validar_archivos/views.py](app/validar_archivos/views.py) | Contiene la vista principal validar_documentos, que orquesta la validación completa. |
| [app/validar_archivos/forms.py](app/validar_archivos/forms.py) | Define el formulario de entrada con los campos que recibe la aplicación. |
| [app/validar_archivos/utils.py](app/validar_archivos/utils.py) | Contiene funciones de extracción de texto, limpieza de texto, comparación de nombres, validación de campos, formatos de monto, fechas y lógica general de validación. |
| [app/validar_archivos/extractores_por_tipo.py](app/validar_archivos/extractores_por_tipo.py) | Implementa extractores especializados para cada tipo de documento, con reglas específicas para extraer campos como cargo, salario, auxilios y fechas. |
| [app/validar_archivos/buscar_documento_mejorado.py](app/validar_archivos/buscar_documento_mejorado.py) | Implementa la lógica para buscar números de documento dentro del texto y detectar inconsistencias. |
| [app/validar_archivos/urls.py](app/validar_archivos/urls.py) | Define las rutas internas de la app. |
| [app/templates/validar_documentos.html](app/templates/validar_documentos.html) | Plantilla HTML que contiene la interfaz para cargar archivos y mostrar resultados. |
| [requirements.txt](requirements.txt) | Dependencias Python del proyecto. |
| [build_files.sh](build_files.sh) | Script de automatización para instalar dependencias, recolectar estáticos y ejecutar migraciones. |
| [vercel.json](vercel.json) | Configuración de despliegue para Vercel. |
| [api/index.py](api/index.py) | Punto de entrada para la integración con Vercel usando WSGI de Django. |

## 4. Endpoints principales

| Ruta | Función | Propósito |
|---|---|---|
| `/` | validar_documentos | Pantalla principal de validación de documentos. Recibe el formulario y los archivos para procesarlos. |
| `/admin/` | admin.site.urls | Panel de administración de Django. |

## 5. Requisitos

### Lenguaje y runtime

- El proyecto está desarrollado en Python.
- Usa Django 6.0.6, por lo que se recomienda usar una versión moderna de Python compatible con esa línea.
- No hay un stack de Node.js o frontend independiente en este repositorio; la interfaz se sirve directamente desde Django con una plantilla HTML.

### Dependencias principales

Las dependencias reales declaradas en [requirements.txt](requirements.txt) son:

- Django 6.0.6
- pdfplumber
- pdfminer.six
- python-docx
- pillow
- lxml
- RapidFuzz
- whitenoise
- cryptography
- cffi
- pycparser
- pypdfium2
- sqlparse

### Base de datos

- En el archivo [app/app/settings.py](app/app/settings.py), la base de datos está configurada con `django.db.backends.dummy`.
- El proyecto incluye un archivo [app/db.sqlite3](app/db.sqlite3), pero la configuración actual no lo usa como base de datos activa.
- El flujo principal de la aplicación no depende de un modelo persistente; usa la sesión del navegador y los archivos cargados.

### Servicios externos

- No hay integración con correo, APIs externas, storage remoto ni servicios de terceros declarados en el código.
- Sí usa librerías locales para parsear PDFs y DOCX, pero no depende de un servidor externo para funcionar.

## 6. Estructura recomendada de ejecución en Windows con PowerShell

Estas instrucciones están basadas en los archivos reales del proyecto y son las más apropiadas para ejecutar la aplicación localmente.

1. Abrir PowerShell en la raíz del proyecto:

   ```powershell
   cd C:\PROYECTO\validacion_documentacion_contrato_HL
   ```

2. Crear un entorno virtual:

   ```powershell
   py -3 -m venv .venv
   ```

3. Activar el entorno virtual:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   Si PowerShell bloquea la activación, ejecutar antes:

   ```powershell
   Set-ExecutionPolicy -Scope Process Bypass
   ```

4. Actualizar pip e instalar dependencias:

   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

5. Definir la variable de entorno mínima requerida por la configuración actual:

   ```powershell
   $env:SECRET_KEY = "dev-secret-key"
   ```

6. Entrar al directorio del proyecto Django:

   ```powershell
   cd .\app
   ```

7. Ejecutar las migraciones y recolectar archivos estáticos:

   ```powershell
   python manage.py migrate
   python manage.py collectstatic --noinput
   ```

8. Levantar el servidor:

   ```powershell
   python manage.py runserver 0.0.0.0:8000
   ```

9. Abrir el navegador en:

   ```text
   http://127.0.0.1:8000/
   ```

## 7. Opción con script

El proyecto incluye [build_files.sh](build_files.sh), que automatiza parte del proceso de preparación del entorno.

Lo que hace paso a paso:

1. Ejecuta `python3 -m pip install -r requirements.txt` para instalar las dependencias del proyecto.
2. Cambia al directorio [app/](app/) porque allí está el proyecto Django.
3. Ejecuta `python3 manage.py collectstatic --noinput` para recolectar los archivos estáticos.
4. Ejecuta `python3 manage.py makemigrations` para generar migraciones si existieran cambios en modelos.
5. Ejecuta `python3 manage.py migrate` para aplicar migraciones.

Importante: este script está pensado para entornos Unix/Linux como Bash. En Windows, conviene usar los comandos equivalentes directamente en PowerShell, como se describió en la sección anterior.

## 8. Notas finales

- El proyecto está pensado como una aplicación web interna de validación documental, no como un sistema con autenticación de usuarios ni base de datos de negocio.
- La configuración actual en [app/app/settings.py](app/app/settings.py) tiene `DEBUG = True` y `ALLOWED_HOSTS = ['*']`, por lo que no es la configuración recomendada para producción.
- La variable `SECRET_KEY` se obtiene del entorno; si no se define, la configuración queda incompleta. Por eso es necesario asignarla al iniciar la app localmente.
- Para despliegue en Vercel, el proyecto incluye [vercel.json](vercel.json) y [api/index.py](api/index.py). Sin embargo, el proyecto no está preparado para un entorno de producción sin ajustar variables de entorno y la configuración de base de datos.
- La UI está implementada en una sola plantilla HTML y la lógica de negocio está en Python, lo que hace que el proyecto sea relativamente simple de entender y extender.
- No se observan servicios externos configurados como correo, storage en la nube o APIs de terceros en el código actual.
