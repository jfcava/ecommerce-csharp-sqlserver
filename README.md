# E-Commerce WebApp — Tienda de Electrónica

Proyecto integrador de desarrollo .NET que consiste en una aplicación web de comercio electrónico funcional, con panel de administración, gestión de usuarios, control de roles y catálogo de productos.

## Características Principales

* **Catálogo de Productos:** Visualización de artículos con imágenes, descripciones, categorías y precios.
* **Sistema de Autenticación:** Login y registro de usuarios con validación de datos y encriptación.
* **Gestión de Roles:**
  * **Usuario Cliente:** Navegación por el catálogo, vista de detalle y gestión de favoritos/carrito.
  * **Usuario Administrador:** Acceso a panel exclusivo para operaciones CRUD (Crear, Leer, Actualizar, Eliminar) sobre productos y control de stock.
* **Manejo de Excepciones:** Flujo controlado de errores para garantizar la estabilidad de la aplicación.
* **Diseño Responsivo:** Interfaz adaptable a distintos tamaños de pantalla.

## Tecnologías Utilizadas

* **Backend:** C# / ASP.NET WebForms (Arquitectura en capas)
* **Base de Datos:** Microsoft SQL Server (Acceso a datos con ADO.NET)
* **Frontend:** HTML5, CSS3, Bootstrap
* **Herramientas:** Visual Studio, Git, GitHub

## Instalación y Configuración

1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/jfcava/ecommerce-csharp-sqlserver.git](https://github.com/jfcava/ecommerce-csharp-sqlserver.git)
   ```
2. Configurar la base de datos:
   * Abrir **SQL Server Management Studio (SSMS)**.
   * Ejecutar el script `CATALOGO_WEB_DB.sql` incluido en la raíz del proyecto para crear la base de datos y las tablas.
3. Configurar la cadena de conexión:
   * Abrir la solución en **Visual Studio**.
   * Editar el archivo `Web.config` y ajustar el `connectionString` apuntando a tu instancia local de SQL Server.
4. Ejecutar la aplicación:
   * Presionar `F5` o hacer clic en **Iniciar** en Visual Studio.

## Autor

**Juan Franco Cavallieri** — [LinkedIn](https://linkedin.com/in/juan-franco-cavallieri) · [GitHub](https://github.com/jfcava)
