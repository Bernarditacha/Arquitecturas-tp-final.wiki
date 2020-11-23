### Agenda viajes

***

> **Tecnologias utilizadas**

* **Front-end:** Angular v9
* **Back-end:** Java V11. Spring Boot V2
* **Base de Datos:** MySQL

***
***

> **Información relevante para levantar localmente el proyecto**

* **Agenda viajes:** localhost:8080
* **Usuarios:** localhost:8085
* **Cliente:** [AgendaViajes](https://arquiwebtpfinal-2acaa.web.app/registration-login)

***
***
> **Decisiones de implementación**

Para comenzar con el desarrollo del sistema web, en primera instancia, se tomo la decisión de crear una base de datos MySQL con las tablas que cumplieran con los requerimientos detallados. Acto seguido, se llevo a cabo la creación de un microservicio para manipular los Usuarios de la aplicación y un servicio para la manipulación de los Viajes con sus respectivos planes. En cada servicio se crearon las entidades involucradas y la obtención de los datos se lleva a cabo a través de controladores rest quienes se encargan de posibilitar la obtención, creación, edición y eliminación de datos en la base de datos mediante repositorios, definidos, producto de la utilización del patrón repository.

A continuación se provee la documentación de los controladores involucrados:
* [Viaje controller](http://localhost:8080/swagger-ui/#/viaje-controller)
* [Hotel controller](http://localhost:8080/swagger-ui/#/hotel-controller)
* [Vuelo controller](http://localhost:8080/swagger-ui/#/vuelo-controller)
* [Usuario controller](http://localhost:8080/swagger-ui/#/usuarios)
***
***

> **Vistas**

*Vistas de modulos o estaticas*
1. [Modulos basados en clases](https://app.lucidchart.com/lucidchart/3e10f7d9-8211-49aa-983e-6ea4d4428ab4/edit?shared=true&page=0_0#?folder_id=home&browser=icon)
2. [Modulos basados en packages](https://app.lucidchart.com/lucidchart/invitations/accept/ff960e98-0bb2-40d8-b455-a075d0ade74b)

*Vistas de componente y conectores*

1. [C&C](https://app.lucidchart.com/lucidchart/invitations/accept/e9538bc7-a3d9-4cda-8a57-ea1534b6a40f)
2. [C&C](https://app.lucidchart.com/lucidchart/18e2107e-6019-4a15-9e34-22e371fd2aa5/edit?page=0_0#?folder_id=home&browser=icon)
***
