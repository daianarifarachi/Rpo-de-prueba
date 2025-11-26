## Abrir terminal: cmd + j 

## Crear un repositorio local de GIT, porque hasta el momento estan sin seguimiento (git no sabe que existe)

        git init 

(con esto: inicializamos el repositorio local, crea la carpeta .git y tocar ENTER) - Esto se hace por cada proyecto, por cada trabajo. Que se ponga verde significa que estos archivos empiezan a ser alcanzados por git y nos aparece una U, PERO NO TIENE SEGUIMIENTO. La U significa Untracker, aun no sabe ni que existe, para pasarlo a la  

## Staging area (area de preparacion) Es para dar seguimiento a nuestros archivos: (Asi git sabe que existe):

        git add . (para darle seguimiento a todos los archivos)
        git add index.html (para que tenga seguimiento por carpeta)

## Para pasar a la Working area (acá git versiona y pasa a ser un archivo trabajable):

        git commit -m 'mi primera version de git o lo que quiera poner'

## Si hago cambios tengo que volver a guardar pero despues de mucho tiempo, no es necesario hacerlo a cada ratito y eso se hace con:
        git add . 
        git commit -m 'escribir que fue lo que modifiqué'
    
## Nos registramos en GitHub ✅

## Para crear un nuevo repositorio:
https://github.com/new 

ponerle nombre , siempre en vez de espacios ponerle: -
dejar todo igual y continuar
copiar los ultimos 3 que me aparecen que son: 
git branch -M main
## Renombran la rama principal de master a main 
        git branch -M main
        git remote add origin https://github.com/daianarifarachi/Rpo-de-prueba.git
        git push -u origin main

Acá explicamos para que sirven: 

## Añadimos un origen remoto(adonde vamos a subir nuestro codigo)
git remote add origin https://github.com/daianarifarachi/Rpo-de-prueba.git

## Enviar el ultimo commit a la rama principal (el ultimo cambio que hayamos hecho)
git push -u origin main

Git es Local --------------- github es el servicio de repositorio en la nube (para poder compartir) parecido al google drive del codigo
Git funciona como un arbol. 
El tronco principal es importante pq tiene la version original de tu proyecto

## Una vez ya creado el repo y quieran subir un cambio:

git add .
git commit -m 'lo que sea'
git push
_______________

## Comando para ver el estado del git que es lo que tenes que hacer:

git status 