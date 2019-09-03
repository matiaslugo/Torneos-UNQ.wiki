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

`sudo apt update`

`sudo apt install mysql-server`

# Procedimiento de Instalación

## Crear la base de datos

Crear en el motor de MySql una base de datos, con el nombre **torneo_unq**.
