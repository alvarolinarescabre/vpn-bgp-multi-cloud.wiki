# VPN Multi Cloud con protocolo dinámico BGP

### Descripción
En está guía se describe cómo paso a paso se configurará una conexión VPN con el protocolo dinámico BGP entre las nubes públicas AWS, Azure y Google Cloud.

El protocolo de [BGP](https://es.wikipedia.org/wiki/Border_Gateway_Protocol#:~:text=En%20telecomunicaciones%2C%20el%20protocolo%20de,de%20encaminamiento%20entre%20sistemas%20aut%C3%B3nomos.) es el protocolo utilizado entre ISP para la comunicación de Internet y es el utilizado para la configuración de rutas dinámicas por medio de conexión de VPN entre AWS, Azure y Google Cloud. Se encuentra en la capa 4 del modelo TCP/IP.


### Diagrama
El diagrama que vamos a utilizar para la conexión entre las nubes públicas se muestra a continuación:

![Diagrama](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/0.png)

Podemos ver en el diagrama qué tenemos las subredes privadas utilizando direccionamiento de [RFC 1918](https://es.wikipedia.org/wiki/Red_privada) (**GCP: 10.0.0.0/8**, **AWS: 172.31.0.0/16** y **Azure: 192.168.0.0/24**) y así no hacer overlapping entre los proveedores de nube pública.

Además de tener diferenciado los ASN (**GCP: 65000**, **AWS: 65001** y **Azure: 65002**) de cada proveedor. Cómo también el direccionamiento [Link-Local](https://es.wikipedia.org/wiki/Direcci%C3%B3n_de_Enlace-Local) o también conocido como [APIPA](https://es.wikipedia.org/wiki/Automatic_Private_Internet_Protocol_Addressing#:~:text=Al%20no%20detectar%20la%20presencia,por%20la%20norma%20RFC%203330) (**GCP: 169.254.21.2/30 -> Azure: 169.254.21.1/30** y **AWS: 169.254.20.1/30 -> GCP: 169.254.20.2/30**) para la comunicación de las sesiones BGP.


## Configuración de la VPN con BGP

### Primer paso
Comenzamos con Azure ya que la creación del Virtual Network Gateways tarda aproximadamente en crearse entre unos 15 a 20 minutos.

Una vez en [la consola de Azure](portal.azure.com) vamos a **hacer clic en el ícono de _Virtual Network Gateways_** para comenzar la configuración, el mismo lo podemos localizar en la barra de búsqueda de Azure, ubicada en el medio de arriba:

![Búsqueda del Virtual Network Gateway](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/1.png)

Una vez allí hacemos clic en el botón de **Create Virtual Network Gateway**, nos solicitará lo siguiente:

* Name
* Virtual Network
* Public IP address name
* Configure BGP

Lo primero es colocar un nombre, yo lo llamé **azure-virtual-network-gateway-chamo**, después tenemos que crear la Virtual Network y para ello hacemos clic en la opción de **Create Virtual Network** que **_está debajo donde configuraríamos el Virtual Network_**.

Esto abrirá una sección a la derecha del navegador donde rellenaremos lo siguiente:

* Name
* Resource Group
* Address Range
* Subnet name y Address range

Cómo nombre yo lo llamé **my-private-virtual-network** y aprovecho para crear el **Resource Group** y así poder agrupar todos los recursos que utilizaremos, lo llamé **chamo-vpn-resource-group**, esto haciendo clic en la opción de **Create New** _**ubicado debajo del nombre**_ del **Resource Group**.

Vamos a eliminar el **Address Space** que esta por defecto (**10.0.0.0/16**) ya que este **_entraría en conflicto con el de GCP_**, para ello damos clic en el **ícono de la papelera a la derecha extrema** y creamos el rango correspondiente para Azure **192.168.0.0/16** según se muestra en el diagrama.

![Cómo debe quedar la configuración del Virtual Network Gateways](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/2.png)

Ahora creamos nuestra subred en la sección de abajo llamada **my-private-subnet-0** y como **Address Range** colocamos **192.168.0.0/24** y hacemos clic en el botón de **OK**.

A continuación crearemos la IP pública que va a utilizar nuestro **Virtual Network Gateways**, para ello solamente colocamos el nombre, yo lo llamé **my-public-ip-address-vpn**

Luego hacemos clic en la opción de **Enabled** de **Configure BGP** y nos mostrará dos opciones a rellenar:

* Autonomous system number (ASN)
* Custom Azure APIPA BGP IP address

Para las cuales colocaremos la información mostrada en el diagrama, **Autonomous system number (ASN): 65002** y **Custom Azure APIPA BGP IP address: 169.254.21.1**, aquí cabe destacar que Azure solamente permite como utilizar cómo direccionamiento APIPA las subredes 169.254.21.* y 169.254.22.*, fuero de esos rangos no funcionará.

La configuración final sería parecida a la siguiente:


Ahora hacemos clic en el botón de **Review + Create**, esto nos mostrará el resumen de lo configurado y para su creación hacemos clic en el botón de **Create**.

Como ya hemos comentados este proceso tardará entre 15 a 20 minutos aproximadamente. Cuando este terminado el proceso podemos hacer clic en el botón de **Go to Resources**.

Del **Virtual Network Gateways** creado, vamos a copiar y reservar la IP pública del mismo ya que la necesitaremos mas adelante, se ubica en  **Public IP address** ubicado a la derecha de la sección de **Essentials**. En mi caso es la **52.143.184.191 (my-public-ip-address-vpn)**:

![Dirección IP pública del Virtual Network Gateways](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/3.png)

### Segundo paso
Vamos ahora a trabajar con Google Cloud y para ello lo primero que vamos hacer en crear la VPC y subnet necesaria como lo tenemos en el diagrama.

Hacemos clic en el menú y vamos a: **NETWORKING -> VPC Network -> VPC Networks** y hacemos clic en el botón de **CREATE VPC NETWORK**.

![Botón de CREATE VPC NETWORK](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/5.png)

Allí debemos rellenar las siguientes opciones:

* Name
* New subnet -> Name
* New subnet -> Region
* New subnet -> IP address range

Debería quedar parecido a la siguiente imagen:

![Configuración de VPC en GCP](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/5.png)

Vamos a crear una regla de firewall que permita la conexión de SSH y el protocolo ICMP en la VPC creada, para ello vamos a **NETWORKING -> VPC Network -> Firewall** y hacemos clic en **CREATE FIREWALL RULE**

![Botón de CREATE FIREWALL RULE](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/6.png)