
![](https://github.com/xavisan/Datadog/blob/master/Images/B01.GIF)

Alert value nos permitirá ver un número que nos permitirá disponer de una alerta de forma más simple y directa, este necesita poder utilizar una alerta previamente configurada.

![](https://github.com/xavisan/Datadog/blob/master/Images/B02.GIF)

Pulsaremos en Done para tenerlo disponible en el Dashboard,

![](https://github.com/xavisan/Datadog/blob/master/Images/B03.GIF)

El código de Terraform para este Dashboard, está especificado de la siguiente forma:

`# widget      alert_value_definition`

  `widget {`

    `alert_value_definition {`

      `alert_id = "895605"`

      `precision = 3`

      `unit = "b"`

      `text_align = "center"`

      `title = "Widget Title"`

    `}`

  `}`


El alert_ID esta especificado en la alerta que se crea, concretamente en el apartado de Properties de la alerta generada.
El apartado de unit corresponde en consola a Units, disponiendo de varios valores a poder manejar: 

![](https://github.com/xavisan/Datadog/blob/master/Images/B04.GIF)

La funcionalidad de precision, equivale a la opción de Show, número de decimales:

![](https://github.com/xavisan/Datadog/blob/master/Images/B05.GIF)
