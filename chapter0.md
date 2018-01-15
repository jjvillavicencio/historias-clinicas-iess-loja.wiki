# Modelado de la base de datos

>1. [Home](HOME)
>2. [Tema](tema)
>3. [Objetivos](objetivo)
>4. [Marco Teórico](marco teorico)
>5. [Descripción del problema](descripcion)
>6. [Modelado de la base de datos](chapter1)
>  1. [Diseño Conceptual](#diseño-conceptual)
>  2. [Diseño Lógico](#diseño-lógico)
>  3. [Diseño Físico](#diseño-físico)
>  4. [Archivos](#archivos)
>  5. [Crear Base de Datos](#crear-base-de-datos)
>  6. [Importar estructura de Base de Datos](#importar-estructura-de-base-de-datos)
>  7. [Importar datos a la Base de Datos](#importar-datos-a-la-base-de-datos)
>7. [Construcción de la Aplicación](construccion)
>8. [Conclusiones](conclusiones)
>9. [Recomendaciones](recomendaciones)
>10. [Bibliografía](bibliografia)
>11. [Anexos](anexos)

## Datos

Los datos fueron proporcionados en un archivo **.csv**, estos datos se analizaron para generar la estructura de la base de datos a utilizar para la realización del proyecto, como resultado se obtuvo los siguientes diagramas:

### **Diseño Conceptual**

 [[Arriba](#modelado-de-la-base-de-datos)]

![](http://i.imgur.com/Z3NHLFC.png?1)

### **Diseño Lógico**

[[Arriba](#modelado-de-datos)]

![](http://i.imgur.com/6gA8g7n.png?1)

### **Diseño Físico**

[[Arriba](#modelado-de-datos)]

![](http://i.imgur.com/R3ACnS3.png?1)

### **Archivos**

[[Arriba](#modelado-de-datos)]

* **CSV**

  * Datos sin procesar ([link](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/HCL%202015%202.xls))
  * Tipos de seguro ([link](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/beneficio.csv))
  * Lista de parroquias ([link](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/parroquias.csv))
  * Lista de cantones ([link](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/canton.csv))
  * Lista de provincias ([link](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/provincia.csv))
  * Lista de paises ([link](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/pais.csv))
  * Contactos de emergencia ([link](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/contacto.csv))
  * Historias clinicas ([link](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/HISTORIA.csv))
  * Datos de los pacientes ([link](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/paciente.csv))

### **Crear Base de Datos**

[[Arriba](#modelado-de-la-base-de-datos)]

Crearemos la base de datos con la que vamos a trabajar el presente proyecto.

* Accedemos a PostgreSql con el superusuario

  `psql -Upostgres`

  nos solicitara la contraseña del superusuario.

* Creamos la base de datos con el nombre *`historias_clinicas_iess`*  y se la asignamos al usuario *`academias`*

  `CREATE DATABASE historias_clinicas_iess owner academias;`

### **Importar estructura de Base de Datos**

[[Arriba](#modelado-de-la-base-de-datos)]

Luego de haber modelado nuestra base de datos de acuerdo a los datos facilitados  por el IESS Loja, se genero un script *`.sql`*, con la estructura de la base de datos, se la puede descargar [aquí](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/HISTORIAS_CLINICAS_psql.sql).

* Nos conectamos a la base de datos *`historias_clinicas_iess`* con el usuario *`academias`*

  `psql -Uacademias historias_clinicas_iess`

* Ejecutamos el archivo *`.sql`* especificando la ubicación absoluta del archivo:

  `\i '/home/jgmasache/git/historia-clinica-iees-loja/Base de Datos/HISTORIAS_CLINICAS_psql.sql'`

### **Importar datos a la Base de Datos**

[[Arriba](#modelado-de-la-base-de-datos)]

Luego de haber realizado el tratamiento a los datos proporcionados, se genero archivos *`.csv`* con los datos que van a ir en cada tabla de la base de datos.

* Descargar archivos csv

  * Pais ([Descarga](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/pais.csv))
  * Provincia ([Descarga](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/provincia.csv))
  * Cantón ([Descarga](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/canton.csv))
  * Parroquia ([Descarga](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/parroquias.csv))
  * Tipo de Beneficiario ([Descarga](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/beneficio.csv))
  * Contacto ([Descarga](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/contacto.csv))
  * Paciente ([Descarga](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/paciente.csv))
  * Historia Clinica ([Descarga](https://git.taw.utpl.edu.ec/jgmasache/historia-clinica-iees-loja/blob/master/Base%20de%20Datos/HISTORIA.csv))

* Al importar los datos se lo debe realizar en el orden que se describe acontinuación:

  ```pgsql
  \COPY pais(pai_codigo,pai_nombre) FROM '/home/jjvillavicencio/git/historia-clinica-iees-loja/Base de Datos/pais.csv' DELIMITER ',' CSV HEADER;
  ```

  ```pgsql
  \COPY provincia(pro_codigo, pai_codigo, pro_nombre) FROM '/home/jjvillavicencio/git/historia-clinica-iees-loja/Base de Datos/provincia.csv'  DELIMITER ',' CSV HEADER;
  ```

  ```pgsql
  \COPY canton(can_codigo,pro_codigo,can_nombre) FROM '/home/jjvillavicencio/git/historia-clinica-iees-loja/Base de Datos/canton.csv'   DELIMITER ',' CSV HEADER;
  ```

  ```pgsql
  \COPY parroquia(par_codigo, can_codigo, par_nombre) FROM '/home/jjvillavicencio/git/historia-clinica-iees-loja/Base de Datos/parroquias.csv'    DELIMITER ',' CSV HEADER;
  ```

  ```pgsql
  \COPY tipo_beneficiario  FROM '/home/jjvillavicencio/git/historia-clinica-iees-loja/Base de Datos/beneficio.csv'    DELIMITER ',' CSV HEADER;
  ```

  ```pgsql
  \COPY contacto  FROM '/home/jjvillavicencio/git/historia-clinica-iees-loja/Base de Datos/contacto.csv'    DELIMITER ',' CSV HEADER;
  ```

  ```pgsql
  \COPY paciente  FROM '/home/jjvillavicencio/git/historia-clinica-iees-loja/Base de Datos/paciente.csv'   DELIMITER ',' CSV HEADER;
  ```

  ```pgsql
  \COPY historia_clinica  FROM '/home/jjvillavicencio/git/historia-clinica-iees-loja/Base de Datos/HISTORIA.csv'    DELIMITER ',' CSV HEADER;
  ```
[[Arriba](#modelado-de-la-base-de-datos)]
