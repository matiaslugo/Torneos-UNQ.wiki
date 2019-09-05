# Requerimientos Previos

* Java 8 (OpenJDK 8)
* Apache Maven 3.6.1
* NodeJs (Ultima Versión)
* MySql

### Instalar Java 8

`sudo apt update `

`sudo apt install apt-transport-https ca-certificates wget dirmngr gnupg software-properties-common`

`wget -qO - https://adoptopenjdk.jfrog.io/adoptopenjdk/api/gpg/key/public | sudo apt-key add -`

`sudo add-apt-repository --yes https://adoptopenjdk.jfrog.io/adoptopenjdk/deb/`

`sudo apt update`

`sudo apt install adoptopenjdk-8-hotspot`

`java -version`

### Instalar Apache Maven

`sudo apt update`
`sudo apt install maven`
`mvn -version`

### Instalar NodeJs

`sudo apt-get install curl software-properties-common`

`curl -sL https://deb.nodesource.com/setup_12.x | sudo bash -`

`sudo apt-get install nodejs`


### Instalar Mysql

`sudo apt update`

`wget https://dev.mysql.com/get/mysql-apt-config_0.8.13-1_all.deb`

`sudo dpkg -i mysql-apt-config_0.8.13-1_all.deb`

Luego de chequear que se instalara MySql Server & Cluster, seleccionar del menu la opción "Ok".

`sudo apt update`

`sudo apt install mysql-server`

# Procedimiento de Instalación

## Crear la base de datos

Crear en el motor de MySql una base de datos, con el nombre **torneo_unq**.

`>> CREATE DATABASE torneo_unq;`

## Levantar Backend

* Clonar el repositorio desde https://github.com/matiaslugo/TorneosUNQ-Backend.git.
* Abrir una terminal y posicionarse dentro de la carpeta TorneosUNQ-Backend y ejecutar el siguiente comando **mvn spring-boot:run**.

## Levantar Cliente

* Clonar el repositorio desde https://github.com/VictorQAC/torneos-unq-frontend.git.
* Abrir una terminal y posicionarse dentro de la carpeta torneos-unq-frontend y ejecutar los siguientes comandos:
 
  **npm install**.

  **npm start**.

* Ingresar desde un navegador a la dirección localhost:3000 para verificar que la aplicación esta funcionando.