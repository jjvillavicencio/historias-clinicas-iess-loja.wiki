# Construcción de la Aplicación
>1. [Home](HOME)
>2. [Tema](tema)
>3. [Objetivos](objetivo)
>4. [Marco Teórico](marco teorico)
>5. [Descripción del problema](descripcion)
>6. [Modelado de la base de datos](chapter0)
>7. [Construcción de la Aplicación](construccion)
>  1. [Entorno Django](#entorno-django)
>     1. [Instalación de librerías.](#instalación-de-librerias)
>     2. [Configurar proyecto.](#configurar-proyecto)
>     3. [Configurar PostgreSql](#configurar-postgresql)
>  2. [Templates Django](#template-django)
>     1. [Ajustes generales.](#ajustes-generales)
>     2. [Añadir Bootstrap.](#añadir-bootstrap)
>     3. [Añadir página home](#añadir-página-home)
>8. [Conclusiones](conclusiones)
>9. [Recomendaciones](recomendaciones)
>10. [Bibliografía](bibliografia)
>11. [Anexos](anexos)

Django es un framework de desarrollo web de código abierto, escrito en Python, que respeta el patrón de diseño conocido como Modelo–vista–controlador.

## **Instalación de librerias**

[[Arriba](#construcción-de-la-aplicación)]

* Instalación Python:

  `sudo apt-get update`

  `sudo apt-get install python-dev`

  `sudo apt-get install python-setuptools`

* Instalar gestor de paquetes:

  `sudo easy_install pip`

* Instalar gestor de entornos virtuales

  `sudo pip install virtualenv`

* Instalar librerias para PostgreSql

  `sudo apt-get install postgresql-server-dev-9.5`

  `sudo apt-get install postgresql postgresql-contrib`

## **Configurar proyecto**

[[Arriba](#construcción-de-la-aplicación)]

* Crear una carpeta para el proyecto (*`HistoriasClinicasProject`*)

  `mkdir HistoriasClinicasProject`

* Ingresamos a la carpeta

  `cd HistoriasClinicasProject`

* Creamos un entorno virtual (*`historias`*)

  `virtualenv historias`

* Iniciamos el entorno virtual

  `source historias/bin/activate`

* Instalamos Django 1.8

  `pip install Django==1.8`

* Crear proyecto en Django (*`HistoriasClinicas`*)

  `historias/bin/django-admin.py startproject HistoriasClinicas`

* Ingresamos a la carpeta del proyecto Django (*`HistoriasClinicas`*)

  `cd HistoriasClinicas/`

* Instalar conectores para PostgreSql

  `pip install  psycopg2`

## **Configurar PostgreSql**

* Editamos el archivo *`settings.py`* que se encuentra en la carpeta *`HistoriasClinicas`*

  ```py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'historias_clinicas_iess',
        'USER': 'academias',
        'PASS': 'academias',
    }
}
  ```

* Migrar Base de Datos

  `python manage.py migrate`

* Crear super usuario

  `python manage.py createsuperuser`

* Instalar shell interactivo Python

  `pip install ipython`

* Obtener modelo de la Base de Datos

  `python manage.py inspectdb > mimodelo.py`

* Cerar aplicación *`HistoriasClinicasApp`*

  `python manage.py startapp HistoriasClinicasApp`

* Copiar modelo del archivo *`mimodelo.py`* al archivo *`models.py`*

* Añadir app *`HistoriasClinicasApp`* en el archivo *`settings.py`*

  ```py
  INSTALLED_APPS = (
     'django.contrib.admin',
     'django.contrib.auth',
     'django.contrib.contenttypes',
     'django.contrib.sessions',
     'django.contrib.messages',
     'django.contrib.staticfiles',
     'HistoriasClinicasApp',
  )
  ```

* Hacer una migracion

  `python manage.py makemigrations HistoriasClinicasApp`

  `python manage.py migrate`

* Compiar los siguientes modelos en el archivo *`admin.py`* :

  ```py
  from HistoriasClinicasApp.models import *
  # Register your models here.
  admin.site.register(Pais)
  admin.site.register(Provincia)
  admin.site.register(Canton)
  admin.site.register(Parroquia)
  admin.site.register(TipoBeneficiario)
  admin.site.register(Contacto)
  admin.site.register(Paciente)
  admin.site.register(HistoriaClinica)
  ```
* Iniciamos el servidor para probar nuestro proyecto:

  `phon manage.py runserver`


## **Templates**

Se va a configurar el uso de archivos html como templates para la presentación de
los datos de nuestro proyecto en Django, la ventaja que nos facilitara el uso
de templates será que no tendremos que repetir cierta estructura de la pagina
que se repetirá varias veces.

**Nota:** Vamos a trabajar en el directorio *`HistoriasClinicasProject/HistoriasClinicas/`*

## **Ajustes generales**

[[Arriba](#construcción-de-la-aplicación)]

* Creamos una carpeta *`templates`* dentro de la carpeta *`HistoriasClinicasApp`*:

  ```sh
   mkdir HistoriasClinicas/templates
  ```

* Configurar la carpeta templates en el archivo *`HistoriasClinicas/settings.py`*

   Modificamo el campo *`'DIRS':[]`*

   ```py
   TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [os.path.join(os.path.dirname(__file__),'templates'),],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
  ]
   ```

## **Añadir Bootstrap**

[[Arriba](#construcción-de-la-aplicación)]

* Creamos una carpeta de nombre *`static`* :

  ```sh
  mkdir static
  ```

* Añadimos al final del archivo *`HistoriasClinicas/settings.py`* :

  ```py
  STATICFILES_DIRS=(
    os.path.join(BASE_DIR, 'static/'),
  )
  ```

* Descargamos Bootstrap de su [página](http://getbootstrap.com) y lo descomprimimos en la carpeta *`/static`*

## **Añadir página home**

[[Arriba](#construcción-de-la-aplicación)]

* Creamos archivo *`index.html`* en la carpeta *`HistoriasClinicasApp/templates`*, el contenido del archivo lo encontramos [aquí](#)

* Crear vista, en el archivo *`/HistoriasClinicasApp/views.py`* importamos lo siguiente:

  ```py
  from django.shortcuts import render, render_to_response, RequestContext
  ```

* En el mismo archivo definimos la vista para el index de la siguiente forma:

  ```py
  def index_view(request):
    return render_to_response('index.html', context=RequestContext(request))
  ```

* Enlazamos las urls de la aplicación,en el archivo *`/HistoriasClinicas/urls.py`* en a sentencia *`urlpatterns = []`* añadimos:

  ```py
  url(r'^', include('HistoriasClinicasApp.urls')),
  ```

* En la carpeta *`/HistoriasClinicasApp`* creamos un archivo llamado *`urls.py`*

* En el archivo creado añadimos lo siguiente:

  ```py
  from django.conf.urls import patterns, url

  urlpatterns = patterns('HistoriasClinicasApp.views',
  )
  ```

* En el mismo archivo en la sentencia *`urlpatterns = patterns('HistoriasClinicasApp.views',)`* añadir lo siguiente:

  ```py
  url(r'^$', 'index_view', name='index'),
  ```

* Iniciamos el servidor para probar nuestro proyecto:

  `python manage.py runserver`

* Abrimos la aplicación en el navegador

  `http://127.0.0.1:8000/`

[[Arriba](#construcción-de-la-aplicación)]