# Kallpa Garage

Plataforma web académica para la gestión integral de un taller mecánico inteligente.

## Objetivo

Construir un sistema distribuido basado en microservicios que permita gestionar clientes, vehículos, citas, asistencia mecánica en ruta, órdenes de servicio, inventario, compras, ventas, pagos y comprobantes electrónicos.

## Alcance académico

Este proyecto se desarrolla con fines educativos y universitarios.

- Los usuarios y empresas utilizados serán ficticios.
- Las credenciales serán exclusivamente de prueba.
- Los pagos se probarán mediante ambientes sandbox.
- La facturación electrónica utilizará el ambiente de pruebas correspondiente.
- No se almacenarán certificados, contraseñas ni claves reales en GitHub.

## Tecnologías previstas

- Java 21
- Spring Boot
- Spring Data JPA
- PostgreSQL
- Flyway
- Springdoc OpenAPI y Swagger
- Spring Boot Actuator
- Angular
- Docker y Docker Compose
- Keycloak
- Spring Cloud
- Apache Kafka
- Git y GitHub

## Arquitectura

Kallpa Garage se desarrollará progresivamente mediante microservicios independientes.

El primer microservicio será `cliente-vehiculo-ms`, encargado de administrar clientes y sus vehículos.

La facturación electrónica será consumida mediante una API SUNAT externa y reutilizable, desarrollada como un proyecto independiente.

## Estado

Proyecto en etapa inicial de planificación y configuración.
