# Inspección Digital - Sunmi V2s 📱

**Inspección Digital** es una aplicación móvil nativa desarrollada para dispositivos **Sunmi V2s** que permite la gestión, creación y visualización de formularios de inspección en campo. Diseñada para trabajar tanto en modo online como offline, garantiza la continuidad operativa en cualquier entorno.

## Descripción del Proyecto

Esta aplicación móvil está desarrollada específicamente para dispositivos de punto de venta **Sunmi V2s**, permitiendo a inspectores y personal de campo registrar información mediante formularios digitales personalizables. El sistema incluye capacidades de impresión térmica integrada, captura de imágenes, geolocalización y sincronización de datos.

## Tecnologías

### Framework y Plataforma
* **Framework:** React Native 0.80.1
* **Lenguaje:** TypeScript 5.0.4
* **UI Library:** React 19.1.0
* **Navegación:** React Navigation 7.x
* **State Management:** Redux Toolkit 2.8.2 + React Redux 9.2.0

### Características Nativas
* **Impresora Térmica:** `@mitsuharu/react-native-sunmi-printer-library` (2.3.0)
* **Base de Datos Local:** SQLite Storage (6.0.1)
* **Almacenamiento Seguro:** React Native Keychain (10.0.0)
* **Geolocalización:** React Native Geolocation Service (5.3.1)
* **Captura de Imágenes:** React Native Image Picker (8.2.1)
* **Detección de Conectividad:** NetInfo (11.4.1)

### Dependencias Clave
* **Persistencia:** AsyncStorage (2.2.0)
* **HTTP Client:** Axios (1.10.0)
* **Seguridad:** BCrypt.js (3.0.2)
* **UI Components:** Vector Icons, Linear Gradient, Modal DateTime Picker
* **Animaciones:** React Native Reanimated (3.18.0)

## Funcionalidades Principales

### 1. Autenticación Segura

Sistema de login con almacenamiento seguro de credenciales.

* **Login Offline:** Autenticación local con credenciales almacenadas
* **Validación de Usuarios:** Verificación de permisos y roles
* **Almacenamiento Seguro:** Uso de Keychain para credenciales sensibles
* **Interfaz Intuitiva:** Diseño limpio y profesional

![Pantalla de Login](inspeccion/login.jpeg)

### 2. Menú Principal

Dashboard centralizado con acceso rápido a todas las funcionalidades.

* **Navegación Clara:** Botones grandes y accesibles
* **Acceso Rápido:** Shortcuts a las funciones más utilizadas
* **Estado de Sincronización:** Indicador de conectividad y datos pendientes
* **Perfil de Usuario:** Información del inspector actual

![Menú Principal](inspeccion/main-menu.jpeg)

### 3. Gestión de Formularios

Sistema completo para crear, editar y visualizar formularios de inspección.

#### 3.1 Menú de Formularios

Acceso organizado a las diferentes opciones de gestión de formularios.

* **Crear Formulario:** Generación de nuevos formularios
* **Listar Formularios:** Visualización de formularios existentes
* **Sincronizar:** Envío y recepción de datos con el servidor
* **Buscar:** Filtrado y búsqueda de formularios específicos

![Menú de Formularios](inspeccion/menu-formularios.jpeg)

#### 3.2 Generar Formulario

Interfaz para la creación de nuevos formularios de inspección.

* **Campos Dinámicos:** Tipos de pregunta configurables
* **Captura de Imágenes:** Adjuntar fotos a las inspecciones
* **Geolocalización:** Registro automático de ubicación
* **Validación en Tiempo Real:** Verificación de campos obligatorios
* **Guardado Offline:** Almacenamiento local cuando no hay conexión

![Generar Formulario](inspeccion/generar-formulario.jpeg)

#### 3.3 Listar Formularios

Vista de todos los formularios registrados con opciones de filtrado.

* **Lista Completa:** Visualización de todos los formularios
* **Filtros Avanzados:** Por fecha, estado, tipo, inspector
* **Indicadores de Estado:** Sincronizado, pendiente, error
* **Búsqueda Rápida:** Localización por ID o datos del formulario

![Listar Formularios](inspeccion/listar-formularios.jpeg)

#### 3.4 Listado de Formularios (Vista Detallada)

Tabla detallada con información completa de cada formulario.

* **Información Completa:** Todos los campos visibles
* **Ordenamiento:** Por columnas (fecha, ID, estado)
* **Acciones Rápidas:** Editar, eliminar, imprimir, compartir
* **Paginación:** Navegación eficiente en grandes volúmenes

![Listado de Formularios](inspeccion/listado-formularios.jpeg)

#### 3.5 Visualizar Formulario

Vista detallada de un formulario individual.

* **Datos Completos:** Toda la información del formulario
* **Imágenes Adjuntas:** Galería de fotos capturadas
* **Ubicación en Mapa:** Visualización de coordenadas GPS
* **Opciones de Impresión:** Impresión directa en Sunmi V2s
* **Exportar/Compartir:** Envío por email o mensajería

![Visualizar Formulario](inspeccion/show-formualarios.jpeg)

### 4. Modo Offline

Funcionalidad completa sin conexión a internet.

* **Almacenamiento Local:** SQLite para datos estructurados
* **Cola de Sincronización:** Registro de operaciones pendientes
* **Indicador Visual:** Notificación clara del estado de conexión
* **Sincronización Automática:** Al recuperar conexión

![Modo Sin Conexión](inspeccion/menu-no-conecition.jpeg)

### 5. Impresión Térmica

Integración nativa con la impresora Sunmi V2s.

* **Impresión Directa:** Tickets y comprobantes desde la app
* **Formatos Personalizables:** Templates configurables
* **Vista Previa:** Verificación antes de imprimir
* **Códigos de Barras/QR:** Generación automática

### Hardware
- **Dispositivo Sunmi V2s** o emulador compatible
- Conexión a internet (para sincronización)
- GPS habilitado (para geolocalización)

### Software
- **Node.js 18+** y **npm** o **yarn**
- **React Native CLI** instalado globalmente
- **Android Studio** (para desarrollo Android)
- **Xcode** (para desarrollo iOS - solo macOS)
- **JDK 11+** (Java Development Kit)

## Base de Datos Local (SQLite)

## Seguridad

### Características Implementadas

1. **Almacenamiento Seguro:**
   - Credenciales en Keychain (iOS) / Keystore (Android)
   - Contraseñas hasheadas con BCrypt
   - Datos sensibles encriptados en SQLite

2. **Autenticación:**
   - Tokens de sesión con expiración
   - Renovación automática de tokens
   - Logout automático por inactividad

3. **Permisos de Dispositivo:**
   - Cámara (para captura de imágenes)
   - Ubicación (para geolocalización)
   - Almacenamiento (para guardar archivos)
   - Impresora (para Sunmi V2s)

## Compatibilidad

### Dispositivos Soportados
- **Sunmi V2s** (principal)
- **Sunmi V2 Pro**
- Dispositivos Android 8.0+ (sin funciones de impresora)


## Licencia

Este proyecto es **código privado** propiedad de **RLINK**. La distribución, modificación o uso no autorizado del código está estrictamente prohibido.

**Todos los derechos reservados © 2026 RLINK**
