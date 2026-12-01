# WebGarden – Backend

Backend del sistema web educativo WebGarden, desarrollado con Django y Django REST Framework. Proporciona los servicios necesarios para gestionar la información de los usuarios, las plantas registradas, los contenidos educativos y el progreso de las actividades interactivas.

## Características principales

- **Gestión de usuarios:** registro y administración de cuentas.
- **Autenticación JWT:** validación de credenciales y autorización de solicitudes mediante tokens.
- **Gestión de plantas:** almacenamiento y consulta de información sobre las plantas registradas por los usuarios.
- **Contenidos educativos:** administración de mensajes, aprendizajes y recursos relacionados con el cuidado de plantas.
- **Progreso del juego:** almacenamiento de la experiencia y los avances obtenidos por los usuarios.
- **Captura de carbono:** procesamiento y almacenamiento de información relacionada con las estimaciones de captura de carbono.
- **Consultas de información:** integración de funcionalidades para obtener información educativa sobre especies vegetales.

## Tecnologías utilizadas

- Python: lenguaje de programación.
- Django: framework para el desarrollo del backend.
- Django REST Framework: construcción de servicios web REST.
- JWT: autenticación mediante tokens.
- Turso: base de datos SQLite distribuida utilizada en el entorno de despliegue.
- SQLite: base de datos utilizada como alternativa en el entorno local.
- Brevo: servicio utilizado para el envío de correos electrónicos en la implementación de verificación de cuentas, si se mantiene habilitado.

## Requisitos previos

Para ejecutar el proyecto se necesita:

- Python 3.
- pip.
- Git.
- Acceso a la base de datos correspondiente al entorno de ejecución.

## Instalación

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/ivanfc7/webgarden-backend.git
   ```

2. Acceder al directorio del proyecto:

   ```bash
   cd webgarden-backend
   ```

3. Instalar las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

## Configuración

El proyecto requiere configurar las variables de entorno correspondientes a la ejecución del servidor y la conexión con los servicios externos.

Entre los parámetros que pueden ser necesarios se encuentran:

- Clave secreta de Django.
- Modo de depuración.
- Hosts permitidos.
- Configuración de conexión con Turso.
- Credenciales de servicios externos, cuando corresponda.
- Configuración de CORS para permitir solicitudes desde el frontend.

Las credenciales y claves privadas deben mantenerse fuera del repositorio.

## Base de datos

El sistema contempla dos alternativas de almacenamiento:

- **SQLite:** utilizada como base de datos local cuando no se configura la conexión externa.
- **Turso:** utilizada para la persistencia de información en el entorno desplegado.

La base de datos almacena información relacionada con:

- Usuarios.
- Plantas registradas.
- Progreso de las actividades educativas.
- Mensajes del juego.
- Aprendizajes desbloqueados.
- Aportes ambientales.

### Configuración de variables de entorno
Creación del archivo .env

1. Ubicarse en el directorio principal del backend, donde se encuentra el archivo manage.py.
2. Crear un archivo denominado .env
3. Abrir el archivo y agregar las variables de entorno requeridas por el proyecto.

Ejemplo de configuración

El contenido del archivo .env tendrá una estructura similar a la siguiente:

```txt
BREVO_API_KEY=
BREVO_SENDER_EMAIL=
BREVO_SENDER_NAME=Mi Jardin
TURSO_URL_DATABASE=
TURSO_API_KEY=
```
## Migraciones

Aplicar las migraciones para preparar la estructura de la base de datos:

```bash
python manage.py migrate
```

Para crear nuevas migraciones después de modificar los modelos:

```bash
python manage.py makemigrations
python manage.py migrate
```

## Ejecución

Iniciar el servidor de desarrollo:

```bash
python manage.py runserver
```

Por defecto, Django ejecutará el servidor local en:

```text
http://127.0.0.1:8000/
```

## Estructura del proyecto

La estructura general puede representarse de la siguiente manera:

```text
webgarden-backend/
├── manage.py
├── requirements.txt
├── media/
├── backend/
│   ├── settings.py
│   ├── urls.py
│   └── ...
├── sistemaWeb/
│   ├── migrations/
│   ├── models/
│   ├── resources/
│   └── vjews/
│   └── serializer.py
└── README.md
```

## API REST

El backend expone servicios REST que permiten al frontend interactuar con la información del sistema.

Entre las operaciones principales se encuentran:

- Registro e inicio de sesión.
- Consulta y administración de plantas.
- Recuperación de información educativa.
- Gestión de aprendizajes y mensajes del juego.
- Consulta y actualización del progreso de los usuarios.
- Registro y consulta de información ambiental.

Las rutas específicas se encuentran definidas en los archivos de configuración de URLs de Django.

## Autenticación y seguridad

El sistema utiliza JSON Web Tokens (JWT) para gestionar la autenticación.

El acceso a los recursos protegidos requiere enviar el token de acceso mediante la cabecera HTTP:

```http
Authorization: Bearer TOKEN_DE_ACCESO
```

La configuración de autenticación también contempla mecanismos de renovación de tokens.

## Despliegue

El backend está preparado para su despliegue en render.

## Autor

Proyecto desarrollado como parte de un trabajo de titulación de Ingeniería de Sistemas.

**Título del proyecto:** Sistema web con recursos educativos para el cuidado de plantas y árboles del hogar.