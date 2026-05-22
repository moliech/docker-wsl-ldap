# INFORME DE INFRAESTRUCTURA TI: ARQUITECTURA DE TRES CAPAS ORQUESTADA EN DOCKER Y WSL

## 1. Arquitectura del Sistema
El presente laboratorio implementa una arquitectura desacoplada de tres capas de nivel empresarial. La distribución y responsabilidades de los servicios se estructuran de la siguiente manera:

* **Capa de Presentación (Proxy Inverso):** Servidor **Nginx** (Puerto público `9999`). Actúa como la fachada de la infraestructura, interceptando las peticiones externas y protegiendo la topología interna al delegar el tráfico de forma segura.
* **Capa de Lógica de Negocio (Backend):** Servidor **Apache con PHP 8.2** (Puerto de desarrollo `8888`). Encargado del procesamiento de scripts del lado del servidor, manejo de sesiones de usuario y comunicación mediante protocolos nativos hacia la capa de datos.
* **Capa de Datos (Directorio de Identidades):** Servidor **OpenLDAP** (Puerto de red `389`). Almacena de forma jerárquica y centralizada los objetos de autenticación, agrupados en Unidades Organizativas (OUs).

---

## 2. Archivo de Orquestación: docker-compose.yml
Se utiliza la herramienta Docker Compose para la automatización, enlace de redes y persistencia del ecosistema mediante volúmenes lógicos:

<details>
<summary><b>Haz clic aquí para ver el código de docker-compose.yml</b></summary>

```yaml
version: '3.8'

services:
  ldap:
    image: osixia/openldap:latest
    container_name: walkydog_ldap
    ports:
      - "389:389"
    volumes:
      - walkydog_ldap_data:/var/lib/ldap
      - walkydog_ldap_config:/etc/ldap/slapd.d

  web:
    build: ./web
    container_name: walkydog_web
    ports:
      - "8888:80"
    volumes:
      - /home/esteban/walkydog/web:/var/www/html
    depends_on:
      - ldap

  nginx:
    image: nginx:latest
    container_name: walkydog_nginx
    ports:
      - "9999:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - web

volumes:
  walkydog_ldap_data:
  walkydog_ldap_config:
```
</details>

---

## 3. Archivo de Construcción: Dockerfile
Ubicado en el entorno de la capa lógica (`./web`), este archivo automatiza el aprovisionamiento de las herramientas de red necesarias para compilar la extensión interna de comunicación LDAP en el entorno PHP:

<details>
<summary><b>Haz clic aquí para ver el código de Dockerfile</b></summary>

```Dockerfile
FROM php:8.2-apache

# Actualizar repositorios e instalar librerías de desarrollo para LDAP
RUN apt-get update && apt-get install -y \
    libldap2-dev \
    && rm -rf /var/lib/apt/lists/*

# Configurar e instalar la extensión nativa de PHP para comunicación con el directorio
RUN docker-php-ext-configure lcap --with-libdir=lib/x86_64-linux-gnu/ \
    && docker-php-ext-install ldap

# Habilitar el módulo de reescritura de Apache
RUN a2enmod rewrite
```
</details>

---

## 4. Explicación de Redes Docker (Networking)
Al levantar el entorno, Docker orquesta de forma automatizada una red virtual aislada de tipo `bridge` llamada `walkydog_default`. Los flujos y características de esta red comprenden:

1. **Aislamiento de Entorno:** Ninguno de los contenedores expone sus puertos directamente en la red local física; la comunicación externa se realiza mediante un puente NAT controlado por el daemon de Docker.

2. **Resolución de Nombres por DNS Interno:** Docker incorpora un servidor de DNS embebido en la subred. Esto permite que el contenedor `walkydog_web` localice al servidor de identidades usando el nombre del servicio `ldap://walkydog_ldap:389`, abstrayéndose por completo de las direcciones IP dinámicas asignadas a los contenedores.

3. Mapeo de Direcciones IP: La subred asigna rangos privados virtuales (segmento `172.18.0.0/16`) para el tráfico interno entre la fachada de presentación, la lógica y los datos.

---

## 5. Ventajas de Docker Frente al Entorno Local (XAMPP / Instalaciones Nativas)
El despliegue bajo contenedores integrados en WSL2 presenta ventajas críticas de ingeniería de infraestructura respecto a herramientas tradicionales como XAMPP o WampServer:

* **Homogeneidad del Entorno (Inmutabilidad):** En entornos locales tradicionales, la compilación de la extensión LDAP de PHP exige modificar archivos `php.ini`, dependencias del sistema operativo y variables de entorno globales. Docker encapsula estas configuraciones dentro de la imagen, garantizando que el sistema correrá exactamente igual en cualquier máquina de desarrollo o producción.

* **Mitigación de Conflictos de Puertos y Versiones:** Si el sistema operativo host requiere ejecutar otras instancias de bases de datos o servidores web en los puertos `80` o `389`, XAMPP colapsaría. Docker segmenta y mapea puertos virtuales limpios (`9999` y `8888`), aislando los procesos del software base de la máquina anfitriona.

* **Ciclo de Vida Eficiente:** El aprovisionamiento y destrucción de infraestructuras complejas distribuidas (Proxy + Web server + LDAP) se realiza en segundos con comandos declarativos estándar, evitando dejar residuos de registros o servicios huérfanos corriendo en el trasfondo del sistema operativo Windows.

---

## 6. Evidencias de Funcionamiento
### 1. Estado de los Contenedores Activos
Validación mediante la CLI del estado operativo de los microservicios y sus respectivos enlaces de puertos hacia el host:

![localhost](capturas/Estado.png)

Vista centralizada de la salud del stack de contenedores, confirmando la correcta distribución de la carga y aislamiento en Docker Desktop:

![localhost](capturas/Contenedores.png)

### 2. Mapeo y Topología de la Red Virtual
Listado de las interfaces de red de Docker administradas en el entorno local:

![localhost](capturas/Network.png)

Inspección detallada del segmento JSON correspondiente al nodo `"Containers"` dentro de la red `walkydog_default`. Se evidencia el direccionamiento IP interno (`172.18.0.2`, `172.18.0.3` y `172.18.0.4`) que corrobora la intercomunicación de las tres capas:

![localhost](capturas/red.png)

### 3. Logs del Sistema y Telemetría de Autenticación
Captura del flujo de logs unificado de la infraestructura. Se visualizan las peticiones de red HTTP procesadas con éxito (`200 OK`) por la capa web y las operaciones de enlace de datos de usuario (`BIND dn=... RESULT tag=97 err=0 text=`) procesadas de forma transparente por el motor de OpenLDAP:

![localhost](capturas/Logs.png)

![localhost](capturas/puerto9999.png)
