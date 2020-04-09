Cuando se termina de realizar todas las configuraciones Datadog muestra algo muy interesante , en el apartado de New Stuff, observaremos a la derecha que podremos realizar la instalación de un módulo en concreto correspondiente a Dashboards, pre-configurados que realmente pueden sernos muy útiles como guía, en este sentido instalaremos el correspondiente a Docker y al de Kubernetes.

En la instalación del módulo de Kubernetes, pulsaremos en “Kubernetes – Overview” para saber además que funcionalidades nos aporta, pulsando en “Install”. 

Esto mostrará una dialog de instalación con tres pestañas, "Overview", "Configuration" y "Metrics".

Seleccionaremos “Configuration”, en este caso será necesario instalar y habilitar las Metricas de estado de Kubernetes (Kubernetes State Metrics), https://docs.datadoghq.com/integrations/kubernetes/#kubernetes-state-metrics para ello será necesario aplicar lo siguiente:

> _init_config:_
> _instances:_
>   _# The kubernetes check retrieves metrics from cadvisor running under kubelet._
>   _# By default we will assume we're running under docker and will use the address_
>   _# of the default router to reach the cadvisor api._
>   _#_
>   _# To override, e.g. in the case of a standalone cadvisor instance, use the following:_
>   _#_
>   _# host: localhost_
>   _# port: 4194_
>   _# method: http_
>  _- port: 4194_

>   _# use_histogram controls whether we send detailed metrics, i.e. one per container._
>   _# When false, we send detailed metrics corresponding to individual containers, tagging by container id_
>   _# to keep them unique._
>   _# When true, we aggregate data based on container image._
>   _#_
>    _use_histogram: True_
>   _#_
>   _# Kubelet checks_
>   _# enable_kubelet_checks: true_
>   _# kubelet_port: 10255_
>   _#_
>   _# We can define a whitelist of patterns that permit publishing raw metrics._
>   _# enabled_rates:_
>   _#   - cpu.*_
>   _#   - network.*_
>   _#_
>   _# enabled_gauges:_
>   _#   - filesystem.*_
>   _#_
>   _# Custom tags that should be applied to kubernetes metrics_
>   _# tags:_
>   _#   - optional_tag1_
>   _#   - optional_tag2_


En la tab de "Metrics", podremos observar todas las méticas que serán aportadas para poder monitorizar, métricas realmente muy interesantes para monitorizar los distintos elementos de Kubernetes.

Pulsaremos “Install” y aplicará el componente en el apartado de Dashboards.


