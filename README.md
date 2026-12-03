# Automotora_BDY1103_EFT
Sistema de gestión automotriz con Oracle PL/SQL, MongoDB y Node.js.
# AUTOMOTORA | Oracle + MongoDB

## Evaluación Final Transversal BDY1103

**Institución:** Duoc UC  
**Carrera:** Ingeniería Informática  
**Asignatura:** Taller de Base de Datos  
**Año:** 2026

## Integrantes

- Gefmy Louima
- Odens Jean

## Descripción del proyecto

Automotora es una aplicación web desarrollada para gestionar clientes, vehículos, ventas y pagos mediante la integración de Oracle Database y MongoDB.

El sistema utiliza PL/SQL para implementar las reglas del negocio, validar transacciones, controlar errores y generar reportes comerciales.

MongoDB permite gestionar documentos mediante operaciones CRUD y almacenar información sincronizada desde Oracle.

## Objetivos del proyecto

- Automatizar la gestión de ventas de vehículos.
- Registrar ventas al contado y a crédito.
- Administrar clientes, vehículos y pagos.
- Consultar saldos pendientes.
- Generar reportes comerciales por sucursal.
- Integrar bases de datos relacionales y no relacionales.
- Garantizar la integridad de la información.

## Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| HTML | Interfaz web |
| CSS | Diseño visual |
| JavaScript | Interactividad |
| Node.js | Servidor backend |
| Express | API REST |
| Oracle Database | Base de datos relacional |
| PL/SQL | Lógica del negocio |
| MongoDB | Base de datos NoSQL |
| MongoDB Compass | Gestión de documentos |
| SQL Developer | Administración de Oracle |
| Visual Studio Code | Desarrollo |
| GitHub | Control de versiones |

## Arquitectura del sistema

```mermaid
flowchart TD
    A[Usuario] --> B[Interfaz Web]
    B --> C[API REST - Node.js y Express]
    C --> D[Oracle Database]
    C --> E[MongoDB]
    D --> F[Logica PL/SQL]
    F --> G[Procedimientos y funciones]
    F --> H[Packages y triggers]
    D --> I[Sincronizacion automatica]
    I --> E
    E --> J[Documentos NoSQL]
```

## Flujo de trabajo

1. El usuario ingresa a la aplicación web.
2. La interfaz envía una solicitud a la API REST.
3. Node.js procesa la solicitud.
4. Oracle ejecuta las reglas del negocio mediante PL/SQL.
5. El sistema valida y registra la transacción.
6. Los triggers registran los cambios correspondientes.
7. El servidor sincroniza ventas, vehículos y pagos con MongoDB.
8. La aplicación muestra los resultados al usuario.

## Implementación PL/SQL

El proyecto incorpora:

- RECORD.
- VARRAY.
- Cursores explícitos.
- Cursores parametrizados.
- Ciclos anidados.
- Excepciones predefinidas.
- Excepciones personalizadas.
- Procedimientos almacenados.
- Funciones.
- Packages públicos y privados.
- Triggers a nivel de fila y sentencia.

### Procedimientos

- sp_resumen_sucursales
- sp_deuda_cliente

### Funciones

- fn_total_automotora
- fn_saldo_automotora
- fn_comision_automotora

### Package PKG_AUTOMOTORA

Centraliza las reglas del negocio y permite reutilizar código.

Operaciones públicas:

- reservar_vehiculo
- liberar_reservas_vencidas
- registrar_venta
- registrar_pago
- consultar_saldo
- total_vendido

Operaciones privadas:

- validar_cliente
- validar_medio
- depurar_reserva
- generar_cuotas

### Triggers

Permiten registrar operaciones de auditoría y controlar los cambios realizados en las tablas correspondientes.

## Modelo relacional Oracle

El sistema utiliza nueve tablas:

- CLIENTES_AUTOMOTORA
- VEHICULOS_AUTOMOTORA
- VENDEDORES_AUTOMOTORA
- VENTAS_VEHICULOS
- PAGOS_AUTOMOTORA
- CUOTAS_AUTOMOTORA
- SUCURSALES_AUTOMOTORA
- RESERVAS_AUTOMOTORA
- AUDITORIA_AUTOMOTORA

Oracle constituye la fuente principal de información para las transacciones comerciales.

## Modelo no relacional MongoDB

Base de datos: automotora_nosql

| Colección | Documentos verificados |
|---|---:|
| clientes | 3 |
| vehiculos | 4 |
| ventas | 3 |
| pagos | 3 |
| Total | 13 |

## Operaciones CRUD

| Operación | Método HTTP | Función |
|---|---|---|
| CREATE | POST | Crear registros |
| READ | GET | Consultar registros |
| UPDATE | PUT | Actualizar registros |
| DELETE | DELETE | Eliminar registros |

Las cuatro operaciones CRUD fueron verificadas mediante el módulo de clientes.

## Integración Oracle y MongoDB

La aplicación sincroniza automáticamente los vehículos, ventas y pagos desde Oracle hacia MongoDB.

La sincronización se ejecuta:

- Al iniciar el servidor.
- Al registrar una venta.
- Al registrar un pago.
- Al solicitar una sincronización manual.

El sistema utiliza identificadores únicos y operaciones upsert para evitar duplicados.

Los registros provenientes de Oracle quedan protegidos contra modificaciones y eliminaciones directas desde MongoDB.

Los clientes de MongoDB se administran mediante su propio CRUD.

## Diferencias entre Oracle y MongoDB

| Oracle | MongoDB |
|---|---|
| Base de datos relacional | Base de datos no relacional |
| Utiliza tablas | Utiliza colecciones |
| Almacena filas | Almacena documentos |
| Esquema estructurado | Esquema flexible |
| SQL y PL/SQL | Consultas de documentos |
| Integridad mediante restricciones | Flexibilidad de almacenamiento |

## API REST

| Método | Ruta | Descripción |
|---|---|---|
| GET | /api/conexiones | Verificar conexiones |
| GET | /api/clientes | Consultar clientes |
| POST | /api/clientes | Registrar cliente |
| PUT | /api/clientes/:id | Actualizar cliente |
| DELETE | /api/clientes/:id | Eliminar cliente |
| GET | /api/vehiculos | Consultar vehículos |
| GET | /api/ventas | Consultar ventas |
| GET | /api/pagos | Consultar pagos |
| GET | /api/oracle/total | Consultar total vendido |
| GET | /api/oracle/saldo/:id | Consultar saldo |
| POST | /api/oracle/ventas | Registrar venta |
| POST | /api/oracle/pagos | Registrar pago |
| GET | /api/oracle/reporte/sucursales | Reporte por sucursal |
| GET | /api/oracle/reporte/cliente/:id | Reporte por cliente |
| GET | /api/oracle/datos/:tabla | Consultar tablas Oracle |
| POST | /api/sincronizar | Sincronizar información |

## Resultados obtenidos

| Indicador | Resultado |
|---|---:|
| Clientes en MongoDB | 3 |
| Vehículos sincronizados | 4 |
| Ventas sincronizadas | 3 |
| Pagos sincronizados | 3 |
| Total vendido | $38.000.000 CLP |
| Total recaudado | $30.000.000 CLP |
| Saldo pendiente | $8.000.000 CLP |
| Documentos en MongoDB | 13 |

### Resultados por sucursal

| Sucursal | Ventas | Vendido | Cobrado | Pendiente |
|---|---:|---:|---:|---:|
| Centro | 2 | $25.000.000 | $25.000.000 | $0 |
| Norte | 1 | $13.000.000 | $5.000.000 | $8.000.000 |
| Total | 3 | $38.000.000 | $30.000.000 | $8.000.000 |

## Requisitos de instalación

- Node.js y NPM.
- Oracle Database XE.
- Oracle SQL Developer.
- MongoDB Server.
- MongoDB Compass.
- Navegador web.

## Instalación y ejecución

### 1. Descargar el repositorio

Descargar o clonar el repositorio y abrir la carpeta del proyecto en Visual Studio Code.

### 2. Instalar dependencias

```bash
npm install
```

### 3. Configurar Oracle

Ejecutar el script SQL incluido en el repositorio mediante SQL Developer.

Configuración:

- Usuario: HR
- Host: localhost
- Puerto: 1521
- Servicio: XEPDB1

### 4. Iniciar MongoDB

Abrir PowerShell como administrador.

```powershell
net start MongoDB
```

Conexión:

```text
mongodb://127.0.0.1:27017
```

### 5. Configurar contraseña de Oracle

En la terminal de Visual Studio Code:

```powershell
$env:ORACLE_PASSWORD = Read-Host "Contraseña de Oracle"
```

Introducir la contraseña correspondiente al usuario HR.

La contraseña no se almacena en GitHub.

### 6. Ejecutar el servidor

```bash
node server.js
```

### 7. Acceder a la aplicación

Abrir en el navegador:

http://localhost:3000

## Evidencias de funcionamiento

Las evidencias se incluyen en el informe y la presentación del proyecto.

- Ejecución de RECORD y VARRAY.
- Cursores y ciclos anidados.
- Manejo de excepciones.
- Procedimientos y funciones.
- Package PKG_AUTOMOTORA.
- Auditoría mediante triggers.
- Registro de ventas al contado.
- Registro de ventas a crédito.
- Consulta de saldos pendientes.
- Reportes por sucursal.
- Operaciones CRUD de clientes.
- Conexión entre Oracle y MongoDB.
- Sincronización automática.
- Visualización de documentos en MongoDB Compass.

## Seguridad e integridad

- Validación de datos mediante PL/SQL.
- Manejo de excepciones.
- Consultas parametrizadas.
- Restricciones de integridad.
- Índices únicos.
- Protección de documentos sincronizados.
- Auditoría de operaciones.
- Contraseña mediante variable de entorno.

## Mejoras futuras

- Implementar autenticación de usuarios.
- Incorporar roles y permisos.
- Generar reportes descargables en PDF.
- Implementar respaldos automáticos.
- Ampliar las pruebas de registro de pagos de cuotas.
- Implementar reintentos automáticos de sincronización.
- Desplegar la aplicación en un servidor.

## Conclusión

El proyecto Automotora demuestra la integración de una base de datos relacional Oracle y una base de datos no relacional MongoDB dentro de una aplicación web funcional.

PL/SQL permite implementar las reglas del negocio, procesar transacciones y generar información comercial.

MongoDB permite gestionar documentos mediante operaciones CRUD y consultar información sincronizada desde Oracle.

Los resultados obtenidos demuestran el funcionamiento de la integración y la aplicación de los conocimientos adquiridos durante la asignatura BDY1103.

---

## Autores

**Gefmy Louima**  
**Odens Jean**

Duoc UC | Ingeniería Informática

Evaluación Final Transversal BDY1103

2026

Proyecto desarrollado con fines académicos.
