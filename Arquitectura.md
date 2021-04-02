# Arquitectura

La plataforma se estructura del siguiente modo:

![](imgs/arch.png)

- 1.- Un broker MQTT realiza la función de _listener_ de los datos que llegan por parte de los dispoositivos _IOT_ a través de _Internet_,
      es decir un gateway publica la información a un topic MQTT.
  
- 2.- A este topic se subscriben los distintos servicios que ofrece la plataforma. Actualmente son los siguientes.
      El __visor de mapas__ y un __indexador de ElasticSearch__
  
### Visor de mapas

El visor de mapas cuenta con los siguientes elementos:

- 1.- Un programa que se subscribe al topic donde publican los dispositivos. Este programa
      valida el mensaje que llega y lo añade a un fichero json que realiza una 
      función de buffer.
      
    Este programa también procesa la información que le llega y la publica en distintos topics que son consumidos por el cliente web. Esta información consiste en la traducción a polyline de las coordenadas gps, los valores de payload de la última traza que ha llegado de cada dispositivo y el tiempo que ha pasado desde la última vez vio a uno de estos dispositivos.

- 2.- El siguiente componente es una pequeña API REST escrita en python que actua de backend del cliente web.

- 3.- El 3 elemento es el servidor web escrito en react que muestra la información que le llega a través de mqtt o que consulta al backend rest.

### Indexador de Elastic

Se trata de un programa que se subscribe al topic principal e indexa la información el ElasticSearch 
para que esta sea explotada por Kibana.