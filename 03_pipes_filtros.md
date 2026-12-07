Existen 3 descriptores estandar cada uno representado por un numero:

stdin (input representado por el 0): todo lo que escribe un usuario y es lo que entra
stdout(output representado por el 1): todo lo que responde el sistema
stderr(error representado por el 2): las lineas de error que pueden salir

al usar el ">" se sobrescribe el archivo, pero al usar ">>" se agrega una nueva linea al final del archivo

al usar 2> /dev/null los errores no salen en consola y se van directamente a dev/null que es una especie de "agujero negro" de linux

al usar un pipe(|) el sistema lo usa como una tuberia que conecta dos procesos, por ejemplo cat /etc/passwd | grep "/bin/bash" lo que hara primero es ver la el archivo pero no lo muestra directamente en pantalla sino que pasa al siguiente proceso que es filtrar usando el grep para encontrar a los usuarios, esto no guarda memorias temporales.

con tee podemos guardar en archivos por ejemplo siguiendo lo mismo de antes cat /etc/passwd | grep "/bin/bash" | tee archivo.txt podemos guardar los usuarios encontrados en el grep en un archivo

