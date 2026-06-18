# Examen Final - Arquitectura de Computadores

## 🎯 Objetivo del Proyecto
El objetivo principal de este proyecto es diseñar, versionar, desplegar y eliminar de manera completamente automatizada una infraestructura virtualizada en la nube de AWS utilizando **CloudFormation** y pipelines de CI/CD con **GitHub Actions**. Asimismo, se implementan buenas prácticas de control de versiones mediante **Git Flow** y metodologías de trabajo colaborativo.

## 🛠️ Tecnologías Utilizadas
* **Proveedor de Nube:** Amazon Web Services (AWS)
* **Infraestructura como Código (IaC):** AWS CloudFormation
* **Orquestador de CI/CD:** GitHub Actions
* **Control de Versiones:** Git & GitHub (Bajo la estrategia Git Flow)
* **Servidor Web Local:** Apache HTTP Server (`httpd`)
* **Frontend Base:** HTML5 / CSS3 / JavaScript

## ⚙️ Funcionalidad de los Workflows

### 1. Deploy (`deploy.yml`)
Este workflow está automatizado para ejecutarse o dispararse de forma manual (`workflow_dispatch`). Se encarga de las siguientes fases secuenciales:
* **Validación:** Analiza la estructura sintáctica del template de CloudFormation para mitigar errores previos al aprovisionamiento.
* **Autenticación:** Configura de manera segura las credenciales de AWS mediante los Secrets del repositorio.
* **Despliegue:** Ejecuta el comando de creación/actualización del Stack en CloudFormation, aprovisionando los recursos definidos sin interrumpir si no existen cambios nuevos.

### 2. Destroy (`destroy.yml`)
Este workflow se ejecuta de forma manual mediante interacción directa en la interfaz de GitHub (`workflow_dispatch`). Su función es:
* **Limpieza Absoluta:** Borrar por completo el Stack de CloudFormation asociado al proyecto.
* **Remoción:** Eliminar de manera segura la instancia EC2 y sus grupos de seguridad vinculados, garantizando un control estricto del presupuesto y evitando costes imprevistos o adicionales en la plataforma AWS.

## 🖥️ Objetivo del Template EC2 Creado
El archivo de configuración `template/ec2.yaml` tiene como finalidad inicializar un entorno web funcional y aislado. Describe la creación de los siguientes recursos de infraestructura:
* **AWS::EC2::Instance:** Despliega una máquina virtual basada en la arquitectura oficial de Amazon Linux.
* **AWS::EC2::SecurityGroup:** Configura un grupo de seguridad que abre explícitamente el tráfico entrante sobre el **Puerto 80 (HTTP)** para admitir peticiones públicas web y el **Puerto 22 (SSH)** para administración.
* **UserData:** Incorpora instrucciones automatizadas a nivel de sistema operativo para actualizar repositorios, instalar y arrancar el servidor Apache (`httpd`), recopilar dinámicamente los metadatos de la instancia (ID, IP Pública y Zona de Disponibilidad) e inyectar un archivo `index.html` personalizado que renderiza los datos estudiantiles del examen.