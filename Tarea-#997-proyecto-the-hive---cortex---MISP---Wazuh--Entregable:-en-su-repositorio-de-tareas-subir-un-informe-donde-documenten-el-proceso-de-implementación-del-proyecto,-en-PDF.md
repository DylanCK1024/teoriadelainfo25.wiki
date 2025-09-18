En este proyecto se documenta la implementación de un stack de ciberseguridad utilizando TheHive, Cortex, MISP y Wazuh sobre Docker Compose en Windows 11, orientado a un entorno de pruebas y con preparación para producción futura.

⸻

1. Introducción

Este documento describe paso a paso la instalación, configuración, pruebas y despliegue de la plataforma integrada, explicando cómo cada componente interactúa y cómo se aseguraron los datos y servicios.

<details>
<summary>1.1 Objetivos del Proyecto</summary>

	•	Desplegar una plataforma unificada de gestión de incidentes.
	•	Configurar TheHive como gestor central de casos de seguridad.
	•	Integrar Cortex para análisis automatizado de observables (IPs, dominios, hashes, URLs).
	•	Preparar la arquitectura para futuras integraciones con MISP y Wazuh.
	•	Documentar todo el proceso para referencia y mantenimiento.

<details>
<summary>1.2 Alcance</summary>
Componente
Versión
Función Principal
TheHive
5.5.2-1
Gestión de incidentes de seguridad
Cortex
3.1.8-1
Análisis automatizado de observables
Elasticsearch
7.17.28
Motor de indexación y búsqueda
Cassandra
4.1.8
Base de datos principal de TheHive
Nginx
1.27.5
Proxy reverso y terminación SSL



