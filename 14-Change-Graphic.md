![](https://github.com/xavisan/Datadog/blob/master/Images/D01.GIF)

Change, es un tipo de gráfico algo más complejo que los gráficos sencillos o más simples, ya que dispone de multitud de opciones de interés a tener en cuenta de cara a la definición o a las equivalencias correspondientes para el diseño de un Dashboard adecuado.

![](https://github.com/xavisan/Datadog/blob/master/Images/D02.GIF)

Este gráfico permite una inyección en configuración de código JSON, así como la generación de código para su compartición.
Entre sus opciones, permite seleccionar el tipo de visualización, tal y como podemos observar:

![](https://github.com/xavisan/Datadog/blob/master/Images/D03.GIF)

Este podremos ir visualizándolo según el tipo de gráfico que seleccionemos y que pueda adaptarse mejor a nuestras necesidades,

En la parte correspondiente a Edit, podremos especificar que métricas deseamos monitorizar,

![](https://github.com/xavisan/Datadog/blob/master/Images/D04.GIF)

`# widget      change_definition Graphic`

  `widget {`

    `change_definition {`

      `request {`

        `q = "avg:system.load.1{env:staging} by {account}"`

        `change_type = "absolute"`

        `compare_to = "week_before"`

        `increase_good = true`

        `order_by = "name"`

        `order_dir = "desc"`

        `show_present = true`

      `}`

      `title = "Widget Title"`

      `time = {`

        `live_span = "1h"`

      `}`

    `}`

  `}`


