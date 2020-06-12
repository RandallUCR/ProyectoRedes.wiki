Wiki Proyecto Redes.

El trabajo fue elabora utilizando las librerías IO y NET de Java, con estas se implementaron un ServerSocket y Sockets que serán los clientes.
En este caso el ip que se utiliza es el "localhost" ya que se esta trabajando sobre una misma red, el servidor posee un hilo el cual acepta los clientes que ingresen, al ingresa un cliente se le envían los archivos de su carpeta, si no tiene carpeta se le crea una de inmediato.

Para el cliente, al iniciarse el Socket se conecta al servidor con la ip "localhost"  en el puerto del servidor correcto, si el puerto no es el correcto se le indicará al usuario. El cliente tendrá la capacidad de enviar archivos al servidor y los archivos propios de ese cliente se le mostraran en una lista.

Para utilizar el programa, debemos iniciar el FTPServer primero, al correrlo, en la parte debemos insertar el numero de puerto sobre el cual se desea abrir, debemos estar seguro que ningún otra aplicación este utilizando este puerto, una vez iniciado nos mostrará los usuarios conectados y podremos registrar usuarios, si un usuario no esta registrado no se puede conectar como cliente.

Por parte del servidor, al iniciarlo, en la parte superior debemos indicar nuestro nombre de usuario, contraseña y puerto donde esta el servidor al que deseamos conectar, en caso de algún dato erróneo se le indicará al usuario, una vez logueados podemos subir archivos mediante un file chooser que se desplegará a la hora de subir el archivo, a su vez, cada archivo que subamos podremos observarlo en una lista localizada a la izquierda de la pantalla.
