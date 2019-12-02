En la primera etapa de trabajo se identificaron las clases tomando en consideración los requerimientos del sistema. En esta fase inicial se definieron las siguientes clases:
*  **Sistema:** Contiene listados de comentadores y de empresas. Se
encarga de modificar el tipo de comentador (neutral, pesimista u
optimista), registrar nuevos comentadores y por último realizar el
cálculo del porcentaje de comentarios positivos y negativos que tiene la
empresa.
* **Administrador:** se compone de un atributo de tipo entero
Id_administrador y dos métodos: uno para agregar comentador y otro
para activar o desactivar comentarios.
* **Empresa:** contiene tres atributos de tipo string: nombre, rubro y
razón social. Además posee una lista con las redes sociales que
pertenecen a la empresa, incluye la página web y al administrador de la
misma.
Sus métodos son el que permite calcular el porcentaje de comentarios
positivos y negativos en un intervalo de tiempo determinado y también
otro que añade administrador.
* **Página Web:** se compone de un campo booleano y los listados
de comentarios y comentadores. Uno de sus métodos muestra el listado
de redes sociales de la empresa en casa de que un comentario sea
positivo, otro se encarga de obtener la lista de comentarios, el tercero
determina la validez de un comentario y el restante añade un
comentario válido al listado correspondiente cuando sea validado.
* **Comentario:** contiene un string para almacenar el contenido del
comentario, un entero que guarde la puntuación dada por el usuario, la
fecha en la que se creó el comentario y otro atributo booleano que
indica si ha sido validado o no.
Las funciones de esta clase son las de mostrar la información del
comentario; obtener el puntaje; determinar si un comentario es positivo
o negativo en base al puntaje otorgado; obtener la fecha en la que se
realizó y calcular el peso del comentario, esto último considerando el
tipo del comentador.
* **Comentador:** posee tres campos de tipo string para guardar
datos geográficos de los comentadores (ciudad, provincia y país), otro
más del mismo tipo para almacenar su teléfono y dos de tipo entero que
tienen la cantidad de mensajes positivos y negativos de cada
comentador. También cuenta con un atributo correspondiente a su
Categoría.
Sus métodos tiene las siguientes tareas: cambiar el tipo de comentador
basándose en su porcentaje de comentarios positivos o negativos;
mostrar la información del comentador; por último incrementar el valor
de positivos y negativos en los campos que registran esa información,
según corresponda.
* **Categoría:** clase abstracta que contiene el método para calcular
el “peso” de los comentarios según el tipo de comentador y si el
comentario es positivo y negativo. De ella se derivan 3 subclases:
Neutral, Optimista y Pesimista.