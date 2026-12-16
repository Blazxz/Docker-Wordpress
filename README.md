<div>
  <p>
    <img src="Imagenes/Logos/logo_github.png" width="50">
    <img src="Imagenes/Logos/Logo_Docker.jpg" width="50">
    <img src="Imagenes/Logos/Logo-Vmware.png" width="50">
    <img src="Imagenes/Logos/Logo-Linux.png" width="50">
  </p>
</div>

![Portada del proyecto](Imagenes/Portada-Proyecto.png)

<div align="center">

**Creador del proyecto**

*Daniel Blázquez Marín*

**Ciclo Formativo de Grado Superior**

*2.º Administración de Sistemas Informáticos en Red (ASIR)*

**Módulo: Implantación de Aplicaciones Web**

*Desarrollo, despliegue y administración de aplicaciones web.*

</div>

# Instalación de WordPress con Docker
En este proyecto, se va a instalar y configurar Wordpress mediante Docker y Docker compose. Posteriormente se creará una página web y se le hará implementaciones.

## Configuraciones previas al proyecto

### Configuración de red en el hipervisor (VMware Workstation Pro 26H1)
En este apartado, se mencionará la configuración a realizar en el hipervisor de virtualización denominado VMware Workstation Pro.


```bash
sudo ufw status
```
## Proyecto a realizar

### Introducción

#### Arquitectura a montar
Durante dicho proyecto, se va a realizar y levantar los siguientes contenedores interconectados dentro de una misma red interna de Docker.
* **MySQL(db)**: El sistema gestor de bases de datos donde se guardarán las tablas de WordPress.
* **WordPress(wordpress)**: El servidor web Apache con PHP y la aplicación WordPress.
* **phpMyAdmin(phpmyadmin)**: Interfaz web para administrar y comprobar visualmente la base de datos MySQL.

### Pasos a realizar
#### Instalación de Docker Engine y Docker Compose

##### Actualizar repositorios e instalar dependencias previas
Preparar el sistema para descargar repositorios seguros
```bash
sudo apt update && sudo apt install -y ca-certificates curl
```
*Verificación*: La terminal termina de instalar los paquetes sin errores en rojo y devuelve el cursor.

##### Añadir la clave GPG oficial y el repositorio de Docker: Registrar el origen oficial de Docker en Ubuntu:
```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo 
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu
$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | 
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
*Verificación*: Se muestra una línea limpia terminada en **noble stable** sin mensajes de fallo.

##### Instalar Docker Engine y plugin Compose
Actualizar la lista con el nuevo repositorio e instalar todos los paquetes de Docker.
```bash
sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
*Verificación*: Tras completar la descarga e instalación (unos 30 segundos), recuperas el control de la terminal.

###### (Opcional) Configurar permisos para usar Docker sin ```sudo``` y comprobar versiones
```bash
# Configurar permisos de Docker para usar sin sudo
sudo usermod -aG docker $USER && newgrp docker
# Comprobar la versión de Docker instalada en el sistema
docker --version
docker compose version
```
*Verificación*: La terminal imprime los números de versión tanto de ```Docker --version``` como de ```Docker Compose version``` sin ningún error de permisos (permission denied).

#### Preparación de la carpeta de trabajo
Crear un directorio limpio para alojar los archivos de configuración del proyecto y acceder a él.
```bash
# Crear directorio
mkdir wp-docker-mysql
# Acceder al directorio
cd wp-docker-mysql
```
*Verificación*: El cursor de la terminal te situará dentro de ```~/wp-docker-mysql$```.

#### Creación del archivo de variables de entorno (.env) con las credenciales del aula
Dentro de la carpeta ```wp-docker-mysql/```, crear un archivo oculto llamado .env (puedes usar nano .env o tu editor de código) y pegar las siguientes credenciales de aula:

```env
DB_NAME=wpdb
DB_USER=wp
DB_PASSWORD=Wp!2026
DB_ROOT_PASSWORD=Root!2026
# Nota: Guarda el archivo. Docker Compose leerá estas variables automáticamente para configurar tanto MySQL como WordPress y phpMyAdmin.
```
#### Creación de un archivo ```docker-compose.yaml``` (MySQL 8.0 + WordPress + phpMyAdmin)
En la misma carpeta ```wp-docker-mysql/```, crear el archivo ```docker-compose.yml``` con el siguiente contenido para MySQL:
```yaml
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
    restart: unless-stopped

  wordpress:
    image: wordpress:latest
    depends_on:
      - db
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_NAME: ${DB_NAME}
      WORDPRESS_DB_USER: ${DB_USER}
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD}
    volumes:
      - wp_data:/var/www/html
    restart: unless-stopped

  phpmyadmin:
    image: phpmyadmin:latest
    depends_on:
      - db
    ports:
      - "8081:80"
    environment:
      PMA_HOST: db
      PMA_USER: ${DB_USER}
      PMA_PASSWORD: ${DB_PASSWORD}
    restart: unless-stopped

volumes:
  db_data:
  wp_data:
```
*Verificación*: Ejecutar ```docker compose config``` para validar que el **YAML** es correcto y que Docker Compose lee bien las variables del **.env**.

##### Explicación los contenedores del arhivo ```docker-compose.yaml```
* **db**: Descarga la imagen oficial de mysql:8.0, crea la base de datos wpdb y el usuario wp usando las variables del .env              (fíjarse en el prefijo MYSQL_ en lugar de otro por ejemplo MARIADB_).
* **wordpress**: El contenedor se conecta al servicio db por el puerto interno 3306 y publica la web en el puerto 8080 del equipo informático.
* **phpmyadmin**: El contenedor se conecta a db y expone el gestor web en el puerto 8081.
* **volumes**: Crea los volúmenes persistentes db_data y wp_data para que los datos no se pierdan si se apagan o reinician los                contenedores.

#### Descargar las imágenes y levantar los contenedores del archivo ```docker-compose.yaml```
Desde la terminal (asegurándote de estar dentro de ```wp-docker-mysql/```), descargar las imágenes y arrancar los servicios en segundo plano:
```bash
# Levantar los contenedores del archivo docker-compose.yaml
docker compose up -d
```
*Verificación*: **Docker descargará mysql:8.0, wordpress:latest y phpmyadmin:latest y finalizará mostrando Started** para los tres servicios.

Después, comprobar que los tres contenedores están activos y obtener la IP de la máquina:
```bash
# Comprobar los contenedores Docker activos en sistema
docker compose ps
# Comprobar las interfaces virtuales creadas
ip a / ip addr show
```

En la tabla de contenedores, en la columna STATUS se debe visualizar que db, wordpress y phpmyadmin figuran como Up o running. Debajo aparecerá la dirección IP local (por ejemplo 192.168.1.X en la interfaz ens33). Esperar unos 20 segundos para que MySQL 8 termine su inicialización inicial y ya se podrá abrir http://localhost:8080 (WordPress) y http://localhost:8081 (phpMyAdmin) en el navegador. (*Nota: MySQL 8 puede tardar entre 15 y 30 segundos la primera vez en inicializar los archivos internos de la base de datos*).

#### Completar el asistente de instalación de WordPress

##### Requisitos
* **Configurar la tarjeta de red de la máquina virtual en Adaptador Puente (con Modo promiscuo: Permitir todo   si     usas portátil por Wi-Fi) antes de levantar los contenedores, en caso de emplear el hipervisor denominado   VirtualBox.**

* Escribir explícitamente **http://** en el navegador (y no https://) al entrar por IP.

Una vez mencionados los requisitos previos para completar el asistente de instalación de WordPress, realizar los siguientes pasos a mencionar.

Abrir el navegador web y entrar en la dirección de WordPress:
* **En el propio equipo**: En la pestaña del navegador http://localhost:8080 / http://127.0.0.1:8080, seleccionar el idioma deseado y pulsar Continuar.
*  **En caso de querer unirse desde otro equipo del edificio corporativo (LAN)**: http://TU_IP_LOCAL:8080 (Se puede averiguar la dirección IP con ```ip a``` en la terminal de Linux o ```ipconfig``` en el Símbolo del sistema de Windows).

##### (Ejemplo) Completar el asistente inicial con los siguientes datos:
 1. Idioma: Español
 2. Título del sitio: Práctica IAW - Daniel
 3. Nombre de usuario: wpadmin-danielblazquez
 4. Contraseña: Generar o escribir una contraseña
 5. Correo electrónico: alumno@aula.local

Posteriormente, hacer clic en Instalar WordPress y acceder al Escritorio con las credenciales introducidas anteriormente.

##### Verificación mínima del entorno
Para comprobar que todo funciona correctamente:
1. **En WordPress publicar una entrada de prueba**: Dirigirse al menú lateral Entradas > Añadir nueva, crear una entrada titulada *Hola mundo 2*, añadir un párrafo breve, y hacer clic en Publicar (dos veces si pide confirmación).

*Verificación*: Abrir http://localhost:8080 en una nueva pestaña (o hacer clic en el título del sitio arriba a la izquierda) y comprobar que la entrada *Hola mundo 2* aparece en la portada pública.

3. **Verificar la base de datos en phpMyAdmin**: Abrir http://localhost:8081 en otra pestaña. Iniciar sesión con usuario wp y contraseña Wp!2026. En el panel izquierdo, desplegar la base de datos wpdb y verificar que se han creado automáticamente todas las tablas de WordPress (wp_posts, wp_users, wp_options, etc.) y en el cuadro Servidor de base de datos de la derecha figura la versión MySQL 8.0.

4. **Comprobar acceso desde la red corporativa (LAN)**: Desde el navegador del equipo anfitrión (fuera de la máquina virtual) o desde otro PC de la misma red, entrar en http://TU_IP_LOCAL:8080 usando la IP que se obtuvo con ```ip a``` en la terminal de Linux o ```ipconfig``` en Windows.

*Verificación*: Carga la portada pública de tu WordPress mostrando la entrada *Hola mundo 2*.

#### Resolución de problemas típicos
En este apartado, se mencionará los problemas que se suelen generar de forma general al realizar la instalación, configuración y comprobación de instalación.
* **El puerto 8080 ya está ocupado**: Cambiar "8080:80" por "8082:80" en el archivo docker-compose.yml y aplicar el cambio ejecutando:
```bash
# Dar de baja los contenedores Docker en el sistema
docker compose down
# Dar de alta los contenedores Docker en el sistema en segundo plano
docker compose up -d
```
* **Error al establecer una conexión con la base de datos**: Es habitual en los primeros segundos tras arrancar mysql:8.0 porque el motor tarda un poco más que MariaDB en estar listo. Esperar 20 segundos y recarga la página. Si persiste, revisar que el contenedor db esté en ejecución (docker compose ps) y que WORDPRESS_DB_HOST sea db:3306.
* **Reinstalar toda la práctica desde cero (borrando datos)**:
```bash
# Dar de baja los contenedores Docker en el sistema borrando la información contenida en su interior
docker compose down -v
# Dar de alta los contenedores Docker en el sistema en segundo plano
docker compose up -d
```
*(El parámetro -v elimina automáticamente los volúmenes db_data y wp_data asociados al proyecto).*
