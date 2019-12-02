Luego de realizar la identificación de las clases y definir sus responsabilidades y
características, se analizó la interrelación entre las distintas entidades del sistema y se procedió a diseñar el diagrama de clases (ver Figura). En esta fase se modificaron algunos aspectos de las clases para mejorar la calidad de la implementación en código.

Se agregó una variable auto numérica para que de esta forma, en caso de requerirse la creación de un nuevo administrador, el atributo _id_administrador_ incremente de forma automática y de esta forma otorgarle un valor único a cada una de las instancias de esta clase.

La clase Sistema sumó un método para agregar empresas.

Se establecieron relaciones de tipo agregación entre las clases Empresa y Sistema, Comentario y Página web (a través de lista de comentarios) y, por último, Categoría y Comentador.

Así mismo se añadieron relaciones de tipo composición de Página Web con Empresa y de comentador con sistema.

Cabe mencionar la relación Realiza entre comentario y comentador, la cual indica que un comentador puede hacer uno o más comentarios, pero un comentario puede ser realizado por un solo comentador. También existe otra relación y se trata de contiene entre Página Web y Comentador. Su finalidad es señalar que una Página Web puede tener muchos Comentadores y a su vez un Comentador puede serlo en varias Páginas Web.

Finalmente se decidió crear una relación “uno a uno” entre Administrador y Empresa.

![Diagrama de Clases - Sistema de Validación de Comentarios de Sitios Web](https://user-images.githubusercontent.com/48571141/69923701-a9312e80-1485-11ea-8101-c1bf314f50e1.png)