<div align="center">

# 🍳 Cocina con Nosotros

### Backend para una plataforma comunitaria de recetas

[![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.1-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Compatible-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

**Aplicación backend para publicar, consultar, valorar y moderar recetas de cocina.**

</div>

---

## Descripción

Cocina con Nosotros es un proyecto desarrollado con Django para gestionar una comunidad de recetas. Los usuarios pueden crear cuentas, publicar preparaciones, comentar y valorar contenido. El sistema contempla roles de usuario y moderador para organizar las publicaciones.

## Funcionalidades documentadas

<table width="100%">
<tr>
<td width="50%" valign="top">

### 👤 Usuarios
- Registro e inicio de sesión.
- Autenticación con Google mediante `django-allauth`.
- Validación de contraseñas.
- Bloqueo ante intentos fallidos mediante `django-axes`.

</td>
<td width="50%" valign="top">

### 🍲 Recetas y comunidad
- Publicación de recetas con imágenes e ingredientes.
- Clasificación por categorías.
- Comentarios y valoraciones.
- Moderación de publicaciones y usuarios.

</td>
</tr>
</table>

### Protección de la aplicación

El proyecto incorpora mecanismos de protección CSRF, validación de contraseñas, control de acceso a recursos y auditoría de acciones mediante dependencias de Django.

Estas medidas forman parte de la implementación documentada; deben revisarse y configurarse adecuadamente antes de utilizar la aplicación en un entorno público.

## Tecnologías

- **Python**
- **Django 5.1**
- **django-allauth:** autenticación OAuth.
- **django-axes:** control de intentos de acceso.
- **django-auditlog:** registro de actividad.
- **PostgreSQL:** configuración de base de datos descrita en esta guía.
- **Pillow:** procesamiento de imágenes.

La lista completa y las versiones se encuentran en `requirements.txt`.

## 🚀 Instalación

### Requisitos previos

- Python 3.10 o superior.
- pip.
- PostgreSQL configurado.
- Git.

### 1. Clonar el repositorio

~~~bash
git clone https://github.com/KevPatterson/Cocina-Con-Nosotros.git
cd Cocina-Con-Nosotros
~~~

### 2. Crear y activar un entorno virtual

~~~bash
python -m venv .venv
~~~

**Windows PowerShell:**

~~~powershell
.venv\Scripts\Activate.ps1
~~~

**Linux / macOS:**

~~~bash
source .venv/bin/activate
~~~

### 3. Instalar dependencias

~~~bash
python -m pip install --upgrade pip
pip install -r requirements.txt
~~~

### 4. Configurar la base de datos

Crea una base de datos para el proyecto:

~~~sql
CREATE DATABASE cocina_con_nosotros;
~~~

Configura la conexión en los ajustes de Django (`settings.py`) utilizando las credenciales de tu entorno. No guardes contraseñas reales en archivos versionados.

### 5. Aplicar migraciones

~~~bash
python manage.py makemigrations
python manage.py migrate
~~~

### 6. Crear tu propio administrador

~~~bash
python manage.py createsuperuser
~~~

Define un usuario y una contraseña únicos para tu entorno. No utilices credenciales de demostración ni reutilices contraseñas publicadas en documentación.

### 7. Iniciar el servidor

~~~bash
python manage.py runserver
~~~

Accede a `http://127.0.0.1:8000/`.

## Comandos útiles

~~~bash
python manage.py check       # Comprobaciones de configuración
python manage.py showmigrations
python manage.py migrate     # Aplicar migraciones pendientes
python manage.py runserver   # Servidor local de desarrollo
~~~

## Seguridad y despliegue

- Configura `DEBUG = False` en despliegues públicos.
- Utiliza una `SECRET_KEY` propia y mantenla fuera del repositorio.
- Configura `ALLOWED_HOSTS`, HTTPS y cookies seguras según el entorno.
- Mantén las dependencias actualizadas.
- No expongas credenciales administrativas, tokens OAuth ni datos de usuarios.
- Revisa permisos de acceso y archivos subidos antes de desplegar.

La configuración de desarrollo no debe trasladarse sin revisión a producción.

## Licencia y autoría

Consulta los archivos del repositorio para conocer las condiciones de uso y las contribuciones originales.

---

<div align="center">

Desarrollado por **[Kevin Reinaldo Patterson Forján](https://github.com/KevPatterson)** y colaboradores.

[Repositorio](https://github.com/KevPatterson/Cocina-Con-Nosotros)

</div>
