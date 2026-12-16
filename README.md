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

### Arquitectura a montar
Durante dicho proyecto, se va a realizar y levantar los siguientes contenedores interconectados dentro de una misma red interna de Docker.
* **MySQL(db)**: El sistema gestor de bases de datos donde se guardarán las tablas de WordPress.
* **WordPress(wordpress)**: El servidor web Apache con PHP y la aplicación WordPress.
* **phpMyAdmin(phpmyadmin)**: Interfaz web para administrar y comprobar visualmente la base de datos MySQL.

### Pasos a realizar
#### Instalación de Docker Engine y Docker Compose
##### Actualizar repositorios e instalar dependencias previas
Preparar el sistema para descargar repositorios seguros
```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo 
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu
$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | 
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
*Verificación*: Se muestra una línea limpia terminada en ```noble stable``` sin mensajes de fallo.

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
