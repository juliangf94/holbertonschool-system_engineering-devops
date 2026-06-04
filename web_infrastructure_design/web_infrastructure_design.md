# Web Infrastructure Design

Este documento explica el proyecto **Web Infrastructure Design** de Holberton
School, incluyendo los objetivos de aprendizaje y el desarrollo de cada tarea.

---

## Quiz

### Q0 - What is a server?

**Respuesta correcta:** A server is a device, a virtual device or computer
program for providing functionality for other programs or devices, called
"clients".

**Explicacion:** Un servidor no es solo software ni solo hardware: puede ser
ambos. Lo que lo define es su funcion: proveer un servicio a otros programas o
dispositivos (los clientes). Las otras opciones son demasiado restrictivas
(solo web pages o solo retornar informacion).

---

### Q1 - What is a web server?

**Respuesta correcta:** A web server is a software that serves web pages to
clients upon their request, it does this over the protocol HTTP.

**Explicacion:** La respuesta mas completa: menciona que sirve a clientes, que
lo hace bajo peticion y que usa el protocolo HTTP. La opcion que agrega
"physical device" es imprecisa porque un web server es principalmente software
(aunque corra en hardware). La opcion sin protocolo esta incompleta.

---

### Q2 - What is a codebase?

**Respuesta correcta:** Is the collection of source code that is used to build
a software system.

**Explicacion:** Una codebase es todo el codigo fuente de un proyecto, no solo
las librerias ni solo los archivos "importantes". Es el conjunto completo que,
al compilarse o interpretarse, produce el sistema de software.

---

### Q3 - What is a database?

**Respuesta correcta:** Is a collection of information that is stored and
organized so that it can be easily accessed, updated and managed.

**Explicacion:** La definicion correcta es general: informacion almacenada y
organizada para facil acceso, actualizacion y gestion. Las otras opciones
agregan restricciones incorrectas: no tiene que ser solo archivos de texto ni
tiene que estar necesariamente en un servidor fisico (puede ser en la nube o en
memoria).

---

### Q4 - What is a DNS?

**Respuesta correcta:** A system to translate domain names into IP addresses.

**Explicacion:** DNS (Domain Name System) es un sistema de traduccion: convierte
nombres legibles por humanos (`google.com`) en IPs numericas (`142.250.x.x`).
No es solo una lista de nombres ni contiene todas las IPs de Internet; es un
sistema distribuido jerarquico de resolucion de nombres.

---

### Q5 - What is HTTPS?

**Respuesta correcta:** A version of HTTP that secure the traffic between your
browser and the website by encrypting it.

**Explicacion:** HTTPS = HTTP + TLS (Transport Layer Security). La clave es el
cifrado: todos los datos entre el navegador y el servidor viajan encriptados,
lo que impide que terceros los intercepten o modifiquen. No es mas rapido que
HTTP (de hecho agrega overhead de handshake) y la proteccion no es solo de
informacion personal, sino de todo el trafico.

---

### Q6 - What is TCP/IP?

**Respuesta correcta:** Transmission Control Protocol/Internet Protocol, is a
suite of communications protocols used to interconnect network devices on the
Internet or any private network.

**Explicacion:** TCP/IP es el conjunto de protocolos base de toda comunicacion
en red, tanto en Internet (red publica) como en redes privadas (intranets,
VPNs, LANs). La respuesta correcta es la mas completa porque incluye ambos
contextos. Las otras dos opciones excluyen incorrectamente uno de los dos
ambitos.

---

## Learning Objectives

Al finalizar el proyecto debes poder explicar los siguientes puntos sin ayuda
de Google:

### 1. Dibujar un diagrama que cubra el stack web construido en el track de sysadmin/devops

Debes ser capaz de representar visualmente todos los componentes de una
infraestructura web: el usuario, el DNS, el servidor (web server, application
server, base de datos), y las conexiones entre ellos. El diagrama debe mostrar
el flujo completo desde que el usuario escribe una URL hasta que recibe la
respuesta.

### 2. Explicar que hace cada componente

Cada pieza de la infraestructura cumple un rol especifico:

- **Servidor fisico/virtual**: maquina que ejecuta todos los servicios.
- **Nginx (web server)**: recibe peticiones HTTP/HTTPS del usuario, sirve
  archivos estaticos y reenvía peticiones dinamicas al application server.
- **Application server**: ejecuta el codigo de la aplicacion (Python, PHP,
  etc.), procesa la logica de negocio y devuelve respuestas dinamicas.
- **Base de datos (MySQL)**: almacena y devuelve datos persistentes
  (usuarios, contenido, sesiones, etc.).
- **DNS**: traduce el nombre de dominio (`www.foobar.com`) a la IP del
  servidor (`8.8.8.8`).

### 3. Explicar la redundancia de sistemas

La redundancia consiste en duplicar componentes criticos para que, si uno
falla, otro tome su lugar. Sin redundancia existe un SPOF (Single Point of
Failure): cualquier componente que al fallar tira todo el sistema. Agregar
multiples servidores, load balancers y replicas de base de datos elimina
esos puntos unicos de fallo y aumenta la disponibilidad.

### 4. Conocer los acronimos: LAMP, SPOF, QPS

- **LAMP**: Linux + Apache (o Nginx) + MySQL + PHP/Python. Es el stack
  clasico de un servidor web.
- **SPOF** (Single Point of Failure): componente cuyo fallo detiene todo
  el sistema. Debe eliminarse en infraestructuras de produccion.
- **QPS** (Queries Per Second): metrica que mide cuantas peticiones o
  consultas procesa el sistema por segundo. Sirve para evaluar capacidad
  y decidir cuando escalar.

---

## Conceptos de Apoyo

Esta seccion reune el material de lectura dado por Holberton para el proyecto.

---

### Servidores

Un servidor es una computadora o programa que provee datos, recursos o servicios
a otras computadoras llamadas **clientes**. A diferencia de una PC de escritorio,
un servidor esta disenado para funcionar las 24 horas sin interrupcion.

**Hardware tipico de un servidor:**
- Fuentes de alimentacion redundantes (si una falla, la otra toma el relevo).
- Memoria ECC (Error Correcting Code): corrige errores de bits en tiempo real.
- Discos en RAID: multiples discos que se replican entre si para evitar perdida
  de datos.
- Componentes hot-swap: se reemplazan sin apagar el servidor.
- Gestion remota via SSH o panel web (sin necesidad de monitor ni teclado fisico).

**Tipos de servidor:**
- Web server, application server, database server, mail server, file server,
  proxy server, game server, virtual server (corriendo en hypervisor).

**Arquitectura cliente-servidor:**
El cliente envia una solicitud → el servidor procesa → devuelve una respuesta.

---

### Protocolo de Red

Un protocolo es un conjunto de reglas que define como se formatean, envian y
reciben datos entre dispositivos en una red. Sin protocolos, dos maquinas no
podrian entenderse aunque estuvieran conectadas fisicamente.

**Categorias principales:**
- **Comunicacion** (HTTP, TCP, UDP, Ethernet): formateo e intercambio de datos.
- **Gestion** (SNMP, ICMP): monitoreo y mantenimiento de la red.
- **Seguridad** (SSL/TLS, HTTPS, SSH): cifrado y autenticacion.

**Modelo OSI** (7 capas, de abajo hacia arriba):

| Capa | Nombre | Ejemplo |
|------|--------|---------|
| 1 | Fisica | Cable Ethernet, fibra optica |
| 2 | Enlace de datos | MAC address, switches |
| 3 | Red | IP, ICMP, routers |
| 4 | Transporte | TCP, UDP |
| 5 | Sesion | Apertura/cierre de sesiones |
| 6 | Presentacion | Cifrado, compresion |
| 7 | Aplicacion | HTTP, DNS, FTP, SMTP |

---

### Direccion IP

Una direccion IP (Internet Protocol) es un identificador numerico unico asignado
a cada dispositivo en una red para que los paquetes sepan a donde ir.

**IPv4 vs IPv6:**

| | IPv4 | IPv6 |
|---|---|---|
| Formato | 4 grupos de 8 bits (`192.168.1.1`) | 8 grupos de 16 bits hexadecimales |
| Espacio | ~4.300 millones de direcciones | ~340 undecillones |
| Estado | En agotamiento | Adopcion creciente |

**IP publica vs privada:**
- **Publica**: visible en Internet, unica globalmente. La asigna el ISP.
- **Privada**: solo valida dentro de una red local (rangos `10.x`, `172.16-31.x`,
  `192.168.x.x`). Los routers hacen NAT para traducir entre privada y publica.

---

### TCP/IP

TCP/IP es la suite de protocolos base de toda comunicacion en Internet y redes
privadas. Define como los datos se dividen en paquetes, se dirigen, transmiten
y reensamblan.

**Las 4 capas de TCP/IP:**

| Capa | Responsabilidad | Protocolos |
|------|-----------------|------------|
| Aplicacion | Interfaz con el software | HTTP, DNS, FTP, SMTP |
| Transporte | Entrega entre hosts | TCP, UDP |
| Internet | Enrutamiento de paquetes | IP, ICMP |
| Enlace | Conexion fisica | Ethernet, ARP |

**TCP vs UDP:**

| TCP | UDP |
|-----|-----|
| Orientado a conexion (handshake) | Sin conexion |
| Confiable: garantiza orden y entrega | No garantiza entrega ni orden |
| Control de flujo y congestion | Mas rapido, menos overhead |
| Uso: HTTP, SSH, FTP, correo | Uso: streaming, DNS, videojuegos |

**TCP handshake (3 vias):**
1. Cliente → SYN → Servidor
2. Servidor → SYN-ACK → Cliente
3. Cliente → ACK → Servidor (conexion establecida)

---

### Puertos de Red

Un puerto es un numero logico (1-65535) que identifica un proceso o servicio
especifico dentro de un servidor. La IP lleva el paquete al servidor; el puerto
lo lleva al proceso correcto.

**Puertos bien conocidos (0-1023):**

| Puerto | Protocolo | Servicio |
|--------|-----------|---------|
| 22 | TCP | SSH (acceso remoto seguro) |
| 25 | TCP | SMTP (correo saliente) |
| 53 | TCP/UDP | DNS |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 3306 | TCP | MySQL |

**Rangos:**
- **0-1023**: puertos reservados del sistema (requieren privilegios de root).
- **1024-49151**: puertos registrados por aplicaciones conocidas.
- **49152-65535**: puertos dinamicos/efimeros (asignados temporalmente por el OS).

---

### DNS en Profundidad

#### Como funciona la resolucion DNS

Cuando escribes `www.foobar.com`:

1. El navegador revisa su cache local.
2. Si no esta, pregunta al **resolver recursivo** del ISP (o 8.8.8.8).
3. El resolver pregunta a un **servidor raiz (root)** → recibe la direccion del
   servidor TLD.
4. Pregunta al **servidor TLD** (`.com`) → recibe el servidor autoritativo de
   `foobar.com`.
5. Pregunta al **servidor autoritativo** de `foobar.com` → recibe la IP final.
6. El resolver devuelve la IP al navegador y la guarda en cache segun el **TTL**.

```
Navegador → Resolver → Root NS → TLD NS (.com) → Autoritativo → IP
```

**TTL (Time To Live):** tiempo en segundos que un resultado DNS puede estar en
cache. TTL bajo = cambios rapidos pero mas carga en los servidores DNS.
TTL alto = menos consultas pero cambios lentos de propagar.

---

#### Tipos de Registros DNS

**Registro A**
Mapea un nombre de dominio a una direccion IPv4.
```
foobar.com.   IN  A   8.8.8.8
```

**Registro AAAA**
Mapea un nombre de dominio a una direccion IPv6.

**Registro CNAME (Canonical Name)**
Crea un alias que apunta a otro nombre de dominio (nunca a una IP).
```
www.foobar.com.  IN  CNAME  foobar.com.
```
- El resolver reinicia la busqueda usando el nombre canonico.
- No puede existir en el apex del dominio (la raiz `foobar.com.`).
- No puede coexistir con otros registros del mismo nombre.
- No encadenar multiples CNAME (ineficiente y propenso a bucles).

**Registro MX (Mail Exchanger)**
Define que servidor recibe el correo del dominio. Tiene un valor de prioridad:
a menor numero, mayor preferencia.
```
foobar.com.  IN  MX  10  mail.foobar.com.
foobar.com.  IN  MX  20  backup-mail.foobar.com.
```
- Si el servidor de prioridad 10 falla, se usa el 20.
- Permite redundancia y balanceo de carga de correo.
- Debe apuntar a un registro A, nunca a un CNAME.

**Registro TXT**
Almacena texto arbitrario asociado a un dominio. Usos principales:
- **SPF**: lista que servidores pueden enviar correo por ese dominio.
- **DKIM**: clave publica para verificar autenticidad del correo.
- **DMARC**: politica de autenticacion y reporte de correo.
- Verificacion de propiedad de dominio (Google, AWS, etc.).

**Registro NS (Name Server)**
Indica cuales son los servidores de nombres autoritativos del dominio. Es el
mecanismo de **delegacion** en la jerarquia DNS: el TLD entrega los NS del
dominio; esos NS son los que responden preguntas con autoridad.
```
foobar.com.  IN  NS  ns1.dnsprovider.com.
foobar.com.  IN  NS  ns2.dnsprovider.com.
```

**Registro SOA (Start of Authority)**
Registro obligatorio en toda zona DNS. Contiene informacion administrativa:

| Campo | Descripcion |
|-------|-------------|
| MNAME | Servidor de nombres primario |
| RNAME | Email del administrador (@ se escribe como `.`) |
| SERIAL | Numero de version de la zona (incrementa con cada cambio) |
| REFRESH | Cada cuanto los NS secundarios verifican actualizaciones |
| RETRY | Tiempo de espera si falla la verificacion |
| EXPIRE | Tiempo maximo antes de dejar de servir datos viejos |
| MINIMUM TTL | TTL para respuestas negativas (NXDOMAIN) |

---

#### Por que existe el prefijo `www`

Es una **convencion historica**, no un requisito tecnico. En los primeros dias de
Internet, los servidores se nombraban segun su funcion: `ftp.dominio.com`,
`mail.dominio.com`, `www.dominio.com`. Esto permitia que el mismo dominio tuviera
multiples servicios en distintas IPs.

**Ventaja tecnica actual:** permite usar un CNAME en `www` (que puede apuntar a un
CDN o load balancer) sin restricciones, mientras que el apex (`foobar.com`) debe
usar un registro A directo y no puede ser CNAME. Esto da mas flexibilidad para
infraestructuras modernas.

---

### Load Balancer

Un load balancer distribuye el trafico entrante entre multiples servidores
backend para evitar que uno solo se sobrecargue.

**Beneficios:**
- Elimina el SPOF: si un servidor cae, el trafico va a los demas.
- Escalabilidad horizontal: agregar servidores sin cambiar la IP publica.
- Mejor rendimiento: cada servidor maneja menos carga.
- Health checks: el LB detecta servidores caidos y los saca de la rotacion.

**Tipos:**
- **Hardware LB**: dispositivo fisico dedicado (F5 BIG-IP, Cisco). Caro pero muy
  potente.
- **Software LB**: programa que corre en un servidor (HAProxy, Nginx, Varnish).
  Mas flexible y economico.

**Algoritmos de balanceo:**

| Algoritmo | Como funciona | Cuando usarlo |
|-----------|---------------|---------------|
| **Round Robin** | Distribuye solicitudes en orden rotativo entre todos los servidores | Servidores de igual capacidad y peticiones de igual costo |
| **Weighted Round Robin** | Como Round Robin pero asigna mas trafico a servidores mas potentes | Servidores heterogeneos con distinta capacidad |
| **Least Connections** | Envia la siguiente peticion al servidor con menos conexiones activas | Peticiones con tiempos de procesamiento variables |
| **IP Hash** | Calcula un hash de la IP del cliente; siempre va al mismo servidor | Cuando necesitas persistencia de sesion sin cookies |
| **Least Response Time** | Elige el servidor que responde mas rapido | Latencia critica |
| **Random** | Seleccion aleatoria | Carga muy uniforme y aleatoria por naturaleza |

**Modos de alta disponibilidad del LB:**
- **Active-Active**: dos o mas LBs reciben trafico simultaneamente. Mayor
  capacidad pero mas complejo de configurar.
- **Active-Passive**: un LB activo y uno en standby. Si el activo cae, el
  pasivo toma el control automaticamente.

---

### Monitoring

El monitoring es el proceso de observar metricas del sistema, registrarlas y
emitir alertas cuando algo anormal ocurre, antes de que el usuario lo reporte.

Frase clave de la industria: **"You cannot fix or improve what you cannot measure"**.

**Dos categorias:**
- **Application monitoring**: verifica que el software se comporta como se
  espera (tiempo de respuesta, errores 500, throughput, etc.).
- **Server monitoring**: verifica que el servidor no esta sobrecargado (CPU,
  RAM, disco, red).

**Herramientas de monitoring:**

| Herramienta | Descripcion |
|-------------|-------------|
| **NewRelic** | Agrega un snippet JS a tu sitio; analiza velocidad de carga, stack completo, errores. Permite configurar alertas. |
| **DataDog** | Monitorea con graficas todos los componentes de la aplicacion. Muchas integraciones. Solo configurar y listo. |
| **Uptime Robot** | Servicio simple que verifica que tu sitio responde desde multiples ubicaciones del mundo. Minimo indispensable al lanzar un sitio. |
| **Nagios** | Proyecto open source de 1999, uno de los mas usados historicamente. Considerado algo desactualizado hoy; adapta lentamente a la nube. |
| **WaveFront** | Servicio avanzado financiado por ingenieros de las mejores tech companies. Analiza cualquier dato que produzca data points; detecta anomalias en series de tiempo. Usado por LinkedIn, Facebook y Dropbox. |

---

## Ejercicios

### Task 0 - Simple web stack

#### Objetivo

Disenar una infraestructura de un solo servidor que sirva el sitio
`www.foobar.com`, explicando cada componente y los problemas que presenta
esta arquitectura minimalista.

#### Diagrama

```mermaid
flowchart TD
    User(["User\nBrowser"]):::user

    subgraph dns_res ["DNS Resolution"]
        DNS["DNS Server\nwww.foobar.com"]:::dns
    end

    subgraph server ["Server — IP: 8.8.8.8"]
        Nginx["Nginx\nWeb Server\nport 80 / 443"]:::web
        App["Application Server\nCodebase"]:::app
        DB[("MySQL\nDatabase")]:::db
        Nginx -->|"4. dynamic request"| App
        App -->|"5. SQL query"| DB
        DB -->|"6. data"| App
        App -->|"7. HTML / JSON"| Nginx
    end

    User -->|"2. DNS query — www.foobar.com"| dns_res
    dns_res -->|"1. A record → 8.8.8.8"| User
    User -->|"3. HTTP request — port 80/443"| Nginx
    Nginx -->|"8. HTTP response"| User

    classDef user fill:#2C3E50,stroke:#17202A,color:#ECF0F1,font-weight:bold
    classDef dns fill:#E67E22,stroke:#CA6F1E,color:#fff
    classDef web fill:#27AE60,stroke:#1D8348,color:#fff
    classDef app fill:#8E44AD,stroke:#6C3483,color:#fff
    classDef db fill:#2471A3,stroke:#1A5276,color:#fff
```

#### Flujo paso a paso

1. El usuario escribe `www.foobar.com` en su navegador.
2. El navegador hace una consulta DNS. El registro `www` es de tipo **A**
   (o CNAME que apunta a un A) y devuelve la IP `8.8.8.8`.
3. El navegador abre una conexion TCP (puerto 80 o 443) hacia `8.8.8.8`.
4. **Nginx** recibe la peticion HTTP.
   - Si es un archivo estatico (imagen, CSS, JS) lo devuelve directamente.
   - Si es una peticion dinamica, la reenvía al application server via
     socket Unix o puerto local (ej. 5000 / uwsgi).
5. El **application server** ejecuta el codigo de la aplicacion, construye
   la respuesta y, si necesita datos, consulta a **MySQL**.
6. MySQL devuelve los datos al application server, que genera el HTML/JSON
   final y lo envia de vuelta a Nginx.
7. Nginx devuelve la respuesta al navegador del usuario via HTTP/HTTPS.
   El protocolo de comunicacion entre servidor y usuario es **HTTP** (o
   **HTTPS** si hay TLS).

#### Respuestas a las preguntas del enunciado

| Pregunta | Respuesta |
|---|---|
| Que es un servidor | Una maquina fisica o virtual que ejecuta software y provee servicios a otros equipos (clientes) a traves de una red. |
| Rol del nombre de dominio | Proveer una direccion legible por humanos (`foobar.com`) que el DNS traduce a una IP numerica. |
| Tipo de registro DNS de `www` | Registro de tipo **A** (mapea nombre a IPv4). Puede ser tambien CNAME si `www` apunta a otro nombre que tiene registro A. |
| Rol del web server (Nginx) | Gestionar las conexiones HTTP/HTTPS: servir estaticos, terminar TLS y hacer proxy hacia el application server. |
| Rol del application server | Ejecutar la logica de la aplicacion, procesar datos del usuario y generar respuestas dinamicas. |
| Rol de la base de datos | Persistir y recuperar datos estructurados (usuarios, posts, etc.) de forma eficiente. |
| Protocolo servidor-usuario | HTTP / HTTPS (TCP/IP en la capa de transporte). |

#### Problemas de esta infraestructura

**SPOF (Single Point of Failure)**
Todo corre en un solo servidor. Si el hardware falla, si Nginx cae, si MySQL
se corrompe o si la red del datacenter se cae, el sitio queda completamente
fuera de servicio. No hay ninguna redundancia.

**Downtime en mantenimiento / despliegue**
Para actualizar el codigo o reiniciar Nginx (ej. cambio de certificado TLS),
el servidor debe detenerse momentaneamente. Durante ese tiempo el sitio no
responde. No hay forma de hacer un despliegue sin downtime con un solo
servidor.

**No puede escalar ante trafico elevado**
Un solo servidor tiene CPU, RAM y ancho de banda limitados. Si el trafico
supera la capacidad del servidor, las peticiones se acolan o se pierden.
No existe un mecanismo de escalado horizontal (agregar mas servidores) ni
vertical automatico.

#### Archivo de respuesta

El archivo `0-simple_web_stack` contiene el enlace a la imagen del diagrama
subida a un servicio de hosting (ej. Imgur). La URL se reemplaza una vez
que el diagrama esta dibujado y subido.

```
# web_infrastructure_design/0-simple_web_stack
https://imgur.com/a/CcjY4yv
```

---

### Task 1 - Distributed web infrastructure

#### Objetivo

Disenar una infraestructura de tres servidores con load balancer, dos servidores
backend y una base de datos Primary-Replica que hostee `www.foobar.com`.

#### Diagrama

```mermaid
flowchart TD
    User(["User\nBrowser"]):::user

    subgraph dns_res ["DNS Resolution"]
        DNS["DNS Server\nwww.foobar.com"]:::dns
    end

    LB["HAProxy\nLoad Balancer\nRound Robin"]:::lb

    subgraph srv1 ["Server 1"]
        Nginx1["Nginx\nWeb Server"]:::web
        App1["Application Server\nCodebase"]:::app
        DB1[("MySQL\nPrimary")]:::dbprimary
        Nginx1 -->|"dynamic request"| App1
        App1 -->|"read / write"| DB1
    end

    subgraph srv2 ["Server 2"]
        Nginx2["Nginx\nWeb Server"]:::web
        App2["Application Server\nCodebase"]:::app
        DB2[("MySQL\nReplica")]:::dbreplica
        Nginx2 -->|"dynamic request"| App2
        App2 -->|"read"| DB2
    end

    User -->|"2. DNS query — www.foobar.com"| dns_res
    dns_res -->|"1. A record → LB IP"| User
    User -->|"3. HTTP request"| LB
    LB -->|"4. forward — Round Robin"| Nginx1
    LB -->|"4. forward — Round Robin"| Nginx2
    DB1 -->|"replication"| DB2
    Nginx1 -->|"5. response"| LB
    Nginx2 -->|"5. response"| LB
    LB -->|"6. HTTP response"| User

    classDef user fill:#2C3E50,stroke:#17202A,color:#ECF0F1,font-weight:bold
    classDef dns fill:#E67E22,stroke:#CA6F1E,color:#fff
    classDef lb fill:#C0392B,stroke:#922B21,color:#fff
    classDef web fill:#27AE60,stroke:#1D8348,color:#fff
    classDef app fill:#8E44AD,stroke:#6C3483,color:#fff
    classDef dbprimary fill:#2471A3,stroke:#1A5276,color:#fff
    classDef dbreplica fill:#566573,stroke:#424949,color:#fff
```

#### Componentes agregados y por que

| Componente | Razon |
|---|---|
| HAProxy (load balancer) | Distribuye trafico entre los dos servidores, elimina el SPOF del servidor unico y permite escalar horizontalmente. |
| Segundo servidor | Redundancia: si un servidor cae el otro sigue respondiendo. Mayor capacidad total de procesamiento. |
| MySQL Primary-Replica | Redundancia de datos, distribuye lecturas al Replica y libera carga del Primary. |

#### Algoritmo de balanceo: Round Robin

HAProxy recibe las peticiones y las envia en rotacion: peticion 1 → Server 1,
peticion 2 → Server 2, peticion 3 → Server 1, etc. Cada servidor recibe la
misma cantidad de requests. Funciona bien cuando los servidores tienen hardware
similar y las peticiones tienen un costo de procesamiento parecido.

#### Active-Active vs Active-Passive

Esta infraestructura usa **Active-Active**: ambos servidores estan corriendo y
recibiendo trafico real al mismo tiempo.

- **Active-Active**: los dos (o mas) servidores sirven trafico simultaneamente.
  Mayor throughput, sin capacidad desperdiciada. Si uno cae, el otro absorbe
  toda la carga.
- **Active-Passive**: un servidor activo maneja todo el trafico; el otro esta
  en standby sin recibir requests. Cuando el activo falla, el pasivo toma el
  relevo. Se desperdicia la mitad de la capacidad en operacion normal.

#### Como funciona Primary-Replica

1. El **Primary** acepta todas las escrituras (INSERT, UPDATE, DELETE).
2. Cada escritura queda registrada en el binary log del Primary.
3. El **Replica** se conecta al Primary, lee el binary log y aplica las mismas
   operaciones en su propia copia de los datos.
4. La replicacion es asincrona: el Primary no espera confirmacion del Replica
   antes de responder a la aplicacion.
5. El Replica puede servir lecturas (SELECT), descargando al Primary.

#### Diferencia Primary vs Replica para la aplicacion

- **Primary**: acepta lecturas y escrituras. La aplicacion siempre dirige los
  writes aqui. Es la fuente de verdad.
- **Replica**: solo lecturas. La aplicacion puede dirigir SELECTs aqui para
  reducir la carga del Primary. Si el Primary cae, el Replica puede ser
  promovido a Primary (manual o automaticamente segun la configuracion).

#### Problemas de esta infraestructura

**SPOF**
El propio **load balancer** es un SPOF: si HAProxy cae, ninguna peticion llega
a los servidores aunque estos esten funcionando. Tambien lo es el **Primary de
la base de datos**: si cae sin failover automatico, todas las escrituras fallan.

**Seguridad**
- Sin firewall: todos los puertos (incluyendo MySQL 3306) estan expuestos a
  Internet. Un atacante puede intentar conectarse directamente a la base de
  datos.
- Sin HTTPS: el trafico entre el navegador y el load balancer viaja en texto
  plano. Las credenciales y datos sensibles pueden ser interceptados.

**Sin monitoring**
No hay ninguna herramienta observando metricas (CPU, RAM, disco, latencia,
errores 5xx). Si un servidor cae o se degrada, nadie recibe una alerta y el
problema puede pasar desapercibido hasta que los usuarios lo reporten.

#### Archivo de respuesta

```
# web_infrastructure_design/1-distributed_web_infrastructure
https://imgur.com/a/5Hnga7s
```

---

### Task 2 - Secured and monitored web infrastructure

#### Objetivo

Extender la infraestructura distribuida del Task 1 agregando 3 firewalls,
un certificado SSL para HTTPS y 3 clientes de monitoring (Sumo Logic).

#### Diagrama

```mermaid
flowchart TD
    User(["User\nBrowser"]):::user

    subgraph dns_res ["DNS Resolution"]
        DNS["DNS Server\nwww.foobar.com"]:::dns
    end

    FW0["Firewall 1\nallow 443/80 only"]:::fw
    LB["HAProxy\nLoad Balancer\nSSL Certificate\nHTTPS termination"]:::lb
    MON_LB["Monitoring Client\nSumo Logic Agent"]:::mon

    subgraph srv1 ["Server 1"]
        FW1["Firewall 2\nallow LB traffic only"]:::fw
        Nginx1["Nginx\nWeb Server"]:::web
        App1["Application Server\nCodebase"]:::app
        DB1[("MySQL\nPrimary")]:::dbprimary
        MON1["Monitoring Client\nSumo Logic Agent"]:::mon
        FW1 --> Nginx1 -->|"dynamic request"| App1 -->|"read/write"| DB1
    end

    subgraph srv2 ["Server 2"]
        FW2["Firewall 3\nallow LB traffic only"]:::fw
        Nginx2["Nginx\nWeb Server"]:::web
        App2["Application Server\nCodebase"]:::app
        DB2[("MySQL\nReplica")]:::dbreplica
        MON2["Monitoring Client\nSumo Logic Agent"]:::mon
        FW2 --> Nginx2 -->|"dynamic request"| App2 -->|"read"| DB2
    end

    SUMO[("Sumo Logic\nMonitoring Service")]:::sumo

    User -->|"2. DNS query"| dns_res
    dns_res -->|"1. A record → LB IP"| User
    User -->|"3. HTTPS request"| FW0
    FW0 --> LB
    LB -->|"4. HTTP forward"| FW1
    LB -->|"4. HTTP forward"| FW2
    DB1 -->|"replication"| DB2
    LB -->|"6. HTTPS response"| User
    MON_LB -->|"metrics & logs"| SUMO
    MON1 -->|"metrics & logs"| SUMO
    MON2 -->|"metrics & logs"| SUMO

    classDef user fill:#2C3E50,stroke:#17202A,color:#ECF0F1,font-weight:bold
    classDef dns fill:#E67E22,stroke:#CA6F1E,color:#fff
    classDef fw fill:#C0392B,stroke:#922B21,color:#fff
    classDef lb fill:#1A5276,stroke:#154360,color:#fff
    classDef web fill:#27AE60,stroke:#1D8348,color:#fff
    classDef app fill:#8E44AD,stroke:#6C3483,color:#fff
    classDef dbprimary fill:#2471A3,stroke:#1A5276,color:#fff
    classDef dbreplica fill:#566573,stroke:#424949,color:#fff
    classDef mon fill:#D4AC0D,stroke:#9A7D0A,color:#fff
    classDef sumo fill:#117A65,stroke:#0B5345,color:#fff
```

#### Componentes agregados y por que

| Componente | Razon |
|---|---|
| Firewall 1 (frente al LB) | Filtra trafico de Internet: solo permite puertos 80 y 443. Bloquea todo lo demas. |
| Firewall 2 y 3 (frente a cada servidor) | Permiten solo trafico proveniente del load balancer. Bloquean acceso directo desde Internet a puertos sensibles (3306, 22). |
| Certificado SSL en el LB | Habilita HTTPS: cifra el trafico entre el navegador del usuario y el load balancer. |
| 3 monitoring clients (Sumo Logic) | Uno por componente (LB + 2 servidores). Recolectan metricas del sistema y logs y los envian al servicio central de monitoring. |

#### Para que sirven los firewalls

Un firewall controla que trafico puede entrar o salir de un servidor basandose
en reglas. En esta infraestructura:
- **FW1**: expuesto a Internet, solo deja pasar HTTP (80) y HTTPS (443).
- **FW2/FW3**: solo dejan pasar trafico desde la IP del load balancer. Impiden
  que alguien acceda directamente a MySQL (3306) o SSH (22) desde Internet.

#### Por que HTTPS

HTTPS = HTTP + TLS. Provee:
- **Cifrado**: los datos viajan encriptados; un atacante que intercepte el
  trafico no puede leerlo.
- **Autenticacion**: el certificado SSL prueba que el servidor es el legitimo
  dueno de `www.foobar.com`.
- **Integridad**: TLS garantiza que los datos no fueron modificados en transito
  (proteccion contra ataques man-in-the-middle).

#### Para que sirve el monitoring

- Detectar fallas y degradaciones antes de que los usuarios las reporten.
- Medir tendencias de uso de recursos (CPU, RAM, disco) para planificar
  capacidad.
- Medir metricas de la aplicacion (tiempo de respuesta, tasa de errores, QPS).
- Disparar alertas automaticas cuando se superan umbrales configurados.
- Proveer historico para el debugging de incidentes.

#### Como recolectan datos los monitoring clients

1. El agente lee metricas del OS (CPU, RAM, disco, red).
2. Lee archivos de log de la aplicacion (access.log, error.log de Nginx).
3. Opcionalmente scrapeea endpoints de metricas de la app.
4. Empaqueta los datos y los envia via HTTPS al servicio central (Sumo Logic)
   a intervalos regulares (modelo push).

#### Como monitorear el QPS del web server

1. Habilitar el modulo `stub_status` de Nginx:
   ```
   location /nginx_status {
       stub_status on;
       allow 127.0.0.1;
       deny all;
   }
   ```
2. Configurar el agente de monitoring para que scrapeee `/nginx_status`
   periodicamente.
3. El agente calcula la tasa (requests/segundo) comparando el contador entre
   dos scrapes consecutivos.
4. La metrica se envia a Sumo Logic donde se puede graficar y configurar
   alertas de umbral.

#### Problemas de esta infraestructura

**SSL termination en el load balancer**
Cuando el LB termina el SSL, la conexion entre el LB y los servidores backend
viaja en HTTP plano (sin cifrado). Si un atacante compromete la red interna
o algun servidor, puede leer todo el trafico en texto claro. El cifrado solo
protege el segmento usuario → LB, no el camino completo extremo a extremo.

**Un solo servidor MySQL capaz de escribir**
El Primary es SPOF para las escrituras. Si cae:
- Todos los INSERT, UPDATE y DELETE fallan.
- La aplicacion queda parcialmente rota (las lecturas del Replica siguen
  funcionando pero cualquier accion que requiera escribir falla).
- La recuperacion requiere promover manualmente el Replica a Primary, lo que
  toma tiempo y puede implicar perdida de datos por lag de replicacion.

**Todos los componentes en el mismo servidor**
- **Contention de recursos**: la base de datos, el app server y el web server
  compiten por CPU y RAM en la misma maquina.
- **Blast radius amplio**: un fallo o breach en la capa web da acceso
  inmediato a la base de datos que corre en la misma maquina.
- **Escalado no independiente**: si la DB necesita mas recursos, hay que
  escalar todo el servidor (incluyendo web y app que no lo necesitan).

#### Archivo de respuesta

```
# web_infrastructure_design/2-secured_and_monitored_web_infrastructure
https://imgur.com/a/V8pNcEw
```

---

### Task 3 - Scale up

#### Objetivo

Escalar la infraestructura separando cada componente en su propio servidor
dedicado y agregando un segundo load balancer en cluster con el primero para
eliminar el SPOF del LB.

#### Application server vs web server

| | Web server (Nginx) | Application server (Gunicorn) |
|---|---|---|
| Contenido | Estatico (HTML, CSS, JS, imagenes) | Dinamico (genera respuestas ejecutando codigo) |
| Protocolo | HTTP / HTTPS | FastCGI, uWSGI, Unix socket |
| Logica de negocio | No | Si |
| Escalado tipico | Por conexiones concurrentes | Por carga de CPU / procesamiento |

**Flujo combinado:**
```
User → Nginx → archivos estaticos (respuesta directa)
            → Gunicorn → MySQL (peticion dinamica)
```

#### Diagrama

```mermaid
flowchart TD
    User(["User\nBrowser"]):::user

    subgraph dns_res ["DNS Resolution"]
        DNS["DNS Server\nwww.foobar.com"]:::dns
    end

    subgraph lb_cluster ["HAProxy Cluster — Virtual IP"]
        LB1["HAProxy\nLoad Balancer 1\nActive"]:::lb
        LB2["HAProxy\nLoad Balancer 2\nPassive"]:::lb
        LB1 <-->|"cluster sync\n(Keepalived)"| LB2
    end

    WEB["Web Server\nNginx\ndedicated"]:::web
    APP["Application Server\nGunicorn + Codebase\ndedicated"]:::app
    DB[("Database Server\nMySQL\ndedicated")]:::db

    User -->|"2. DNS query"| dns_res
    dns_res -->|"1. A record → VIP"| User
    User -->|"3. HTTPS request"| lb_cluster
    lb_cluster -->|"4. forward"| WEB
    WEB -->|"5. dynamic request"| APP
    APP -->|"6. SQL query"| DB
    DB -->|"7. data"| APP
    APP -->|"8. HTML / JSON"| WEB
    WEB -->|"9. response"| lb_cluster
    lb_cluster -->|"10. HTTPS response"| User

    classDef user fill:#2C3E50,stroke:#17202A,color:#ECF0F1,font-weight:bold
    classDef dns fill:#E67E22,stroke:#CA6F1E,color:#fff
    classDef lb fill:#C0392B,stroke:#922B21,color:#fff
    classDef web fill:#27AE60,stroke:#1D8348,color:#fff
    classDef app fill:#8E44AD,stroke:#6C3483,color:#fff
    classDef db fill:#2471A3,stroke:#1A5276,color:#fff
```

#### Componentes agregados y por que

**Segundo load balancer (cluster HAProxy)**
El LB unico del Task 2 era SPOF: si caia, el sitio quedaba fuera aunque los
servidores backend estuvieran funcionando. Con dos HAProxy en cluster
(usando Keepalived), comparten una Virtual IP (VIP). Si el activo falla, el
pasivo toma la VIP automaticamente en segundos sin downtime para el usuario.

**Servidor dedicado para Nginx**
- Nginx puede ser tuneado exclusivamente para manejar conexiones HTTP y
  servir estaticos sin competir por recursos con el codigo de la aplicacion.
- Si el app server cae o se reinicia, Nginx sigue funcionando.
- Superficie de ataque reducida: una vulnerabilidad en la app no afecta
  directamente la capa web.

**Servidor dedicado para el application server**
- Todos los recursos de CPU y RAM disponibles para ejecutar logica de negocio.
- Escalado independiente: si el cuello de botella es compute, se agregan mas
  app servers sin tocar la capa web ni la base de datos.
- Deployments solo requieren reiniciar el app server, no todo el stack.

**Servidor dedicado para MySQL**
- I/O, CPU y RAM exclusivos para la base de datos, critico para el
  rendimiento de queries bajo alta carga de escritura.
- El servidor puede ser endurecido de forma independiente (sin puertos
  publicos, disco cifrado, reglas de firewall estrictas).
- Escalar la DB (agregar replicas, migrar a cluster) no requiere cambios
  en la capa web o de aplicacion.

#### Archivo de respuesta

```
# web_infrastructure_design/3-scale_up
https://imgur.com/a/8DqZ9oi
```
