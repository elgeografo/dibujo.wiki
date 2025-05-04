# 01 AutoCAD Civil 3D. Creación de superficies
## Creación de superficies a partir de curvas
### Asignación de alturas a las curvas
En AutoCAD tenemos cuatro tipos de líneas

* Linea
* Polilinea
* Polilinea 3D
* Feature Line

La característica de las curvas de nivel es que siempre tienen la misma altura, por lo que lo que nos interesa es la polilinea (PLINE), ya que queremos asignarle la altura a sus propiedades (la polilinea 3D nos permite, por ejemplo, asignarle una altura a cada vértice, cosa que no nos interesa)
Haciendo un click con el botón derecho del mouse accedemos a las propiedades de la polilinea donde podemos modificar el atributo Elevation.

<div align="center">
  <img src="https://github.com/user-attachments/assets/8c00ce96-a2c4-43e9-9f09-3b2b653e89e6" alt="Descripción de la imagen" height="200"">
  <p style="font-style: italic; color: gray; margin-top: 5px;">MOdificación de la altura de una polilinea</p>
</div>


Con esto, tal y como vemos en la imagen le damos alturas a todas las curvas de nivel


<div align="center">
  <img src="https://github.com/user-attachments/assets/8a06d698-73fa-4c74-8c79-b4970ceb5b22" alt="Descripción de la imagen" height="200"">
  <p style="font-style: italic; color: gray; margin-top: 5px;">Visualización en perspectiva de las polilineas</p>
</div>

### Creación de una superficie a partir de polilineas con alturas

Para crear la superficie usamos la caja de herramientas en la sección de prospector. En el item Surfaces hacemos un click con el botón derecho y le damos a Create Surface. Se nos abrirá un cuadro emergente. En el que editamos las siguientes propiedades:

* Type: TIN surface
* Surface layer: tal y como se muestra en la siguiente figura, hacemos un click sobre el icono de nueva creación (1) Nos aparece un emergente  (object layer) donde le damos a crear una nueva capa (2) y en el gestor de capas le damos a crear una nueva capa (3)

<div align="center">
  <img src="https://github.com/user-attachments/assets/668dadff-7c49-41f2-a403-f40d17b394dd" alt="Descripción de la imagen" height="200"">
  <p style="font-style: italic; color: gray; margin-top: 5px;">Creación de capa destino para la superficie</p>
</div>

Despues de esto se nos abrirá un cuadro emergente donde solo modificaremos la primera propiedad

* Layer name: AA-superficie-curvas
* El resto se deja por defecto tal y como aparece en la ficgura

<div align="center">
  <img src="https://github.com/user-attachments/assets/e49b4a16-4f5f-45a1-b1dd-8d958a28e2be" alt="Descripción de la imagen" height="200"">
  <p style="font-style: italic; color: gray; margin-top: 5px;">Modificación de la propiedad Layer Name</p>
</div>

Tenemos definida la superficie, pero todavía no tenemos asignaddos los datos (no la hemos construido). En la superficie creada nos vamos a Definition y dentro de Definition le damos a Contours (puesto que la fuente la vamos a crear desde las curvas de nivel). Añadimos u nuevo cotour data y nos aparecerá un nuevo cuadro en el que dejamos todas las opciones por defecto

<div align="center">
  <img src="https://github.com/user-attachments/assets/fa55cc8c-b1cd-4245-b66c-8e23734479bc" alt="Descripción de la imagen" height="200"">
  <p style="font-style: italic; color: gray; margin-top: 5px;">Añadiendo un nuevo contour data</p>
</div>

Nos pide seleccionar todo, lo seleccionamos y de damos a enter. Tendremos una vista similar a la siguiente:

 
<div align="center">
  <img src="https://github.com/user-attachments/assets/073ea410-5065-42dd-b44b-b9fe7a92472d" alt="Descripción de la imagen" height="200"">
  <p style="font-style: italic; color: gray; margin-top: 5px;">Vista en planta de la superficie generada</p>
</div>

Podemos hacer una previsualización en 3D de la planta seleccionando la planta. Haciendo click con el botón derecho del ratón aparecerá un cuadro de dialogo donde seleccionaremos la opción de Object Viewer. Nos aparecera un visualizador similar al siguiente

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/31d29a5a-d217-477d-9ffe-cde47947007e" alt="Imagen 1" height="200"><br>
        <span style="font-style: italic; color: gray;">Vista en planta de la superficie generada</span>
      </td>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/ec2b3546-1575-412e-936d-2a3d566befab" alt="Imagen 2" height="200"><br>
        <span style="font-style: italic; color: gray;">Vista en 3D de la superficie generada</span>
      </td>
    </tr>
  </table>
</div>

### Exageración de las alturas

Podemos querer ver las alturas con más realce. Bien sea por que nos piden una menor escala vertical a la hora de representar la guitarra o bien porque simplemente queremos ver mejor las diferencias. Para esto seleccionamos la superficie en la sección de prospector. hacemos un click con el botón derecho del mouse y seleccionamos "Edit Surface Style". Aparecerá un cuadro de diálogo donde nos iremos a la sección triangles. Dentro de "3D Geometry" en "Triangle Display Mode" seleccionamos la opción "Exaggerate Elevation" y en la sección "exxagerate Triangles by Scale Factor" metemos el factor de escala ( en este caso 5)

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/7ec3ddbd-27c4-4048-aad0-2c52d8b9aeda" alt="Imagen 1" height="200"><br>
        <span style="font-style: italic; color: gray;">Acceso a la edición del estilo de superficie</span>
      </td>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/4b4c80a7-21b0-466a-9f2d-16d6bce79195" alt="Imagen 2" height="200"><br>
        <span style="font-style: italic; color: gray;">Aumento del factor de escala</span>
      </td>
    </tr>
  </table>
</div>

En la siguiente figura se muestra la escala vertical natural y la escala vertical aumentada


<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/aa13ca51-5aac-47d2-9e3e-6a04741e49e2" alt="Imagen 2" height="200"><br>
        <span style="font-style: italic; color: gray;">Vista en Isométrica de la superficie SIN exageración vertical</span>
      </td>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/26f9dbff-9db8-41e7-9cb5-79a05bf0be34" alt="Imagen 2" height="200"><br>
        <span style="font-style: italic; color: gray;">Vista en Isométrica de la superficie CON exageración vertical</span>
      </td>
    </tr>
  </table>
</div>

### Modificación de la equidistancia.

Cuando creamos la superficie nos crea una equidistancia por defecto. En este caso nos ha creado una equidistancia de 2 metros y las líneas maestras con una equidistancia de 10 metros. Para cambiar la equidistancia al original (20/100). Sobre la superficie generada en la sección de prospector, haremos un click derecho y le daremos a la opción "Edit Surface Style". Dentro de la sección Contours desplegaremos la opción "Contour Intervals" y pondremos 20 en Minor Interval y 100 en Major Interval


<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/23e9d483-76a5-4cb2-ab94-f958b83bad6e" alt="Imagen 2" height="200"><br>
        <span style="font-style: italic; color: gray;">Equidistancias a 2 y 10 metros</span>
      </td>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/8a7a0c4c-77e6-4ecc-86eb-3a212b3a881d" alt="Imagen 2" height="200"><br>
        <span style="font-style: italic; color: gray;">Equidistancias a 20 y 100 metros</span>
      </td>
    </tr>
  </table>
</div>

## Creación de superficies a partir d un fichero DWG externo
Si tenemos un fichero dwg externo con polilineas. Podemos imoprtarlo por medio de la opción INSERT. Se abrirá un cuadro con cuatro secciones. Nos vamos a la sección de libraries y hacemos un click sobre el icono de importación


<div align="center">
  <img src="https://github.com/user-attachments/assets/77ecbf07-f91e-48f3-a77c-af6df848007e" alt="Descripción de la imagen" height="200"">
  <p style="font-style: italic; color: gray; margin-top: 5px;">Importación de curvas de nivel de fichero externo</p>
</div>

Es importante remarcar que ni no le damos a la opción Explode (ver los checkbox de options) habrá que hacerlo despues manualmente, ya que lo importará como un bloque.

## Creación de superficies a partir de un MDT
## Elaboración de la guitarra

