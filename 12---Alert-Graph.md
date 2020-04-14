
![](https://github.com/xavisan/Datadog/blob/master/Images/A01.GIF)

Este gráfico nos permitirá realizar la definición de un proceso de alertas, en el proceso de configuración en la consola de Datalog, observaremos los siguientes campos que deberemos de rellenar, tales como:

![](https://github.com/xavisan/Datadog/blob/master/Images/A02.GIF)

Seleccionando el teipo de alerta, el tipo de visualización “Timeseries o Toplist” así como posteriormente el nombre del gráfico.

La selección de la alerta aparecerá cuando la tengamos creada, tal y como se muestra, 

![](https://github.com/xavisan/Datadog/blob/master/Images/A03.GIF)

En el caso de código de Terraform será especificado de la siguiente forma:

``# widget     alert_graph_definition Graphic`

  `widget {`

    `alert_graph_definition {`

      `alert_id = "895605"`

      `# tipo de visualizacion Timeseries, Toplist`

      `viz_type = "timeseries"`

      `title = "System CPU user"`

      `time = {`

        `live_span = "1h"`

      `}`

    `}`

  `}`

``


Sobre el apartado de alert_id, es necesario crear una alerta, para asignar correctamente el ID que corresponde.
Las alertas están divididas en varios apartados, 

Monitors, Manage Monitor, Monitor Status, Check Summary, Notifications y Downtimes, así como los Service Level Objects.

**Nota importante:** Hay que tener en cuenta que las alertas no son exportables con JSON en un Dashboard.

El alert_ID esta especificado en la alerta que se crea, concretamente en el apartado de Properties de la alerta generada, tal y como se muestra:

![](https://github.com/xavisan/Datadog/blob/master/Images/A04.GIF)

En donde tenemos el nombre de Custom_Check, podemos observar el ID correspondiente a la alerta.

Nota: Hay que tener en cuenta que todas las generaciones de gráficos funcionan de la misma forma en Datadog.

