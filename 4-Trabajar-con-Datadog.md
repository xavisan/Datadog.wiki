Para verificar la funcionalidad de Datadog con Kubernetes, se ha procedido a crear un cluster de cubernetes, para de esta forma poder verificar el proceso de monitorización que elementos se pueden monitorizar así como las distintas opciones a nivel de Dashboard, para ello deberemos de crear un Cluster de Kubernetes, con al menos 2 worked groups, el código de como realizar esto, lo teneis en uno de mis repositorios.

Una vez que el Cluster esté creado, procederemos a la creación de una cuenta Trial.

El proceso de creación de una cuenta Trial de Datadog es realmente sencillo, para ello tendremos que saber en que Stack vamos a trabajar (EEUU o Europa(EU)), especificar nuestro eMail, Compañía a la cual pertenecemos, un password y un teléfono (no obligatorio), 

https://app.datadoghq.eu/signup/about

pulsando a continuación en el botón de "Sign up".

Recomendamos la lectura de este documento de Datadog publicdo en su Blog [Datadog - anuncia EKS](https://www.datadoghq.com/blog/announcing-eks/)

Amazon Elastic Container Service for Kubernetes (EKS), la última incorporación a la plataforma AWS, es un servicio de Kubernetes basado en la nube que proporciona funciones para la gestión y el mantenimiento automatizados de clústeres. Ya sea que esté migrando un clúster Kubernetes existente o implementando una nueva aplicación en Amazon EKS, Datadog puede ayudarlo a monitorear su infraestructura de contenedores y aplicaciones en tiempo real.

Posteriormente a todo ello, aparecerá una serie de opciones a seleccionar en cuanto a servicios, seleccionaremos los correspondientes a AWS, Docker y Kubernetes, una vez seleccionados, nos permitirá la instalación del Agente de Datadog en nuestro Cluster de Kubernetes, pero para ello será necesario seguir una serie de pasos.

