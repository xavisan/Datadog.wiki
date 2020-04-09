A nivel de monitorización deberemos tener en cuenta los siguientes aspectos, podemos utilizar dos tipos de Dashboards, uno más centrado en la localización de problemas, y otro más centrado en el cumplimiento de KPIs o SLAs de servicio, permitiendo el agregar este último información adicional de interés como bloques de agrupación de información.


Sobre ScreenBoards tenemos un interesante video en: https://vimeo.com/68172585


### Conclusiones


Datadog en este primer inicio, si nunca se ha utilizado y aún leyendo la información no es muy claro, induce a confusión y es necesario disponer de una cuenta operativa para poder crear cualquier tipo de entorno, es decir, todos los agentes son necesarios que estén instalados con anterioridad a empezar cualquier tipo de configuración en el entorno, esto es importante tenerlo en cuenta, ya que en caso contrario no será posible generar ningún tipo de configuración específica en la plataforma.


Datadog es una herramienta sencilla, se parece mucho a Grafana y a otras herramientas del mercado en cuanto a la forma de creación de Dashboards como sería el caso de Zabbix, con el mismo procedimiento en la instalación de agentes. Terraform no dispone de soporte para Zabbix, se aconseja revisar la lista de providers de Terraform para seleccionar adecuadamente cualquier tipo de herramienta https://www.terraform.io/docs/providers/index.html


Es importante antes de empezar a realizar cualquier tipo de despliegue, tener claro que es necesario monitorizar, elementos, alarmas, accesos, dashboard o dashboards a crear y todo aquello que sea necesario, sería un error crear cualquier tipo de código con Terraform sin tener clarificados antes de empezar que es necesario visualizar, incluido todo el proceso de notificaciones (como, cuando, dónde y a quien), y en el caso de gestión de logs, una muy clara definición de que es necesario extraer de cada log y como tratarlo adecuadamente.

