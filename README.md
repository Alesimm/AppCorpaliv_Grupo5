# AppCorpaliv · Red Alba Lab

[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?logo=android&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Room SQLite](https://img.shields.io/badge/Room_SQLite-Offline--First-47A248?logo=sqlite&logoColor=white)](https://developer.android.com/training/data-storage/room)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-REST_API_%2B_H2-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Tests](https://img.shields.io/badge/Tests-78_Unit_%2B_12_UI_%2B_1_API-brightgreen)](https://junit.org/)
[![Min SDK](https://img.shields.io/badge/Min_SDK-24_(Android_7.0)-informational)](https://developer.android.com/)
[![Target SDK](https://img.shields.io/badge/Target_SDK-37-informational)](https://developer.android.com/)

Aplicación móvil nativa en Android (Kotlin + Jetpack Compose) integrada con un microservicio REST propio en Spring Boot y una API externa pública. Desarrollada para el **Examen Final Transversal (EFT)** de la asignatura **DSY1105 · Desarrollo de Aplicaciones Móviles** (Duoc UC).

El proyecto modela una plataforma móvil para apoyar la difusión de programas y el registro de solicitudes de colaboración de la **Fundación CORPALIV** y su red sociolaboral simulada **Alba Lab**.

> **Privacidad y datos sintéticos:** Toda la información del proyecto (credenciales, correos `@ejemplo.cl`, teléfonos, catálogo y solicitudes) es **100% ficticia**, en línea con las políticas académicas y de protección de datos.

---

## Equipo y Trabajo Colaborativo

- **Alexander Simpertigue** (`Alesimm`)
- **Joseph Rivas** (`josephR`)
- **Repositorio GitHub:** [github.com/Alesimm/AppCorpaliv_Grupo5](https://github.com/Alesimm/AppCorpaliv_Grupo5)
- **Planificación en Trello:** [Tablero AppCorpalivGrupo5](https://trello.com/b/5XeJlyhX/appcorpalivgrupo5)

### Flujo de trabajo y aportes en GitHub

Trabajamos con ramas por funcionalidad (`feature/*`, `fix/*`, `test/*`, `release/*`) e integración mediante **Pull Requests** hacia `main` (28 PRs fusionados). Alexander centralizó la revisión y aprobación de los merges a `main`, mientras que el desarrollo se registró tanto con commits directos como con coautoría explícita (`Co-authored-by: josephR`) en sesiones conjuntas:

| Integrante | Usuario GitHub | Participación registrada en `main` | Principales áreas de aporte |
| :--- | :--- | :--- | :--- |
| **Alexander Simpertigue** | `Alesimm` | Commits directos + revisión/merge de 25 PRs | Arquitectura MVVM y navegación, UI Material 3 (tema claro/oscuro y adaptabilidad), Room/DataStore, microservicio Spring Boot, integración Retrofit, suite de pruebas y firma de APK. |
| **Joseph Rivas** | `josephR` | 25 participaciones (3 commits directos + 3 merges de PR + 19 commits en coautoría) | Validaciones de login y formulario, separación de nombre/apellido, edición y borrado de solicitudes, animaciones, notificaciones locales heads-up, desarrollo conjunto de microservicio, API externa, pruebas y documentación. |

---

## Funcionalidades de la Aplicación

1. **Acceso y recuperación de contraseña (`LoginScreen`):**
   - Credenciales de prueba precargadas (editables para verificar validaciones en tiempo real).
   - Validación de correo y clave desacoplada en `Validadores.kt`, casilla `Recordarme` persistida con DataStore y diálogo animado de recuperación de contraseña.
2. **Inicio, catálogo de programas y favoritos (`HomeScreen`, `CatalogScreen`, `DetalleScreen`):**
   - 3 programas ficticios (*Taller de Oficios*, *Inserción Laboral* y *Transición a la Vida Adulta*) con ilustraciones vectoriales en `Canvas`.
   - Carrusel `HorizontalPager` con `PillDotsIndicator`, favoritos persistentes con animación `BotonFavoritoBurst` y botones de acceso rápido hacia el formulario de contacto.
3. **Formulario de contacto e indicadores económicos externos (`ContactScreen`):**
   - Validación campo por campo con retroalimentación visual (`isError`, colores e íconos) para nombre, apellido, correo, modalidad, programa, mensaje y **RUT comercial condicional** al seleccionar *Alianza empresarial*.
   - Panel desplegable que consume en vivo **UF, UTM y Dólar** desde `https://mindicador.cl/api` mediante Retrofit, totalmente aislado de Room y del microservicio propio.
4. **CRUD completo y modo Offline-First (`SolicitudRepository`, `ResumenScreen`, `PerfilScreen`):**
   - **Con conexión y servidor activo:** envía `POST` a Spring Boot y guarda el registro sincronizado (`RECIBIDA`) en Room SQLite.
   - **Sin red o con servidor apagado:** guarda en Room como `PENDIENTE SIN RED` con folio local (`AL-2026-xxxx`) y sincroniza automáticamente al reconectar, evitando duplicados con `Mutex`.
   - Historial en `PerfilScreen` con recarga desde servidor (`GET`), edición de solicitud (`PUT`) desde el comprobante y eliminación con diálogo de confirmación (`DELETE`).
5. **Recursos nativos del dispositivo (`NativeUtils.kt`, `NotificacionHelper.kt`):**
   - **Notificaciones locales (`POST_NOTIFICATIONS`):** solicitud de permiso en Android 13+, canal `IMPORTANCE_HIGH` silencioso con aviso heads-up al activar Modo Colaborador o registrar solicitudes.
   - **Conectividad de red (`ConnectivityManager` / `ACCESS_NETWORK_STATE`):** verificación del estado de red antes de enviar datos.
   - **Marcador telefónico (`Intent.ACTION_DIAL`):** abre el marcador nativo con el teléfono de contacto ficticio.
   - **Compartir nativo (`Intent.ACTION_SEND`):** difunde el detalle de un programa en las apps instaladas del dispositivo.
6. **Diseño Material 3, accesibilidad y animaciones (`AnimacionesAlba.kt`, `EstadoScreen`):**
   - Modo claro y modo oscuro conmutable en vivo (persistido en DataStore) y márgenes adaptables con `WindowWidthSizeClass`.
   - Animaciones funcionales: `LiquidToggle`, `BotonFavoritoBurst`, `PillDotsIndicator`, `BouncingDotsLoader`, `SkeletonComprobantePulse`, `CheckAnimadoExito`, `BadgeEstadoAnimado`, `DialogoAnimadoAlba` y transiciones `Crossfade`.

---

## Credenciales de Prueba

| Campo | Valor ficticio precargado |
| :--- | :--- |
| **Correo electrónico** | `colaborador@ejemplo.cl` |
| **Contraseña** | `Alba2026!` |

---

## Arquitectura, POO y Manejo de Excepciones

La app sigue el patrón **MVVM** con flujo unidireccional de datos (**UDF**), separando interfaz, lógica, persistencia local y servicios remotos:

```text
+-------------------------------------------------------------------+
|                   CAPA UI (Jetpack Compose · M3)                  |
|   10 pantallas · Tema claro/oscuro · Animaciones · Validación UI  |
+---------------------------------+---------------------------------+
                                  | Eventos / StateFlow
                                  v
+-------------------------------------------------------------------+
|                     CAPA VIEWMODEL (MVVM / UDF)                   |
|   MainViewModel · UsuarioViewModel · EstadoViewModel · Indicadores|
+-----------------+-------------------------------+-----------------+
                  |                               |
                  v                               v
+---------------------------------+   +-----------------------------+
|        PERSISTENCIA LOCAL       |   |     CAPA REMOTA (Retrofit)  |
|  Room SQLite (SolicitudDao)     |   |  SolicitudApiService        |
|  DataStore (EstadoDataStore)    |   |  MindicadorApiService       |
+---------------------------------+   +--------------+--------------+
                                                     | HTTP / JSON
                         +---------------------------+----------------------+
                         v                                                  v
      +-------------------------------------+        +------------------------------+
      |  MICROSERVICIO SPRING BOOT (:8080)  |        |  API EXTERNA (mindicador.cl) |
      |  Controller -> Service -> JPA -> H2 |        |  GET /api (UF, UTM, Dólar)   |
      +-------------------------------------+        +------------------------------+
```

- **POO aplicado:** clases de dominio inmutables (`ProgramaSocial`, `UsuarioUiState`, `SolicitudEntity`, `Solicitud`), herencia (`AndroidViewModel`, `ViewModel`, `RoomDatabase`, `JpaRepository`, `sealed class Screen`, `sealed class NavigationEvent`) y polimorfismo (despacho por subtipo en `NavigationEvent` e interfaces `SolicitudApiService`, `MindicadorApiService` y `SolicitudDao` inyectadas y mockeadas en pruebas).
- **Manejo de excepciones:** bloques `try-catch` controlados para `SecurityException` en notificaciones, fallos de intents nativos con aviso `Toast`, errores de conectividad en `mindicador.cl` con mensaje en pantalla y respaldo automático a Room SQLite cuando el microservicio no responde.

---

## Endpoints Utilizados (Propios y Externos)

### 1. Microservicio propio · Spring Boot
- **Base local:** `http://localhost:8080`
- **Base desde emulador Android:** `http://10.0.2.2:8080/` (`RetrofitClient`, timeout de 5 segundos)

| Método | Endpoint | Acción | Respuesta |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/solicitudes` | Lista todas las solicitudes registradas en H2 (más recientes primero) | `200 OK` |
| `GET` | `/api/v1/solicitudes/{id}` | Obtiene una solicitud puntual por ID | `200 OK` / `404` |
| `POST` | `/api/v1/solicitudes` | Registra una nueva solicitud (`@Valid`) y genera folio | `201 Created` / `400` |
| `PUT` | `/api/v1/solicitudes/{id}` | Actualiza colaboración, datos, RUT comercial o mensaje | `200 OK` / `404` |
| `DELETE` | `/api/v1/solicitudes/{id}` | Elimina una solicitud existente | `204 No Content` / `404` |

### 2. API externa · Indicadores económicos (`https://mindicador.cl/`)

| Método | Endpoint | Acción |
| :--- | :--- | :--- |
| `GET` | `/api` | Obtiene valores diarios de UF, UTM, Dólar y fecha para el desplegable en `ContactScreen` |

---

## Cómo Ejecutar el Proyecto

### Requisitos previos
- **Java 21 LTS** (usado por Spring Boot y fijado para Gradle Daemon en `gradle/gradle-daemon-jvm.properties`).
- **Android Studio** con Android SDK 37 (`minSdk = 24`) y un emulador Android (o dispositivo físico).

### 1. Levantar el microservicio Spring Boot
Desde la raíz del proyecto, abre una terminal PowerShell y ejecuta:

```powershell
cd microservicio-corpaliv
.\mvnw.cmd spring-boot:run
```

- El servidor quedará activo en `http://localhost:8080`.
- **Verificación rápida:**
  - Endpoints REST: `http://localhost:8080/api/v1/solicitudes`
  - Consola web H2: `http://localhost:8080/h2-console`
    - **JDBC URL:** `jdbc:h2:file:./data/corpalivdb;AUTO_SERVER=TRUE`
    - **User Name:** `sa`
    - **Password:** *(vacío)*

### 2. Ejecutar la aplicación Android
1. Abre la carpeta raíz `AppCorpaliv_Grupo5` en Android Studio.
2. Selecciona un emulador Android (apunta automáticamente a `http://10.0.2.2:8080/`) y presiona **Run**.
3. Comandos opcionales desde PowerShell:

```powershell
# Compilar APK de depuración
.\gradlew.bat :app:assembleDebug

# Compilar APK release firmado con .jks
.\gradlew.bat :app:assembleRelease
```

---

## Pruebas Unitarias y de Interfaz

El repositorio incluye **90 pruebas en Android** (78 unitarias JVM con JUnit 4, MockK y `kotlinx-coroutines-test` + 12 pruebas UI Compose) y la prueba de contexto del backend Spring Boot:

| Archivo de prueba | Tipo | Tests | Qué valida |
| :--- | :--- | :---: | :--- |
| `validation/ValidadoresTest.kt` | Unitaria JVM | 27 | Reglas de correo, clave, nombre, apellido, RUT, colaboración, mensaje y login. |
| `remote/SolicitudDtoTest.kt` | Unitaria JVM | 12 | Conversión `SolicitudEntity` <-> `SolicitudDto`, control de ID y valores por defecto. |
| `data/SolicitudRepositoryTest.kt` | Unitaria JVM (MockK) | 15 | CRUD online, respaldo `PENDIENTE SIN RED`, sincronización con `Mutex`, `PUT` y `DELETE`. |
| `data/MindicadorRepositoryTest.kt` | Unitaria JVM (MockK) | 6 | Lectura de UF/UTM/Dólar desde `mindicador.cl`, formato de fecha y manejo de errores. |
| `viewmodel/MainViewModelTest.kt` | Unitaria JVM | 12 | Emisión de eventos de navegación (`NavigateTo`, `NavigateBottom`, `LoginExitoso`, `CerrarSesion`, `PopBackStack`). |
| `viewmodel/IndicadoresViewModelTest.kt` | Unitaria JVM (MockK) | 6 | Carga inicial, recarga manual y persistencia de valores previos ante fallos de red. |
| `ui/UiPantallasComposeTest.kt` | UI Compose (`androidTest`) | 12 | Renderizado de pantallas, interacciones y retroalimentación visual de errores. |
| `CorpalivApiApplicationTests.kt` | Backend Spring Boot | 1 | Arranque del contexto Spring Boot, JPA y H2. |

### Comandos para ejecutar las pruebas

```powershell
# Pruebas unitarias JVM Android (78 tests)
.\gradlew.bat :app:testDebugUnitTest

# Pruebas UI Compose en emulador conectado (12 tests)
.\gradlew.bat :app:connectedDebugAndroidTest

# Pruebas del microservicio Spring Boot (1 test)
cd microservicio-corpaliv; .\mvnw.cmd test
```

---

## APK Firmado y Keystore (`.jks`)

- **Keystore (`.jks`):** [`release/corpaliv-release.jks`](release/corpaliv-release.jks) (`alias: corpaliv_key`)
- **APK firmado (`release`):** [`release/app-release.apk`](release/app-release.apk)
- **Configuración de firma:** [`app/build.gradle.kts`](app/build.gradle.kts) (`signingConfigs.release` enlazado a `buildTypes.release` con `isMinifyEnabled = false` para evitar ofuscación de DTOs Gson).

![Captura del APK firmado y archivo JKS](release/captura-apk-jks.png)

---

## Estructura del Repositorio

```text
AppCorpaliv_Grupo5/
├── app/                                       # Aplicación Android (Kotlin + Jetpack Compose)
│   ├── build.gradle.kts                       # Dependencias y signingConfigs.release
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml            # Permisos INTERNET, ACCESS_NETWORK_STATE, POST_NOTIFICATIONS
│       │   └── java/com/duoc/corpaliv/
│       │       ├── MainActivity.kt
│       │       ├── data/                      # AppDatabase, SolicitudDao, SolicitudEntity, EstadoDataStore, Repositorios
│       │       ├── model/                     # ProgramaSocial, UsuarioUiState, UsuarioErrores
│       │       ├── navigation/                # Screen, NavigationEvent, AppNavigation
│       │       ├── remote/                    # RetrofitClient, SolicitudApiService, MindicadorApiService, DTOs
│       │       ├── ui/
│       │       │   ├── components/            # AppComponents, AnimacionesAlba, IlustracionPrograma
│       │       │   ├── screens/               # 10 pantallas Compose
│       │       │   ├── theme/                 # Color, Shapes, Theme, Type
│       │       │   └── utils/                 # NativeUtils, NotificacionHelper, WindowSizeUtils
│       │       ├── validation/                # Validadores.kt (reglas puras)
│       │       └── viewmodel/                 # MainViewModel, UsuarioViewModel, EstadoViewModel, IndicadoresViewModel
│       ├── test/java/com/duoc/corpaliv/       # 78 pruebas unitarias JVM
│       └── androidTest/java/com/duoc/corpaliv/ui/ # 12 pruebas UI Compose
├── microservicio-corpaliv/                    # Microservicio Spring Boot (Kotlin + JPA + H2)
│   ├── pom.xml
│   ├── mvnw / mvnw.cmd
│   ├── data/corpalivdb.mv.db                  # Base de datos H2 persistente
│   └── src/
│       ├── main/kotlin/com/duoc/corpaliv/api/ # CorpalivApiApplication, controller, model, repository, service
│       ├── main/resources/application.properties
│       └── test/kotlin/com/duoc/corpaliv/api/CorpalivApiApplicationTests.kt
├── release/
│   ├── app-release.apk
│   ├── corpaliv-release.jks
│   └── captura-apk-jks.png
├── gradle/gradle-daemon-jvm.properties        # Daemon fijado en Java 21 LTS
└── README.md
```
