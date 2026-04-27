# Informe de Práctica: Persistencia de Datos en PostgreSQL
## 1. Titulo

Análisis del comportamiento de persistencia y gestión de volúmenes en contenedores PostgreSQL.

## 2. Tiempo de duración

60 minutos 

## 3. Fundamentos:

El ecosistema de Docker opera bajo el principio de efimeridad. Un contenedor está diseñado para ser una unidad de ejecución temporal cuando un contenedor se detiene y se elimina, toda la información escrita en su capa de lectura/escritura se destruye de forma irreversible. Este comportamiento es ideal para aplicaciones sin estado (stateless), pero representa un riesgo crítico para sistemas de gestión de bases de datos como PostgreSQL.

Para resolver esta limitación Docker implementa el concepto de Volúmenes. Un volumen es un directorio o archivo alojado en el sistema de archivos del host, pero que se monta dentro del contenedor en una ruta específica. A diferencia de la capa interna del contenedor, los volúmenes existen independientemente de su ciclo de vida, permitiendo que los datos sobrevivan a reinicios, eliminaciones o actualizaciones de la imagen.

![Arquitectura de Volúmenes vs Almacenamiento Efímero](img/docker.png)

En esta práctica, exploramos la ruta crítica de PostgreSQL en Linux: /var/lib/postgresql. Al mapear esta ruta a un volumen persistente, garantizamos que el motor de base de datos escriba sus archivos de configuración, tablas y registros directamente en el almacenamiento del host. Además, abordamos el mapeo de puertos, una técnica esencial para evitar conflictos cuando el sistema anfitrión ya posee una instancia del servicio (como un Postgres local en el puerto 5432), permitiendo la coexistencia de múltiples entornos aislados mediante la redirección de tráfico hacia puertos alternativos.

![Explicacion de mapeo de puertos](img/puertos.png)

## 4. Conocimientos previos.
   
Para realizar esta práctica el estudiante necesitó:

- Conceptos de persistencia y almacenamiento volátil.

- Gestión de puertos y resolución de conflictos.

- Comandos de administración de Docker CLI (run, rm, logs, volume).

- Lenguaje SQL básico y uso de clientes de base de datos (TablePlus).

## 5. Objetivos a alcanzar
   
- Diferenciar el comportamiento de los datos con y sin el uso de volúmenes.

- Resolver conflictos de red entre servicios locales y contenedorizados.

- Implementar volúmenes para asegurar la integridad de la información en PostgreSQL.
  
## 6. Equipo necesario:
  
- Computador con Windows / Docker Desktop (WSL2).

- TablePlus instalado.

- Terminal de comandos (CMD o PowerShell).

## 7. Material de apoyo.
   
- Documentación de Docker: Use volumes

- Guía oficial de la imagen Postgres en Docker Hub.
  
## 8. Procedimiento

Paso 1: Pruebas de volatilidad - Se desplegó un contenedor PostgreSQL llamado server_db1 en el puerto 5431. Se creó la base de datos test con la tabla customer y se insertó un registro para verificar el almacenamiento efímero tras eliminar y recrear el contenedor.

Paso 2: Gestión de volúmenes - Se creó un volumen persistente en el host mediante el comando docker volume create pgdata_final, con el fin de asegurar un espacio de almacenamiento independiente del ciclo de vida del contenedor.

Paso 3: Configuración de persistencia - Se desplegó el contenedor server_db2 asociando el volumen creado a la ruta interna /var/lib/postgresql. Se utilizó el puerto 5434 para evitar conflictos con el servicio de base de datos local del sistema anfitrión.

Paso 4: Manipulación de datos - Se estableció conexión mediante TablePlus para crear nuevamente la base de datos test y la tabla customer. Se insertó información específica para validar que los datos se escribieran correctamente en el volumen vinculado.

Paso 5: Verificación de persistencia - Se procedió a detener y eliminar el contenedor server_db2. Posteriormente, se volvió a ejecutar el contenedor usando el mismo volumen y se comprobó mediante el administrador de base de datos que la información permanecía intacta.

Figura 1-1. Diagrama de la práctica.

<div align="center">
  <img src="img/diagrama.svg" alt="Figura 1-1" width="800"/>
  <p><b>Figura 1-1. Diagrama de flujo: Host <-> Contenedores Nginx.</b></p>
</div>

## 9. Resultados esperados:
    
Los resultados obtenidos al finalizar la práctica son los siguientes:

- Confirmación de Volatilidad: Se demostró que, sin el uso de volúmenes, el borrado del contenedor implica la pérdida total de la base de datos test, validando el concepto de almacenamiento efímero.

![Base de datos vacia](img/evidencia1.png)

- Persistencia de Datos: Se validó que el uso de volúmenes gestionados permite que la información de las tablas y registros sobreviva a la destrucción del contenedor, facilitando la continuidad del servicio.

![Base de datos con volumen en docker](img/evidencia2.png)

- Resolución de Conflictos de Red: Se logró la coexistencia exitosa de múltiples instancias de bases de datos en la misma máquina mediante el remapeo de puertos (5431, 5434), evitando colisiones con el servicio local.

![Captura de localhost 8090](img/evidencia3.png)

- Diagnóstico y Trazabilidad: Se utilizó el flujo de logs de Docker para identificar errores de compatibilidad en la estructura de directorios de Postgres 18+, permitiendo corregir la ruta de montaje del volumen en tiempo real.

## 10. Bibliografía
    
- Docker Inc. (2026). Use volumes. Docker Documentation. https://docs.docker.com/storage/volumes/

- Docker Inc. (2026). Postgres - Official Image. Docker Hub. https://hub.docker.com/_/postgres

- PostgreSQL Global Development Group. (2026). PostgreSQL 17.0 Documentation: Chapter 19. Server Setup and Operation. PostgreSQL. https://www.postgresql.org/docs/current/runtime.html

- Joyent. (2026). Container Best Practices: Persistence and Data Management. Docker Engineering Blog. https://www.docker.com/blog/container-best-practices-data-management/
