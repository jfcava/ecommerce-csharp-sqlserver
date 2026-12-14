# E-Commerce WebApp — Tienda de Electrónica (C# & SQL Server)

Aplicación web de comercio electrónico desarrollada en **C#** bajo **arquitectura en 3 capas** (`dominio`, `negocio`, `catalogo-web`) con **ASP.NET WebForms** y acceso a datos relacionales en **Microsoft SQL Server** mediante **ADO.NET**.

---

## Características Principales

* **Arquitectura en Capas Desacoplada:** Separación clara entre entidades de dominio (`dominio`), reglas de negocio y acceso a datos (`negocio`), y presentación web (`catalogo-web`).
* **Catálogo y Búsqueda:** Visualización de artículos electrónicos con filtrado por marca y categoría.
* **Autenticación y Control de Roles:**
  * **Usuario Cliente:** Registro, inicio de sesión, edición de perfil y gestión de artículos favoritos (`MisFavoritos.aspx`).
  * **Usuario Administrador:** Acceso restringido al panel de gestión (`GestionArticulos.aspx` y `FormularioArticulo.aspx`) para operaciones CRUD sobre el inventario.
* **Manejo de Excepciones y Seguridad:** Validación centralizada de sesión y roles (`Seguridad.cs`) con redirección controlada ante errores (`Error.aspx`).

---

## Estructura de la Solución

```text
├── catalogo-web/               # Capa de Presentación (ASP.NET WebForms, MasterPage, Bootstrap)
│   └── Web.config              # Configuración de cadena de conexión (cadenaConexion)
├── dominio/                    # Entidades de negocio (Articulo, Categoria, Marca, User)
├── negocio/                    # Acceso a datos (AccesoDatos.cs), servicios y reglas de negocio
│   └── scripts_DB/             # Scripts complementarios (tablaUSERS.sql, procedures.sql)
├── CATALOGO_WEB_DB.sql         # Script principal de creación de base de datos y tablas
└── TPFinalNivel3CavallieriJuanFranco.sln
```

---

## Instalación y Configuración

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/jfcava/ecommerce-csharp-sqlserver.git](https://github.com/jfcava/ecommerce-csharp-sqlserver.git)
   ```
2. **Crear la base de datos en SQL Server:**
   * Abrir **SQL Server Management Studio (SSMS)**.
   * Ejecutar el script `CATALOGO_WEB_DB.sql` ubicado en la raíz (y los scripts de `negocio/scripts_DB/` si corresponde).
3. **Configurar la cadena de conexión:**
   * Abrir `TPFinalNivel3CavallieriJuanFranco.sln` en **Visual Studio**.
   * En `catalogo-web/Web.config`, actualizar la clave `cadenaConexion` dentro de `<appSettings>` apuntando a tu instancia local de SQL Server:
     ```xml
     <add key="cadenaConexion" value="server=.\SQLEXPRESS; database=CATALOGO_WEB_DB; integrated security=true"/>
     ```
4. **Ejecutar la aplicación:**
   * Compilar la solución y presionar `F5` para iniciar con **IIS Express**.

---

## Autor

**Juan Franco Cavallieri** — [LinkedIn](https://www.linkedin.com/in/juan-franco-cavallieri/) · [GitHub](https://github.com/jfcava)
