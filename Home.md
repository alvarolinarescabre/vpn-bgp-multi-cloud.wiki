# VPN Multi Cloud con protocolo dinámico BGP

### Descripción
En está guía se describe cómo paso a paso se configurará una conexión VPN con el protocolo dinámico BGP entre las nubes públicas AWS, Azure y Google Cloud.

El protocolo de [BGP](https://es.wikipedia.org/wiki/Border_Gateway_Protocol#:~:text=En%20telecomunicaciones%2C%20el%20protocolo%20de,de%20encaminamiento%20entre%20sistemas%20aut%C3%B3nomos.) es el protocolo utilizado entre ISP para la comunicación de Internet y es el utilizado para la configuración de rutas dinámicas por medio de conexión de VPN entre AWS, Azure y Google Cloud. Se encuentra en la capa 4 del modelo TCP/IP.

### Diagrama
El diagrama que vamos a utilizar para la conexión entre las nubes públicas se muestra a continuación:

![Diagrama](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/0.png)

Podemos ver en el diagrama qué tenemos las subredes privadas utilizando direccionamiento de [RFC 1918](https://es.wikipedia.org/wiki/Red_privada) (**GCP: 10.0.0.0/8**, **AWS: 172.31.0.0/16** y **Azure: 192.168.0.0/24**) y así no hacer overlapping entre los proveedores de nube pública.

Además de tener diferenciado los ASN (**GCP: 65000**, **AWS: 65001** y **Azure: 65002**) de cada proveedor. Cómo también el direccionamiento [Link-Local](https://es.wikipedia.org/wiki/Direcci%C3%B3n_de_Enlace-Local) o también conocido como [APIPA](https://es.wikipedia.org/wiki/Automatic_Private_Internet_Protocol_Addressing#:~:text=Al%20no%20detectar%20la%20presencia,por%20la%20norma%20RFC%203330) (**GCP: 169.254.21.2/30 -> Azure: 169.254.21.1/30** y **AWS: 169.254.20.1/30 -> GCP: 169.254.20.2/30**) para la comunicación de las sesiones BGP.





