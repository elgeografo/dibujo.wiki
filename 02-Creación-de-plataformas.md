### Datos iniciales
Partimos de una superficie y una polilinea que representa la explanación cuya cota está a 836 metros

<div align="center">
  <img src="https://github.com/user-attachments/assets/86960fe2-b9e2-4884-8ce2-d70855589e8f" alt="Descripción de la imagen" height="200"">
  <p style="font-style: italic; color: gray; margin-top: 5px;">Explanación con cota de 836 metros</p>
</div>

### Transformación de la polilinea que define la expalanación a un feature line

Es necesario tranformar la explanación a un feature line. Para esto en la barra de menú de Home, hacemos unclick sobre Feature Line y seleccionamos Create Feature Line From Objects. Seleccionamos la entidad, hacemos intro y nos parecerá un cuadro con el titulo "Create Feature Line" en el que dejamos todo por defecto.


<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/e1847043-62f2-489e-9c41-5410182c421e" alt="Imagen 1" height="200"><br>
        <span style="font-style: italic; color: gray;">Selección de la entidad para convertir en feature line</span>
      </td>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/565ccb69-a3e2-4787-b55c-113955fd782f" alt="Imagen 2" height="200"><br>
        <span style="font-style: italic; color: gray;">parametrización de la feature (todo por defecto)</span>
      </td>
    </tr>
  </table>
</div>


### Creación del grupo grading

Lo pr1mero que tendremos que hacer es crea un nuevo elemento grading. Para esto nos vamos a la cinta de Home desplegamos la opción de grading i hacemos un click sobre Grading Creation Tools. Aparecerá un desplegable rectangular donde hacemos un click en el primer icono (ver recuadro rejo de la segunda figura). Para crear un grading group. Aparecerá el cuadro Create Gading Group. y editamos las siguientes propiedades

* Name: le damos nombre al grading (Explanacion1)
* Seleccionamos Automatic Surface Creation y le damos un estilo de superficie.
* Seleccionamos Volume Base surface y elegimos la superficie (en nuestro ejemplo SuperficiesCurvas) 


<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/13d2adb8-35b7-4834-b7d4-2106b8e64cbb" alt="Imagen 1" height="200"><br>
        <span style="font-style: italic; color: gray;">Creación de un grading</span>
      </td>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/24cd1ebe-dfef-4adf-b24d-ef66db885e42" alt="Imagen 2" height="200"><br>
        <span style="font-style: italic; color: gray;">parametrización del Grading</span>
      </td>
    </tr>
  </table>
</div>

En la barra de herramientas del grading aparecerá ya el grupo


<div align="center">
  <img src="https://github.com/user-attachments/assets/73562ad4-1e26-4615-89b2-9b1f931d7b28" alt="Descripción de la imagen" height="50"">
  <p style="font-style: italic; color: gray; margin-top: 5px;">Creación del grupo Explanacion1</p>
</div>

En la misma barra seleccionamos el procedimiento que será Grade to surface. Una vez sleecionado le daremos al icono (recuadro rojo) para la creación de grading



