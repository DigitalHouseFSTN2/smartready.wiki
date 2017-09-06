**Definir variable de entorno en PHP**

Queremos definir una variable de entorno en PHP, a la que poder acceder en cualquier momento desde la aplicación, y que la podamos definir en un archivo de configuración, pudiendo cambiar su valor según el entorno en el cual ejecutamos la aplicación, sin necesidad de hacer cambios en el código.

Definir variable en .conf
Editamos httpd.conf, añadiendo el include hacia un nuevo fichero de configuración que crearemos, donde haremos las definiciones de variables que queramos, y que llamaremos datasource.conf.
Añadimos lo siguiente a httpd.conf (normalmente hay un apartado de Includes en httpd.conf, no está de más mantener el orden y hacerlo allí…):

Include datasource.conf

En la misma carpeta donde tenemos a httpd.conf,(o en carpeta que se haya definido dentro del archivo), creamos el nuevo archivo de configuración propio, al que llamamos datasource.conf, con las definiciones de variables que queramos, en nuestro caso, este será el contenido:

  SetEnv DATA_SOURCE "DBAS" 
   ( O "JSON" de acuerdo al tipo de almacenamiento de datos que se requiera )

Esto será todo, ahora desde nuestra aplicación podremos acceder al valor de la   
variable DATA_SOURCE, y obtener su resultado, de la siguiente forma:

  $data_source = getenv("DATA_SOURCE");

Ej. dentro de archivo httpd.conf existente en C:\xampp\apache\conf se debera agregar la siguientes lineas :

###  # Variable de entorno para seteo de Base de Datos o Json
###  Include conf/extra/datasource.conf

Importante >  Reiniciar al servidor PHP para que los cambios tengan efecto
