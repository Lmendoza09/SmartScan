<div align="center">
  <h1> POSEASYDTE SmartScan (App Móvil & API)</h1>
  <p><i>Módulo de extensión para el sistema poseasydte. Una solución móvil robusta para la digitalización de la logística interna, control de stock y gestión de almacenes en tiempo real.</i></p>
  
  [![Kotlin](https://img.shields.io/badge/Kotlin-B125EA?style=flat&logo=kotlin&logoColor=white)]()
  [![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)]()
  [![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)]()
  [![JWT](https://img.shields.io/badge/JWT-black?style=flat&logo=JSON%20web%20tokens)]()
</div>

---

## Descripción General

**SmartScan** es un proyecto desarrollado como módulo de extensión nativo para el ecosistema corporativo *poseasydte*. Está compuesto por una **Aplicación Móvil en Android** y su propia **API REST desarrollada en PHP**, diseñadas para descentralizar y agilizar la gestión física del inventario. 

La aplicación permite a los operadores y administradores interactuar con el catálogo en tiempo real mediante el escaneo de alta velocidad, garantizando la integridad de los datos a través de estrictas validaciones de disponibilidad, un sistema de autenticación por roles y registros de auditoría continua.

![System Preview](https://github.com/Lmendoza09/SmartScan/blob/main/Smart%20Scan.png)

## Características Destacadas

### Gestión de Stock y Logística
- **Ajuste Directo de Inventario:** Interfaz optimizada para sumar o restar existencias de manera precisa sobre bodegas específicas.
- **Motor de Transferencias Multi-Bodega:** Sistema de traslado de mercancía con validación algorítmica de disponibilidad en la base de origen antes de autorizar la transacción.
- **Soporte Multi-Formato:** Input dinámico que permite procesar productos pesables (cantidades decimales) o unitarios (cantidades enteras).
- **Mapeo Físico:** Asignación y actualización de ubicaciones físicas (pasillos y estantes) de forma independiente al movimiento del stock contable.

### Edición de Catálogo y Sincronización
- **Edición en Caliente:** Capacidad para que usuarios autorizados modifiquen atributos críticos (nombre, precio) directamente desde el dispositivo móvil.
- **Sincronización Continua (Polling):** Arquitectura en segundo plano que mantiene la interfaz de usuario actualizada con los últimos cambios de la base de datos sin requerir interacción manual.

### Módulo de Escaneo (Smart Scan)
- **Lectura Inteligente:** Integración de la cámara del dispositivo para el escaneo instantáneo de códigos de barras y QR, enrutando al usuario de forma directa a las operaciones del producto correspondiente.

### Seguridad y Control de Acceso (RBAC)
- **Autenticación Stateless:** Protección de rutas mediante tokens JWT gestionados desde el servidor.
- **Perfiles de Usuario:** Habilitación o restricción dinámica de vistas (ej: panel de gestión de usuarios) y operaciones financieras dependiendo del rol del usuario (Administrador vs. Operador).
- **Trazabilidad (Audit Trail):** Registro automático de todos los movimientos y ajustes desde la API hacia la base de datos principal para auditoría y control de mermas.

## Stack Tecnológico

| Componente | Tecnología | Propósito |
|------------|------------|-----------|
| **Frontend Móvil** | `Kotlin` & `Android SDK` | Lenguaje nativo principal para el desarrollo de la aplicación móvil. |
| **Asincronía (App)** | `Coroutines` & `Flows` | Manejo de procesos en segundo plano (polling, red) sin bloquear la UI. |
| **Peticiones HTTP**| `Retrofit2` | Consumo estructurado y tipado de la API REST y manejo de interceptores JWT. |
| **UI/UX** | `Material Design` | Componentes visuales estandarizados para una navegación accesible y fluida. |
| **Backend / API** | `PHP` | Desarrollo del servidor REST, lógica de validación de concurrencia de stock y conexión con la DB central. |
| **Seguridad** | `JWT` | Generación y validación de tokens *stateless* desde PHP para el control de accesos. |

## Arquitectura de Red y Despliegue

Para garantizar un despliegue ágil en diferentes infraestructuras y evitar problemas de configuración manual en los dispositivos, el sistema implementa **Descubrimiento Dinámico de Red**:
- **Resolución Inteligente:** La aplicación móvil cuenta con un mecanismo capaz de escanear y obtener automáticamente la dirección IP local del servidor PHP al iniciar. 
- **Eliminación de Hardcoding:** Este enfoque evita que las URLs base estén ancladas estáticamente en el código, permitiendo que el sistema funcione en entornos de prueba, *staging* o producción sin necesidad de recompilar la aplicación móvil.

## Link del Video

🎥 [Demostración de SmartScan en Vivo](https://youtube.com/shorts/YDnhgMLU7eo?feature=share)

