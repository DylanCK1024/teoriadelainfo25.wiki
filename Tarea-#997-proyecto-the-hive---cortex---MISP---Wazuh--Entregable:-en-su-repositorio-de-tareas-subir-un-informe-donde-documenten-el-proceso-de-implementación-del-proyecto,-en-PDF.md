En este proyecto se documenta la implementación de un stack de ciberseguridad utilizando TheHive, Cortex, MISP y Wazuh sobre Docker Compose en Windows 11, orientado a un entorno de pruebas y con preparación para producción futura.

⸻

### 1. Introducción

Este documento describe paso a paso la instalación, configuración, pruebas y despliegue de la plataforma integrada, explicando cómo cada componente interactúa y cómo se aseguraron los datos y servicios.


### 1.1 Objetivos del Proyecto

	•	Desplegar una plataforma unificada de gestión de incidentes.
	•	Configurar TheHive como gestor central de casos de seguridad.
	•	Integrar Cortex para análisis automatizado de observables (IPs, dominios, hashes, URLs).
	•	Preparar la arquitectura para futuras integraciones con MISP y Wazuh.
	•	Documentar todo el proceso para referencia y mantenimiento.

El entorno de pruebas incluye:

Componente Versión Función Principal
TheHive 5.5.2-1 Gestión de incidentes de seguridad

Cortex 3.1.8-1 Análisis automatizado de observables

Elasticsearch 7.17.28 Motor de indexación y búsqueda

Cassandra 4.1.8 Base de datos principal de TheHive

Nginx 1.27.5 Proxy reverso y terminación SSL


Se emplearon contenedores Docker para simular un entorno de producción seguro y escalable.

	•	Plataforma SIRP de código abierto para gestionar incidentes de seguridad.
	•	Funciones principales: gestión de casos, seguimiento de tareas, colaboración en equipo y conexión con analizadores externos.
	•	Versión: 5.5.2-1
	•	Puerto: 9000
	•	URL: http://localhost:9000/thehive


## 2. Componentes Principales

### 2.1 TheHive

	•	Plataforma SIRP de código abierto para gestionar incidentes de seguridad.
	•	Funciones principales: gestión de casos, seguimiento de tareas, colaboración en equipo y conexión con analizadores externos.
	•	Versión: 5.5.2-1
	•	Puerto: 9000
	•	URL: http://localhost:9000/thehive


### 2.2 Cortex

	•	Motor de análisis de observables automatizado.
	•	Funciones: analizar IPs, dominios, hashes, URLs; integración con inteligencia de amenazas; ejecución de analyzers y responders; API REST para TheHive.
	•	Versión: 3.1.8-1
	•	Puerto: 9001
	•	URL: http://localhost:9001/cortex

### 2.3 Elasticsearch

	•	Motor de búsqueda y análisis distribuido.
	•	Funciones: indexación de datos de TheHive y Cortex, búsqueda rápida, almacenamiento de logs.
	•	Versión: 7.17.28
	•	Modo: single-node con autenticación habilitada


### 2.4 Cassandra

	•	Base de datos NoSQL distribuida.
	•	Funciones: almacenamiento de casos y observables, alta disponibilidad, consistencia eventual.
	•	Versión: 4.1.8
	•	Configuración: cluster de un nodo con autenticación

	•	Base de datos NoSQL distribuida.
	•	Funciones: almacenamiento de casos y observables, alta disponibilidad, consistencia eventual.
	•	Versión: 4.1.8
	•	Configuración: cluster de un nodo con autenticación

### 2.5 Nginx

	•	Proxy reverso y servidor web seguro.
	•	Funciones: redirigir tráfico a TheHive/Cortex, terminación SSL, balanceo de carga.
	•	Versión: 1.27.5
	•	Certificados: autofirmados para pruebas

## 3. Arquitectura e Integración

### 3.1 Diagrama de Arquitectura

[Internet] 
    |
    v
[Nginx Proxy (443)] 
    |
    +-- TheHive (9000)
    |       |
    |       +-- Cassandra (9042)
    |       +-- Elasticsearch (9200)
    |
    +-- Cortex (9001)
            |
            +-- Elasticsearch (9200)


### 3.2 Flujo de Datos

	•	Acceso externo: Usuarios via HTTPS en Nginx.
	•	Enrutamiento: Nginx dirige tráfico a TheHive o Cortex.
	•	Almacenamiento: TheHive usa Cassandra.
	•	Indexación: TheHive y Cortex usan Elasticsearch.
	•	Análisis: Cortex procesa observables y devuelve resultados a TheHive.


### 3.3 Red Docker

	•	Nombre: testing_thehive-cortex-network
	•	Tipo: Bridge network
	•	Resolución DNS automática entre contenedores

## 4. Implementación Paso a Paso

### 4.1 Requisitos Previos

Hardware mínimo recomendado:
	•	CPU: 4 vCPUs
	•	RAM: 8 GB
	•	Almacenamiento: 20 GB libres
	•	Windows 11 Pro

Software:
	•	Docker Desktop 28.0.1
	•	Docker Compose v2.33.1-desktop.1
	•	PowerShell 5.1+
	•	Git

### 4.2 Instalación

Preparación del Repocitorio: 

git clone https://github.com/StrangeBeeCorp/docker.git
cd docker/testing
docker --version
docker compose version

Variables de entorno (.env): configuradas para servicios, rutas, credenciales y versiones de contenedores.

	•	TheHive y Cortex: configurados index.conf y secret.conf con conexión a Elasticsearch y claves secretas.

SSL: certificados autofirmados para Nginx.
Permisos: configurados con icacls para Elasticsearch en Windows.

### 4.3 Despliegue

docker compose up -d

Servicios desplegados:
	•	Elasticsearch, Cassandra, TheHive, Cortex y Nginx iniciados correctamente.
	•	Verificación: docker compose ps y consultas HTTP/HTTPS.

<img width="1030" height="813" alt="DESPLIEGUE DOCKER" src="https://github.com/user-attachments/assets/98a580d2-aa70-4193-b04e-3e35916aaf24" />

## 5. Pruebas y Validación

### 5.1 Conectividad

	•	Servicio     URL                            Puerto  Estado  Tiempo

	•	TheHive  http://localhost:9000/thehive       9000      ✅      <1s
	•	Cortex   http://localhost:9001/cortex.       9001     ✅     <1s
	•	Nginx    https://localhost.                  443      ✅     <1s


### 5.2 Bases de Datos

	•	Elasticsearch: Healthy, índices listos
	•	Cassandra: Healthy, keyspace TheHive configurado

### 5.3 Logs

6. Configuración Post-Instalación

	•	Crear usuarios y organizaciones en TheHive y Cortex.
	•	Integrar Cortex con TheHive vía API REST.

<img width="1328" height="691" alt="LOGINTHEHIVE" src="https://github.com/user-attachments/assets/5cec7f90-4719-4d0b-b89b-4d49dd6aaddb" />

<img width="1328" height="691" alt="LOGINCORTEX" src="https://github.com/user-attachments/assets/7eaad7a9-ca75-4581-92f5-20a6d5e48e26" />


## 7. Gestión y Mantenimiento
	•	Comandos para iniciar, detener, reiniciar servicios y revisar logs con Docker Compose.
	•	Scripts de backup y restore: ./scripts/backup.sh, restore.sh, reset.sh.



## 8. Seguridad
	•	Autenticación en Elasticsearch y Cassandra
	•	Claves secretas para TheHive y Cortex
	•	SSL/TLS configurado en Nginx
	•	Red aislada para contenedores

Recomendaciones: contraseñas fuertes, certificados válidos, firewall, logging centralizado.


## 9. Preparación para MISP y Wazuh
	•	Conectores en TheHive y APIs REST para MISP
	•	Forwarding de logs de Wazuh a Elasticsearch
	•	Preparación de reglas para escalado automático de incidentes


## 10. Troubleshooting
	•	Rutas completas para TheHive (/thehive)
	•	Certificados autofirmados para Nginx
	•	Permisos correctos en Windows
	•	Verificación de red entre contenedores
	•	Logs disponibles para diagnóstico


## 11. Conclusiones
	•	Despliegue exitoso de todo el stack de seguridad
	•	Servicios operativos y accesibles
	•	Seguridad básica implementada
	•	Arquitectura escalable y preparada para producción



