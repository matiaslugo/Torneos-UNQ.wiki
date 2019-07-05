# Casos de Uso

## Visualización Pagina Principal

### Sistema

En el home de la aplicación, el sistema mostrara a cualquier usuario (no es necesario que se loguee), la informacion sobre el torneo actuales. Resultados de los partidos, tabla de posiciones, etc.

## ABM Jugadores

### Usuario

El usuario, con el rol "Admin" u "Organizador",podra editar la información de los jugadores y crear nuevos para el equipo mencionado.

### Sistema

El sistema en el menu "Equipos",cuando  el usuario presione el boton "Ver Plantilla", mostrara la lista de jugadores y los datos de los mismos.

## Seguridad a la Web

### Usuario

El usuario va a poder generar distintos roles para el uso de la aplicación.

### Sistema

El sistema debera tener securizadas los servicios del backend para que no sean utilizados por cualquier persona ajena a los administradores de la web. 

Por este motivo se implementarar distintos roles con Spring Security para asegurar las peticiones cruciales.

## Diagrama de casos de uso

![Screenshot](https://github.com/matiaslugo/Torneos-UNQ/blob/master/Diagrama%20Casos%20de%20Uso%20Entrega%202.jpg)
   