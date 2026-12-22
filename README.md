<p align="center">
  <img src="assets/ucb.webp" width="92" alt="Escudo de la Universidad Católica Boliviana San Pablo">
</p>

<p align="center">
  <strong>Universidad Católica Boliviana “San Pablo”</strong><br>
  Sede Santa Cruz
</p>

<h1 align="center">Sistema de gestión de extintores</h1>

<p align="center">
  <strong>Programación II · Examen final · Primer semestre de 2026</strong><br>
  <strong>Docente</strong> · Ing. Daniel Abdon Quino Mendoza<br>
  Adriana Hernández Severich · Karen Liz Landivar Zambrana
</p>

---

Una empresa con varias sucursales puede tener extintores del mismo tipo y capacidad, pero con fechas de recarga distintas. El sistema identifica cada equipo por su **número de serie** y reúne en su hoja de vida el historial de recargas. Así, el personal puede consultar a qué cliente pertenece, dónde está registrado y cuándo corresponde revisar su vigencia.

> **[Abrir la entrega del examen final](https://github.com/Karenlz20/Sistema-de-extintores-v1/tree/adriana)**
>
> La rama `adriana` reúne la interfaz web, la API y los scripts de SQL Server. En `main` se conserva la [versión inicial de la API](SistemaExtintores/).

[Interfaz Angular](https://github.com/Karenlz20/Sistema-de-extintores-v1/tree/adriana/SistemaExtintores-Frontend) · [API en C#](https://github.com/Karenlz20/Sistema-de-extintores-v1/tree/adriana/SistemaExtintores-Backend) · [Base de datos](https://github.com/Karenlz20/Sistema-de-extintores-v1/tree/adriana/SQL%20Server) · [Entrega en ZIP](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Entrega.zip)

## Usuarios y alcance

El sistema está dirigido al personal de una empresa que comercializa y recarga extintores. El proyecto contempla los perfiles de administrador y cajera. Los clientes y sus sucursales son entidades que el personal registra y consulta.

| Área | Tarea que resuelve |
| --- | --- |
| Clientes y sucursales | Distinguir personas de empresas y asociar cada equipo con el cliente y, cuando corresponda, con una sucursal. |
| Extintores | Buscar por serie, consultar el historial y distinguir equipos vigentes, próximos a vencer o vencidos. |
| Inventario | Consultar las existencias de cilindros e insumos y seguir sus movimientos. |
| Ventas | Registrar los artículos de una venta, su descuento y el estado de la operación. |

## Ejemplo de uso · Seguimiento de una recarga

Supongamos que una empresa tiene dos equipos iguales en sucursales diferentes. Solo el equipo de la primera sucursal recibe una recarga. ¿Cómo se comprueba que el historial correcto quedó actualizado?

1. **Identificar el equipo.** Buscar el número de serie y comprobar el cliente y la sucursal antes de registrar la operación.
2. **Comprobar los insumos.** La [lógica de recargas](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Negocio/GestionExtintores.cs) gestiona el descuento de existencias y comprueba la disponibilidad de nitrógeno cuando corresponde.
3. **Consultar la hoja de vida.** Tras completar la operación, la recarga debe aparecer en el historial del primer equipo. El segundo debe conservar sus fechas e historial anteriores.

El [modelo de extintor](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Modelos/Extintor.cs) calcula el estado con los días enteros restantes. La aplicación clasifica el equipo como próximo a vencer cuando quedan entre 0 y 30 días. Después de una recarga, el proyecto calcula el nuevo vencimiento a un año. Estos criterios pertenecen al ejercicio académico y no sustituyen una evaluación técnica del equipo.

## Arquitectura y buenas prácticas

La aplicación web utiliza Angular 21. La API se desarrolló en C# con ASP.NET Core sobre .NET 10. El siguiente recorrido muestra dónde se atiende una solicitud de recarga y qué responsabilidad tiene cada parte.

```mermaid
flowchart LR
    A["Angular · Extintores"] -->|HTTP| B["Controlador"]
    B --> C["Reglas de negocio"]
    C --> D["Acceso a datos"]
    D --> E[("SQL Server")]
```

| Decisión de diseño | Aplicación en el proyecto |
| --- | --- |
| Separación de responsabilidades | El [servicio de Angular](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Frontend/src/app/extintores/extintores.service.ts) envía la solicitud. El [controlador](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Controllers/ExtintoresController.cs) la delega en la lógica de negocio y la [capa de datos](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Data/ExtintoresData.cs) realiza la persistencia. |
| Herencia | [ClientePersona](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Modelos/ClientePersona.cs) y [ClienteEmpresa](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Modelos/ClienteEmpresa.cs) comparten la base [Cliente](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Modelos/Cliente.cs) y representan tipos distintos de cliente. |
| Encapsulación | El modelo calcula la vigencia a partir de la fecha de vencimiento. La [gestión de extintores](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Negocio/GestionExtintores.cs) reutiliza ese cálculo al filtrar los equipos. |
| Integridad de datos | Al registrar un equipo, la aplicación busca si la serie ya existe. El [esquema SQL](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SQL%20Server/Creates.sql) también exige una serie única y limita a una la hoja de vida de cada extintor. |

### Acceso y manejo de datos

El [controlador de acceso](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Controllers/AuthController.cs) valida las credenciales y devuelve el [rol del usuario](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Modelos/RolUsuario.cs). En la gestión de clientes, [ClientesData](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Data/ClientesData.cs) utiliza parámetros para enviar valores a SQL Server.

La identificación del rol al iniciar sesión y la autorización de cada operación son controles diferentes. Antes de utilizar el sistema fuera del laboratorio, corresponde verificar los permisos de cada ruta de la API y la configuración de conexión.

## Preparación del entorno de laboratorio

Se requieren SQL Server, el SDK de .NET 10 y un entorno de Node.js y npm compatible con [las dependencias del frontend](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Frontend/package.json).

```bash
git clone --branch adriana https://github.com/Karenlz20/Sistema-de-extintores-v1.git
cd Sistema-de-extintores-v1
```

1. **Base de datos.** En una instancia de prueba, revisar [Creates.sql](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SQL%20Server/Creates.sql), que crea la base `SistemaExtintores`, y después [Poblar.sql](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SQL%20Server/Poblar.sql). Adaptar la [conexión local](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Data/ConexionBD.cs) a la instancia utilizada.
2. **API.** Desde la raíz del proyecto, iniciar el servidor con el siguiente comando.

   ```bash
   dotnet run --project SistemaExtintores-Backend/SistemaExtintores.csproj
   ```

3. **Interfaz.** En una segunda terminal, desde la misma raíz, instalar las dependencias e iniciar Angular.

   ```bash
   cd SistemaExtintores-Frontend
   npm install
   npm start
   ```

4. **Comprobación.** Abrir [la aplicación local](http://localhost:4200), consultar un cliente de prueba y comprobar que el número de serie coincide con el de su hoja de vida. El [perfil local de la API](https://github.com/Karenlz20/Sistema-de-extintores-v1/blob/adriana/SistemaExtintores-Backend/Properties/launchSettings.json) utiliza el puerto 5057.

## Casos para verificar la entrega

| Caso | Resultado esperado |
| --- | --- |
| Intentar registrar dos equipos con el mismo número de serie | Se conserva un único registro con esa serie. |
| Consultar un equipo con 15 días restantes | Aparece en el grupo de próximos a vencer. |
| Registrar una recarga con insumos suficientes | Se actualizan las fechas y la hoja de vida del equipo seleccionado. |
| Consultar otra sucursal del mismo cliente | Los demás equipos conservan sus propios historiales. |
