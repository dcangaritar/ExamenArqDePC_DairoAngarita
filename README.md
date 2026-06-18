# Examen Final - Despliegue Automatizado

## Objetivo del Proyecto
Diseñar, versionar, desplegar y eliminar de forma automatizada una máquina virtual en AWS utilizando CloudFormation y flujos de trabajo en GitHub Actions.

## Tecnologías Utilizadas
* **AWS CloudFormation** (Infraestructura como Código)
* **GitHub Actions** (CI/CD / Automatización)
* **AWS EC2** (Cómputo en la nube con Amazon Linux)
* **Apache HTTP Server** (Servidor Web)

## Funcionalidad de Deploy
El workflow de despliegue valida la plantilla de CloudFormation y lanza el Stack en AWS, configurando la red y arrancando el servidor Apache con el sitio web mediante UserData.

## Funcionalidad de Destroy
El workflow de destrucción borra el Stack de manera integral, asegurando la eliminación inmediata de todos los recursos aprovisionados para mitigar costos.

## Objetivo del Template EC2 Creado
Definir de manera declarativa una instancia EC2 asociada a un Security Group con el puerto 80 (HTTP) abierto para permitir que cualquier usuario visualice la página web generada por el script de inicialización.