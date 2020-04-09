El proveedor de Terraform será configurado de la siguiente forma:


` provider "datadog" {`

   `api_key = "${var.datadog_api_key}"`

   `app_key = "${var.datadog_app_key}"`

   `api_url = "${var.datadog_host}"`

 `}`


En el fichero correspondiente a terraforms.tfvars, especificaremos las correspondientes credenciales a utilizar, 


` datadog_api_key = "8991c980f893744xxxxxc8810e4226a"`

 `datadog_app_key = "f9ac1ec8966ca5c4cxxxxxx3e7ef5ac3b4xxxxx"`

 `datadog_host = "https://api.datadoghq.eu"`


En el fichero variables.tf especificaremos la definición de las variabñes especificadas en el provider anteriormente mencionado:


` variable "datadog_api_key" {`

   `type = "string"`

 `}`

 `variable "datadog_app_key" {`

   `type ="string"`

 `}`

 `variable "datadog_host" {`

   `type = "string"`

 `}`
