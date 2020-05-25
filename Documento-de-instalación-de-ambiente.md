# Software requerido: 

* `git`
* `nodeJs 10.16+`
* `netCore 3.1.4+`
* `MySQL Server 8.0.19+`
* `Pomelo.EntityFrameworkCore.MySql 3.1.1`
* `Pomelo.EntityFrameworkCore.MySql.Design 1.1.2`
* `Microsoft.AspNetCore.Authentication.JwtBearer 3.1.4`
* `ShouldBy Assertion Framework 3.0.2`

# FrontEnd:

* Instalar **git**. Posicionarse en un directorio, y ejecutar el comando: `git init`
* Clonar el repositorio con git. Ejecutar el comando: `git clone https://github.com/nicolastpi01/Streaming-Frontend.git`
* Instalar **nodejs**. Verificar la instalación con los comandos: `node -v `& `npm -v` (gestor de paquetes)
* Posicionarse en la carpeta root del proyecto, ejecutar los comando `npm i`,` npm start`. Ir al navegar y dirigirse a `localhost: 3000`.

# BackEnd:

* Instalar la sdk 3.1 para net core. [microsoft-netcore](https://dotnet.microsoft.com/download/dotnet-core/3.1)
* Clonar el repositorio con git. Ejecutar el comando: `git clone https://github.com/nicolastpi01/Streaming-Backend.git`
* Instalar MySql. [MySql](https://www.mysql.com/downloads/)
* Crear un archivo .env en la raiz del proyecto, y agregar las siguientes constantes:
> 1. SQLUSER: 'nombre de usuario'
> 2. SQLPASS: 'password'
> 3. DATABASENAME: 'nombre de la bd'
* Ir al archivo: _MediaContextDesignFactory.cs_ y agregar su propia cadena de conexión en la siguiente linea:  `.UseMySql("server = localhost; user id = 'su usuario'; password='su password'; persistsecurityinfo = True; database = 'su nombre de base de datos'; allowuservariables = True");`
* Levantar el servicio mysql y crear la bd.
* Desde la raiz del proyecto ejecutar los comandos: `dotnet ef migrations add InitialCreate` & `dotnet ef database update` . Antes va a necesitar instalar dotnet entityFramework, lo haremos de manera global, como se indica en: [dotnet ef as a global tool](https://docs.microsoft.com/en-us/ef/core/miscellaneous/cli/dotnet)  Se generara una carpeta "Migrations" en la raíz del proyecto.
* Agregar la ruta de los videos en el archivo .env
> 1. video1 = Movies/small.mp4
> 2. video2 = Movies/SampleVideo_1280x720_10mb.mp4
> 3. video3 = Movies/1280.mp4
> 4. video4 = Movies/SampleVideo_1280x720_5mb.mp4
* Desde la raiz del proyecto ejecutamos: `dotnet run` Se generaran los esquemas de las tablas con datos, y por medio de algún cliente http, por ejemplo Curl, se podrán hacer algunas consultas.
