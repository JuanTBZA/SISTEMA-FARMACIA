
# Sistema de Gestión de Farmacia

## Descripción

Este es un sistema de gestión de farmacia desarrollado utilizando **Streamlit**, **PostgreSQL** y **Cloudflare**. Permite realizar operaciones de inventario, ventas y administración de usuarios. El sistema está diseñado para ser accesible tanto desde dispositivos web como móviles.

### Funcionalidades principales:

- **Autenticación de usuario**: Ingreso de usuarios con roles específicos.
- **Gestión de inventario**: Permite agregar, editar, eliminar y consultar productos en el inventario.
- **Gestión de ventas**: Facilita la creación de ventas, agregando productos al carrito, procesando las ventas y mostrando un historial de ventas.
- **Auditoría**: Todas las acciones realizadas en el sistema son registradas para garantizar trazabilidad.

## Requisitos

- **Python** 3.x
- **PostgreSQL** para la base de datos
- **Streamlit** para la interfaz de usuario
- **Cloudflare** para el túnel público

## Instalación

### 1. Configurar PostgreSQL

Asegúrate de tener PostgreSQL instalado y en ejecución. Luego, crea la base de datos `pharmacydb` con el esquema correspondiente utilizando el script proporcionado.

```bash
!apt-get -y update
!apt-get -y install postgresql postgresql-contrib
```

### 2. Instalar dependencias de Python

Instala las librerías necesarias para ejecutar la aplicación:

```bash
!pip -q install streamlit psycopg2-binary SQLAlchemy
```

### 3. Descargar el binario de Cloudflare

Para exponer la aplicación a través de un túnel público:

```bash
!wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -O /usr/local/bin/cloudflared
!chmod +x /usr/local/bin/cloudflared
```

### 4. Ejecutar el script de la base de datos

Ejecuta el script de configuración de la base de datos, que incluye la creación de tablas, procedimientos almacenados y datos de prueba.

```bash
subprocess.run(['sudo','-u','postgres','psql','-d','pharmacydb'], input=schema_sql, text=True, capture_output=True)
```

### 5. Ejecutar la aplicación Streamlit

Una vez configurada la base de datos y las dependencias de Python, ejecuta la aplicación de Streamlit:

```bash
streamlit run app.py --server.port=8501 --server.headless=true
```

### 6. Crear túnel público con Cloudflare

Para hacer que la aplicación sea accesible públicamente, crea un túnel utilizando `cloudflared`:

```bash
cloudflared tunnel --url http://localhost:8501 --no-autoupdate
```

## Uso del Sistema

### 1. **Inicio de sesión**

Cuando inicies la aplicación, se te pedirá que inicies sesión. El sistema soporta tres roles de usuario:

- **ADMIN**: Administrador general con acceso completo a la gestión de usuarios y productos.
- **FARMACEUTICO**: Responsable de la gestión de productos y ventas.
- **CAJERO**: Encargado de realizar ventas y gestionar el inventario.

Los usuarios predeterminados para pruebas son:

- **admin** / **Admin123!**
- **cajero** / **Cajero123!**
- **farma** / **Farma123!**

### 2. **Página de Inventario**

En esta página puedes:

- **Buscar productos**: Filtrar los productos por nombre o SKU.
- **Agregar producto**: Los administradores y farmacéuticos pueden agregar nuevos productos al inventario.
- **Editar producto**: Los administradores y farmacéuticos pueden editar la información de un producto.
- **Eliminar producto**: Los administradores y farmacéuticos pueden desactivar productos (baja lógica).

### 3. **Página de Ventas**

Los usuarios pueden:

- **Seleccionar productos**: Buscar productos por nombre, SKU y stock disponible.
- **Agregar productos al carrito**: Los productos seleccionados se añaden al carrito con la cantidad deseada.
- **Registrar venta**: Al finalizar, se puede registrar la venta y generar un historial de ventas.

### 4. **Página de Administración** (solo para ADMIN)

Los administradores pueden:

- **Gestionar usuarios**: Crear, editar o eliminar usuarios (ADMIN, FARMACEUTICO, CAJERO).
- **Ver usuarios activos**: Visualizar los usuarios registrados en el sistema y su estado.

### 5. **Historial de Ventas**

Se muestra un historial de ventas donde se puede:

- **Consultar ventas anteriores**: Visualizar el resumen de ventas por fecha y monto total.
- **Ver detalles de la venta**: Al seleccionar una venta, se muestra el detalle de los productos vendidos, con su cantidad, precio y subtotal.

### 6. **Auditoría**

Cada acción (agregar, editar, eliminar) en el sistema queda registrada en la tabla de auditoría. Esto incluye el actor (usuario), acción realizada, tabla afectada, registro afectado y detalles.

## Consideraciones

- **Roles**: Cada usuario tiene permisos específicos según su rol.
- **Seguridad**: El sistema utiliza autenticación de usuario con contraseña cifrada.
- **Accesibilidad**: La aplicación es accesible desde cualquier navegador web o dispositivo móvil mediante el túnel público generado con Cloudflare.

## Contribución

Si deseas contribuir a este proyecto, por favor sigue estos pasos:

1. Haz un fork del repositorio.
2. Crea una rama para tu nueva característica (`git checkout -b nueva-caracteristica`).
3. Realiza tus cambios.
4. Haz commit y push de tus cambios.
5. Abre un Pull Request.

## Licencia

Este proyecto está bajo la Licencia MIT. Para más detalles, consulta el archivo [LICENSE](LICENSE).
