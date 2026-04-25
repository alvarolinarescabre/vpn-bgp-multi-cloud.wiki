# VPN Multi Cloud con protocolo dinámico BGP

### Descripción
En está guía se describe cómo paso a paso se configurará una conexión VPN con el protocolo dinámico BGP entre las nubes públicas AWS, Azure y Google Cloud.

El protocolo de [BGP](https://es.wikipedia.org/wiki/Border_Gateway_Protocol#:~:text=En%20telecomunicaciones%2C%20el%20protocolo%20de,de%20encaminamiento%20entre%20sistemas%20aut%C3%B3nomos.) es el protocolo utilizado entre ISP para la comunicación de Internet y es el utilizado para la configuración de rutas dinámicas por medio de conexión de VPN entre AWS, Azure y Google Cloud. Se encuentra en la capa 4 del modelo TCP/IP.


### Diagrama
El diagrama que vamos a utilizar para la conexión entre las nubes públicas se muestra a continuación:

![Diagrama](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/0.png)

Podemos ver en el diagrama qué tenemos las subredes privadas utilizando direccionamiento de [RFC 1918](https://es.wikipedia.org/wiki/Red_privada) (**AWS: 172.31.0.0/16**, **GCP: 10.0.0.0/8** y **Azure: 192.168.0.0/24**) y así no hacer overlapping entre los proveedores de nube pública.

Además de tener diferenciado los ASN (**AWS: 65000**, **GCP: 65001** y **Azure: 65002**) de cada proveedor. Cómo también el direccionamiento [Link-Local](https://es.wikipedia.org/wiki/Direcci%C3%B3n_de_Enlace-Local) o también conocido como [APIPA](https://es.wikipedia.org/wiki/Automatic_Private_Internet_Protocol_Addressing#:~:text=Al%20no%20detectar%20la%20presencia,por%20la%20norma%20RFC%203330) (**Azure -> AWS: 169.254.21.\* y 169.254.22.\* | GCP -> AWS: 169.254.23.\* y 169.254.24.\***) para la comunicación de las sesiones BGP.


## Configuración de la VPN con BGP

### Primer paso
Comenzamos con Azure ya que la creación del Virtual Network Gateways tarda en crearse apróximadamente unos 45 minutos.

Una vez en [la consola de Azure](https://portal.azure.com) vamos a **hacer clic en el ícono de _Virtual Network Gateways_** para comenzar la configuración, el mismo lo podemos localizar en la barra de búsqueda de Azure, ubicada en el medio de arriba:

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

Ahora creamos nuestra subred en la sección de abajo llamada **my-private-subnet-0** y cómo **Address Range** colocamos **192.168.0.0/24** y hacemos clic en el botón de **OK**.

A continuación crearemos la IP pública que va a utilizar nuestro **Virtual Network Gateways**, para ello solamente colocamos el nombre, yo lo llamé **my-public-ip-address-vpn-00 para la primera IP y my-public-ip-address-vpn-01 para la segunda IP.**

Luego hacemos clic en la opción de **Enabled** de **Configure BGP** y nos mostrará dos opciones a rellenar:

* Autonomous system number (ASN)
* Custom Azure APIPA BGP IP address

Para las cuales colocaremos la información mostrada en el diagrama, **Autonomous system number (ASN): 65002** y **Custom Azure APIPA BGP IP address: 169.254.21.2**, aquí cabe destacar que Azure solamente permite como utilizar cómo direccionamiento APIPA las subredes 169.254.21.* y 169.254.22.*, fuero de esos rangos no funcionará.

La configuración final sería parecida a la siguiente:

![Cómo debe quedar la configuración del Virtual Network Gateways](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/2.png)

Ahora hacemos clic en el botón de **Review + Create**, esto nos mostrará el resumen de lo configurado y para su creación hacemos clic en el botón de **Create**.

Como ya hemos comentados este proceso tardará 45 minutos aproximadamente. Cuando este terminado el proceso podemos hacer clic en el botón de **Go to Resources**.

Del **Virtual Network Gateways** creado, vamos a copiar y reservar la IP pública del mismo ya que la necesitaremos mas adelante, se ubica en  **Public IP address** ubicado en **Virtual Network Gateway -> Settings -> Properties** a la derecha tendremos **First public IP address y Second public IP address**. En mi caso son las **172.189.32.252 (my-public-ip-address-vpn-00) y 20.19.23.171 (my-public-ip-address-vpn-01)**:

![Dirección IP pública del Virtual Network Gateways](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/3.png)

### Segundo paso
Ahora vamos a VPC en AWS para crear lo siguiente:

* Customer Gateways
* Virtual Private Gateways
* Site-to-Site VPN Connections

Lo primero es crear el **Customer Gateways** de Azure (azure-00), lo hacemos en **VPC -> Customer Gateways** y allí hacemos clic en el botón de **Create Customer Gateway** y colocamos lo siguiente:

![Configuración del Customer Gateway 1](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/4-a.png)

Luego repetimos el mismo paso para la segunda IP pública:

![Configuración del Customer Gateway 2](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/4-b.png)

Y después hacemos clic en el botón de **Create Customer Gateway**.

Ahora vamos a **VPC -> Virtual Private Gateways** y hacemos clic en el botón de **Create Virtual Private Gateways**, Colocamos cómo nombre en el **Name tag** **_aws_** y hacemos clic en la opción de **Custom ASN** y colocamos el ASN de AWS **65000** y damos clic en el botón de **Create Virtual Private Gateway**.

![Configuración del Virtual Private Gateways](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/5.png)

Luego de este paso tenemos que asociar el **Virtual Private Gateways** anteriormente creado con la **VPC** de AWS, para ello seleccionamos el **Virtual Private Gateways** y hacemos clic en el botón de **Actions** y seleccionamos **Attach to VPC**.

![Asociar Virtual Private Gateways a la VPC](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/6.png)

Una vez allí seleccionamos la VPC correspondiente y hacemos clic en el botón de **Attach to VPC**.

Vamos a configurar la conexión, para ello vamos a **VPC -> Site-to-Site VPN Connections** y hacemos clic en el botón de **Create VPN Connection**, debemos rellenar lo siguiente:

* Name tag
* Virtual Private Gateway
* Customer Gateway ID

Debería configurarse parecido a lo siguiente:

![Configuración del Virtual Private Gateway-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/7-a.png)

En **Tunnel Options** debemos rellenar lo siguiente:

* Inside IPv4 CIDR for Tunnel 1
* Pre-Shared Key for Tunnel 1
* Inside IPv4 CIDR for Tunnel 2
* Pre-Shared Key for Tunnel 2

**NOTA IMPORTANTE:** Yo coloqué esa Pre-Shared Key de ejemplo para facilitar la demostración **PERO es SUPER IMPORTANTE colocar una key suficientemente fuerte** que no sea fácil de adivinar y además almacenarla en un lugar seguro para cualquier consulta a futuro, también es recomendado tener una key por cada túnel.

Debería configurarse parecido a lo siguiente:

![Configuración del túnel entre AWS y Azure-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/7-b.png)

![Configuración del túnel entre AWS y Azure-01](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/7-c.png)

Y hacemos clic en el botón de **Create VPN Connection** en cada paso.

**NOTA:** En AWS el APIPA **SIEMPRE** se asigna la primera dirección de la subnet y esto **NO** se puede modificar, por ejemplo para el caso de nuestra configuración y tomando la subnet **169.254.21.0/30** tiene lo siguiente:

* IP Network -> 169.254.21.0
* IP AWS -> 169.254.21.1
* IP Azure -> 169.254.21.2
* IP Broadcast -> 169.254.21.3

Podemos revisar el estatus del túnel en la pestaña de **Tunnel Details**, se observa que aún **NO** esta arriba el túnel:

![Detalle del túnel creado-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/9.png)

Ahora copiamos y reservamos la dirección de **Outside IP Address** que es nuestra dirección IP pública del túnel de AWS y la necesitaremos para configurar el primer túnel desde Azure.

**NOTA IMPORTANTE**: Hay que crear una segunda **VPN Connections** (azure-01) para el segundo túnel, repitiendo los pasos anteriores, _pero_ seleccionando la segunda IP pública (azure-01) y las segundas APIPAs.

![Configuración del túnel entre AWS y Azure-02](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/9-a.png)

![Configuración del túnel entre AWS y Azure-03](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/9-b.png)

![Detalle del túnel creado-01](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/9-c.png)

El último paso de configuración en AWS es activar la propagación de rutas dinámicas de BGP en nuestra tabla de enrutamiento, para ello vamos a **VPC -> Route Tables**, luego seleccionamos tabla de enrutamiento y hacemos clic en la pestaña de **Route Propagation** para después hacer clic en el botón de **Edit Route Propagation** y seleccionamos la opción de **Enable** y damos clic en el botón de **Save**.

![Configuración de la propagación del rutas BGP en AWS](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/9-d.png)

### Tercer paso
Regresamos a Azure para configurar dos cosas:

* Local Network Gateways
* Connections

Para el **Local Network Gateways** debemos ir a la barra de búsqueda de Azure una vez escrito la frase hacer clic en la opción:

![Resultado de búsqueda de Local Network Gateways](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/10.png)

Nos mostrará el botón de **Create Local Network Gateways** en el cual haremos clic.

El **Local Network Gateways** nos solicitará lo siguiente:

* Name
* IP address (Dirección IP de AWS)
* Configure BGP settings (Qué debemos hacer clic)
* Autonomous system number (ASN)
* BGP peer IP address
* Resource Group

Debería quedar configurado parecido a lo siguiente:

![Configuración del Local Network Gateways-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/11-a.png)

![Configuración del Local Network Gateways-01](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/11-b.png)

_**Repetir estos pasos por cada IP pública de AWS y cada APIPA que nos falta, en total son cuatro (4) Local Network Gateway:**_

* aws-00
* aws-01
* aws-02
* aws-03

**NOTA:** Recordemos que en AWS podemos obtener la dirección pública necesaria en **Outside IP Address** en **VPC -> Site-to-Site VPN Connections -> Tunnel Details**.

Ahora vamos a configurar los **túneles entre Azure y AWS**, para ello vamos al **Virtual Gateway Networks** y hacemos clic en **Connections** y después hacemos clic en la opción **+Add** ubicado en la parte superior.

Nos solicitará lo siguiente:

* Name
* Connection Type
* Local Network Gateways (Qué debemos hacer clic para seleccionar lo anteriormente creado)
* Shared Key (PSK)
* Enable BGP

Dónde debemos seleccionar en **Connection Type** la opción de **Site-to-Site (IPSec)**, la configuración debería quedar parecida a la siguiente:

![Configuración del túnel entre Azure y AWS-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/12-a.png)

Luego hacemos clic en el botón de **Settings**, y allí rellenamos la información del **Shared Key (PSK)** y del **BGP**:

![Configuración del túnel entre Azure y AWS-01](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/12-b.png)

Y para finalizar hacemos clic en el botón de **Create**:

![Configuración del túnel entre Azure y AWS-02](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/12-c.png)

**NOTA**: Repetir estos pasos para cada conexión entre **Azure** y **AWS**.

Para verificar que efectivamente el túnel está arriba en Azure lo vemos en **Virtual Gateway Networks -> Connections -> Essentials -> Status**:

![Estatus de la conexión del túnel en Azure](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/13.png)

Para ver las rutas aprendidas por BGP entre Azure y AWS lo hacemos en **Virtual Network Gateways -> BGP peers**, podemos observar que esta la ruta de AWS 172.31.0.0/16:

![Rutas aprendida de AWS por medio de BGP](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/14.png)

Regresando a la consola de AWS podemos ver que en el **Tunnel Details** que el túnel esta arriba y que ha aprendido una ruta por medio de BGP:

 ![Detalle del túnel con Azure](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/15.png)

Para ver la ruta de Azure en AWS aprendida por BGP vamos a **VPC -> Route Tables** seleccionamos la tabla de rutas a visualizar y vamos a la pestaña de **Routes** y allí veremos la ruta aprendida de Azure (192.168.0.0/16):

![Ruta aprendida de Azure en AWS](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/16.png)

### Cuarto paso
Vamos ahora a trabajar con Google Cloud y para ello lo primero que vamos hacer en crear la VPC y subnet necesaria como lo tenemos en el diagrama.

Hacemos clic en el menú y vamos a: **Network Connectivity -> VPN** y hacemos clic en el botón de **Create VPN Connection**.

![Botón de Create VPN Connection](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/17.png)

Allí debemos rellenar las siguientes opciones:

* VPN Gateway Name
* Network
* Region
* VPN Gateway IP Version
* VPN Gateway IP Stack Type

Debería quedar parecido a la siguiente imagen:

![Configuración de VPC en GCP-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/18.png)

Ahora, en el próximo paso veremos las dos (2) IPs públicas del **VPN Gateway de GCP**:

![Configuración de VPC en GCP-01](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/19.png)

_**IMPORTANTE: AHORA VAMOS A AWS Para crear los Customer Gateways  y Site-to-Site VPN Connections de GCP, como lo hicimos en el segundo paso anteriormente en la guía para AWS, debería quedar finalmente así:**_

![Configuración de GCP en AWS-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/20.png)

![Configuración de GCP en AWS-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/20-a.png)

![Configuración de GCP en AWS-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/20-b.png)

![Configuración de GCP en AWS-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/20-c.png)

Repetir este paso con el otro túnel de GCP también, pero con los valores correctos (gcp-01):

![Configuración de GCP en AWS-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/20-d.png)

![Configuración de GCP en AWS-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/20-e.png)

![Configuración de GCP en AWS-00](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/20-f.png)

_**IMPORTANTE NUEVAMENTE: AHORA REGRESAMOS A GCP Para crear los Peer VPN gateway de AWS de la siguiente manera:**_

Hacemos clic en dice **Peer VPN Gateway Name** y seleccionamos **Create new peer VPN gateway**:

![Configuración de la regla de firewall](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/21.png)


Ahora vamos a reservar una IP pública para nuestro **VPN Gateway de Google Cloud**, para ello vamos a **NETWORKING -> VPC Network -> External IP addresses** y hacemos clic en **RESERVE STATIC ADDRESS** y nos solicitará lo siguiente:

* Name
* Region

Reservaremos la IP pública para el **VPN Gateway de GCP** según lo siguiente y hacemos clic en el botón de **RESERVE**:

![Reserva de IP pública para conexión entre GCP y Azure](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/21.png)

**NOTA:** Google cobra por IP pública NO asignada o utilizada.

Ahora vamos a crear el VPN Gateway en GCP, para ello vamos a **NETWORKING -> Hybrid Connectivity -> VPN** y hacemos clic en el botón de **Create VPN Connection**.

Nos mostrará dos opciones, nosotros seleccionaremos **Classic VPN** y haremos clic en el botón de **CONTINUE**.

![Selección de Classic VPN](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/22.png)

Allí tendremos que configurar dos partes:

* Google Compute Engine VPN gateway
* Tunnels

Para **Google Compute Engine VPN gateway** debemos configurar lo siguiente:

* Name
* Network
* Region
* IP Address

La configuración debe ser parecida según lo siguiente:

![Configuración de Google VPN Gateway](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/23.png)

Para poder configurar el túnel en GCP hay que primero configurar la VPN en AWS, para ello regresamos a la consola de AWS y vamos primero a **VPC -> Customer Gateway** para configurar la IP pública de GCP anteriormente creada:

![Configuración de la IP pública de GCP en AWS](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/24.png)

Ahora vamos a crear la conexión VPN entre AWS con GCP en **VPC -> Site-to-Site VPN Connections** y configuraremos lo siguiente:

![Configuración conexión VPN entre AWS y GCP](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/25.png)

**NOTA:** En **Customer Gateway ID** seleccionar el de GCP anteriormente creado.

Ahora configuramos las opciones del túnel según lo siguiente:

![Configuración del túnel en AWS](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/26.png)

Terminamos en AWS y regresamos a la consola de GCP para continuar.

Para **Tunnels** debemos configurar lo siguiente:

* Name
* Remote peer IP address
* IKE pre-shared key
* Cloud Router
* BGP Session

**NOTA:** En el caso del **Cloud Router** al no estar creado, lo hacemos haciendo clic en la opción de **Create New Router**.

Vamos a configurar **la primera conexión entre Google Cloud y Azure** de la siguiente manera:

* Name -> gcp-aws-vpn-gateway-tunnel-1
* Remote peer IP Address (IP pública del Virtual Network Gateways de AWS) -> En mi caso es la 35.181.102.42
* IKE pre-shared key -> MyS3CuRiTyP4550W0rD

A continuación seleccionamos la creación del **Cloud Router** y debería ser parecida a la siguiente:

![Configuración de Cloud Router en Google Cloud](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/27.png)

Para **BGP Session** debemos rellenar lo siguiente:

* Name
* Peer ASN
* Cloud Router BGP IP
* BGP peer IP

Donde:

* Name -> gcp-aws
* Peer ASN -> 65000
* Cloud Router BGP IP -> 169.254.20.2
* BGP peer IP -> 169.254.20.1

Luego hacemos clic en el botón de **SAVE AND CONTINUE**.

![Configuración de BGP Session](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/28.png)

La configuración del túnel debería quedar parecida a la siguiente:

![Configuración del Túnel](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/29.png)

### Revisión de rutas
En AWS podemos ver las rutas aprendidas en **VPC -> Route Tables** seleccionando la tabla de ruta correspondiente y clic en la pestaña de **Routes**.

![Rutas aprendidas en AWS](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/30.png)

En Azure podemos ver las rutas aprendidas en **Virtual Network Gateways -> BGP peers**.

![Rutas aprendidas en Azure](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/31.png)

En Google Cloud podemos ver las rutas aprendidas en **NETWORKING -> VPC Network -> Routes -> DYNAMIC**.

![Rutas aprendidas en GCP](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/32.png)

## Prueba final
Podemos crear unas instancias en cada nube pública y hacer ping entre ellas.

### AWS

![Ping desde AWS](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/33.png)

### Azure

![Ping desde Azure](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/34.png)

### Google Cloud

![Ping desde GCP](https://github.com/alvarolinarescabre/vpn-bgp-multi-cloud/blob/main/img/35.png)


### Webinar

Acá les dejo el enlace del webinar explicando los pasos a seguir:

[Webinar en Youtube](https://www.youtube.com/watch?v=Hhlqp3n9SMw)


Con esto terminamos la guía de configuración de VPN Multi Cloud con protocolo dinámico BGP.