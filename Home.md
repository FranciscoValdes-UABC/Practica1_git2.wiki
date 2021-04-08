# Práctica 1
## Crear un repositorio

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/239f132138b2d3ff678ba2d045520c68ec11082a/1.png)

Primero se necesita ingresar al perfil de GitHub, e ingresar en el apartado de repositorios y crear uno nuevo en el botón de Nuevo.

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/239f132138b2d3ff678ba2d045520c68ec11082a/2.png)

Una ves hecho el paso anterior se necesita darle un nombre, una descripción, si es que se desea que el repositorio sea de dominio público o privado (en este caso público) y para finalizar agregar el README.md.

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/239f132138b2d3ff678ba2d045520c68ec11082a/3.png)

Cuando se cree el repositorio se dará clic en el botón code, posteriormente seleccionar HTTPS y copiar la dirección del repositorio.

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/239f132138b2d3ff678ba2d045520c68ec11082a/4.png)

Copiar la dirección nos servirá para realizar un clon local en nuestro equipo desde la terminal preferida, en este caso se utilizó git bash.
Utilizando el comando git clone seguido de la dirección se creará el clon en la carpeta en donde se encuentra especificado.

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/c21cec13436a54c6c53764312e1ddf24039fdb75/5.png)

En este pasó se realiza el comando cd para entrar a la carpeta del repositorio, automáticamente git bash reconoce que es un repositorio y nos indica en el final de la línea en que rama estamos. Como paso siguiente utilizamos el comando "git status" para verificar si todo se encuentra correcto.
Entonces creamos un archivo de texto llamado "hello-world.txt" en donde escribimos una línea de texto, posteriormente ejecutamos nuevamente el comando "git status" y se observa que nos menciona que el archivo creado falta agregarlo.

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/c21cec13436a54c6c53764312e1ddf24039fdb75/6.png)

Se utiliza el comando "git add" seguido del nombre del archivo que deseamos agregar, en este caso hello-world.txt. Si verificamos con "git status" se nos informa que se a agregado, sin embargo falta comentarlo, para comentarlo se utiliza el comando "git commit -m" seguido de un mensaje que señale lo que se realizó entre comillas. Una vez realizado en comentario se necesita hacer un push.

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/c21cec13436a54c6c53764312e1ddf24039fdb75/7.png)

Como se observa en la imagen anterior se logró realizar un push, lo que significa que en el navegador podremos observar que el archivo se subió correctamente.

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/c21cec13436a54c6c53764312e1ddf24039fdb75/8.png)

En la imagen anterior se creó un archivo llamado "info.md" en donde se escribió un texto y se sincronizará con los archivos locales mediante el comando "git pull".

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/c21cec13436a54c6c53764312e1ddf24039fdb75/9.png)

Como se muestra primero se ejecuta el comando ls en donde se muestra que el archivo creado anteriormente no se encuentra creado, entonces se utiliza el comando "git pull" y se muestra nuevamente con ls que despues de ejecutar el pull se encuentra el archivo en conjunto con el texto escrito.

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/c21cec13436a54c6c53764312e1ddf24039fdb75/10.png)

Con el comando "git branch" se muestran todas las ramas creadas en el repositorio, como no hemos creado ninguna solo se muestra la principal llamada "main" por defecto, en donde se encuentra el proyecto en sí. Si deseamos agregar una rama nueva para editar el código necesario se utiliza el comando "git checkout -b" seguido del nombre que se le desea poner a la nueva rama. Si en este paso ejecutamos nuevamente branch nos muestra que ahora existen dos ramas con sus respectivos nombres.
De igual manera en como creamos la rama, para intercambiar entre ramas se utiliza "git checkout" seguido del nombre de la rama a la que se desea cambiar.

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/c21cec13436a54c6c53764312e1ddf24039fdb75/11.png)

Al momento de editar el archivo "README.md" dentro de la rama feature y guardarla solo se guarda en esta rama, sin afectar a la rama principal.

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/c21cec13436a54c6c53764312e1ddf24039fdb75/12.png)

Como se observa en las imágenes anteriores, donde en una se encuentra el texto editado y en la otra el texto original.

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/c21cec13436a54c6c53764312e1ddf24039fdb75/13.png)

Para realizar la union de las dos ramas se utiliza el comando "git push -–set-upstream origin" seguido de feature ya que así se llama la rama que queremos unir, despues se utiliza "git diff feature" para verificar las diferencias entre lo Local y lo que se encuentra en Web.

![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/c21cec13436a54c6c53764312e1ddf24039fdb75/14.png)
![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/c21cec13436a54c6c53764312e1ddf24039fdb75/15.png)
![](https://github.com/FranciscoValdes-UABC/Practica1_git2/blob/c21cec13436a54c6c53764312e1ddf24039fdb75/16.png)

En las imagenes se aprecia como es que se realiza el merge desde la página web, teniendo aquí el verificador si es que existe algun conflicto. Este no es el caso por lo tanto nos permite realizar el merge de manera exitosa.
