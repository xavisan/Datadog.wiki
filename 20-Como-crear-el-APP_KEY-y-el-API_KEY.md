El proceso de Creación del APP_KEY y del API_KEY es realmente simple, para ello es necesario acceder en consola en la configuración correspondiente a la API, localizado en Integrations del menú de consola de Datadog,

![](https://github.com/xavisan/Datadog/blob/master/Images/API01.GIF)

Una vez hemos accedido a esta opción podremos observar 4 posibles opciones,

![](https://github.com/xavisan/Datadog/blob/master/Images/API02.GIF) 

De estas 4 opciones, utilizaremos la correspondiente a API Keys y la correspondiente a Application Keys, 

El la parte correspondiente a API Keys, podremos crear nuestra Key la cual será necesaria para establecer conexión desde el código terraform a Datagog, el proceso es simple, escribimos el nombre de la API Key, pulsamos en “Create API Key” y nos creará la correspondiente Clave,

![](https://github.com/xavisan/Datadog/blob/master/Images/API03.GIF)
 
Posteriormente esta aparecerá en nuestro listado de Claves, pulsando sobre la barra “lila” podremos visualizar su contenido.

El proceso de creación de una Application Key (APP_KEY) es idéntica que en la ade API Keys, para ello seleccionaremos en Application Keys, especificaremos el nombre y pulsaremos en “Create Application Key”,

![](https://github.com/xavisan/Datadog/blob/master/Images/API04.GIF) 

Estas claves serán las que posteriormente especificaremos en el fichero de terraform, terraform.tfvars, tal y como se muestra:

_**datadog_api_key="xxxxxxxxxx"**_

_**datadog_app_key="xxxxxxxxxx"**_

_**datadog_host="http://api.datadoghq.eu"**_

