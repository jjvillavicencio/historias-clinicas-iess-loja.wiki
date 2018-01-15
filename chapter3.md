# Templates Django

> Indice
> 1. [Home](HOME)
> 2. [Modelado de Datos](chapter0)
> 3. [Base de Datos](chapter1)
> 4. [Entorno Django](chapter2)
> 5. [Templates Django](#templates-django)
>  1. [Ajustes generales.](#ajustes-generales)
>  2. [Añadir Bootstrap.](#añadir-bootstrap)
>  3. [Añadir página home](#añadir-página-home)

## **Templates**

Se va comfigurar el uso de archivos html como templates para la presentacion de
los datos de nuestro proyecto en Django, la ventaja que nos facilitara el uso
de templates será que no tendremos que repetir cieta estructura de la pagina
que se repetirá varias veces.

**Nota:** Vamos a trbajar en el directorio *`HistoriasClinicasProject/HistoriasClinicas/`*

## **Ajustes generales**

[[Arriba](#templates-django)]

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

[[Arriba](#templates-django)]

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

[[Arriba](#templates-django)]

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
