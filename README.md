Huella Solidaria – Backend

Backend del proyecto Huella Solidaria, encargado de exponer los servicios REST para gestionar productos, usuarios, fundaciones y donaciones. Está desarrollado en Java utilizando Maven como sistema de construcción.

Tecnologías utilizadas

Java (versión configurable vía Maven)

Maven – manejo de dependencias y build del proyecto

Framework Java server-side (configurable según pom.xml)

Base de datos relacional o NoSQL (configurar en application.properties / variables de entorno)

API REST – endpoints para productos, usuarios, fundaciones, donaciones, etc.

(Opcional) Seguridad / Autenticación / Middleware según configuración del proyecto

Requisitos previos

Java SDK instalado (versión compatible definida en pom.xml)

Maven instalado (o usar wrapper incluido)

Base de datos configurada y accesible

Variables de entorno / configuración (URL de base de datos, credenciales, puertos, etc.)

Instalación y ejecución

1. Clonar el repositorio:

git clone https://github.com/LarviNa/backend-web

2. Entrar al directorio del proyecto:

cd backend-web

3. Configurar la base de datos y otros parámetros en application.properties (o variables de entorno)

4. Construir el proyecto con Maven:

mvn clean install


5. Ejecutar la aplicación:

mvn spring-boot:run   # o el comando definido en el proyecto  


Estructura principal del proyecto

/src
 ├── main/
 │    ├── java/          # Clases Java (controladores, servicios, modelos, repositorios)
 │    └── resources/     # Configuraciones, archivos de propiedades
 └── test/                # Tests unitarios (si están definidos)
pom.xml                   # Configuración de dependencias y build


API / Rutas esperadas

El backend expone rutas REST para las entidades del dominio (productos, usuarios, fundaciones, donaciones, etc.). El frontend consume estos endpoints para mostrar datos o realizar acciones.

La definición completa de endpoints (paths, métodos HTTP, parámetros, respuestas) deberá consultarse en el código fuente — por ejemplo, revisando los controladores en src/main/java/... o la documentación interna.
