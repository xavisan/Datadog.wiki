Creación de un Dashboard con Terraform

Para la creación de un Dashboard con Terraform en nuestro caso usaremos una plataforma muy sencilla, nos basaremos básicamente en la monitorización de disponibilidad de servicios.


![](https://github.com/xavisan/Datadog/raw/master/Images/C04.gif)


Terraform, dispone de un template en su documentación para poder configurar cada uno de los componentes específicos con terraform, aunque más o menos se puede deducir a que corresponde cada elemento, no está lo suficientemente claro, para ello utilizaremos el primero de los templates que se facilitan en este link:  


https://www.terraform.io/docs/providers/datadog/r/dashboard.html


una vez copiado el código en nuestro editor, seleccionaremos que módulos o gráficos utilizaremos para nuestro Dashboard, hay que recordar que es necesario saber previamente que gráficos utilizaremos con que valores, y en que posición será visualizado el gráfico, esa posición estaré establecida por el orden en que se establezca en el código de terraform ya que en caso contrario el código que podamos escribir será de poca utilidad.  


