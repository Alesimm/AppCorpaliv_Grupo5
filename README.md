# AppCorpaliv - Red Alba Lab

[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?logo=android&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Room Database](https://img.shields.io/badge/Room_SQLite-Local_Storage-47A248?logo=sqlite&logoColor=white)](https://developer.android.com/training/data-storage/room)
[![DataStore](https://img.shields.io/badge/Jetpack-DataStore_Preferences-F4511E?logo=android&logoColor=white)](https://developer.android.com/topic/libraries/architecture/datastore)
[![JUnit 4](https://img.shields.io/badge/Tests-78_Unit_%2B_12_UI-brightgreen)](https://junit.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-Microservicio_H2-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Min SDK](https://img.shields.io/badge/Min_SDK-24_(Android_7.0)-informational)](https://developer.android.com/)
[![Target SDK](https://img.shields.io/badge/Target_SDK-37_(Android_15)-informational)](https://developer.android.com/)

Aplicacion movil nativa para Android y microservicio REST Spring Boot desarrollados para la asignatura **DSY1105 - Desarrollo de Aplicaciones Moviles (Examen Final Transversal)**. Modela una plataforma ficticia orientada a apoyar la labor comunitaria de la Fundacion CORPALIV y su red sociolaboral simulada **Alba Lab**.

> **Nota sobre privacidad:** Todos los datos de prueba, credenciales, correos (`@ejemplo.cl`), telefonos y registros incluidos en la app, el backend y este repositorio son 100% ficticios.

---

## Integrantes y Colaboracion

- **Alexander Simpertigue** (`Alesimm`)
- **Joseph Rivas** (`josephR`)
- **Repositorio GitHub:** [github.com/Alesimm/AppCorpaliv_Grupo5](https://github.com/Alesimm/AppCorpaliv_Grupo5)
- **Tablero Trello:** [AppCorpalivGrupo5](https://trello.com/b/5XeJlyhX/appcorpalivgrupo5)

### Evidencia de trabajo colaborativo (rama `main`: 70 commits)

| Integrante | Usuario GitHub | Commits en `main` | Aportes principales en el proyecto |
| :--- | :--- | :---: | :--- |
| **Alexander Simpertigue** | `Alesimm` | 64 | Arquitectura MVVM, UI Jetpack Compose (10 pantallas, tema claro/oscuro, animaciones Canvas), Room/DataStore, integracion Retrofit, microservicio Spring Boot, suite de pruebas y APK firmado. |
| **Joseph Rivas** | `josephR` | 6 | Soporte en modulo de contacto y pantallas iniciales, validaciones, navegacion de folio, pruebas y revision en ramas/PRs del repositorio y tablero Trello. |

---

## Descripcion y Funcionalidades Principales

1. **Inicio de sesion y recuperacion de contrasena (`LoginScreen`):**
   - Validacion desacoplada por campo (`Validadores.kt`) con retroalimentacion visual inmediata.
   - Dialogo animado de recuperacion de correo y opcion `Recordarme` persistida en Jetpack DataStore.
2. **Catalogo de programas, favoritos y detalle (`HomeScreen`, `CatalogScreen`, `DetalleScreen`):**
   - 3 programas formativos simulados (*Taller de Oficios*, *Insercion Laboral*, *Transicion a la Vida Adulta*) con ilustraciones vectoriales dibujadas en `Canvas`.
   - Carrusel `HorizontalPager` con `PillDotsIndicator`, marcado de favoritos con `BotonFavoritoBurst` y persistencia en DataStore.
3. **Formulario de contacto y API externa (`ContactScreen`):**
   - Validacion por campo (nombre, apellido, correo, modalidad, programa, mensaje y RUT comercial condicional para *Alianza empresarial*).
   - Consulta aislada de indicadores economicos diarios (**UF, UTM y Dolar**) desde `https://mindicador.cl/api` mediante Retrofit sin interferir con Room ni con el microservicio propio.
4. **Persistencia hibrida Offline-First y CRUD completo (`SolicitudRepository`, `ResumenScreen`, `PerfilScreen`):**
   - Con servidor disponible: envia `POST` al microservicio Spring Boot y guarda la respuesta sincronizada (`RECIBIDA`) en Room SQLite.
   - Sin red o con servidor apagado: guarda en Room como `PENDIENTE SIN RED` con folio correlativo local (`AL-2026-xxxx`) y reintenta sincronizar automaticamente al recargar, protegido con `Mutex`.
   - Permite visualizar comprobante, editar solicitud (`PUT`), eliminar con confirmacion (`DELETE`) y recargar historial (`GET`).
5. **Recursos nativos del dispositivo (`NativeUtils.kt`, `NotificacionHelper.kt`):**
   - **Notificaciones locales (`POST_NOTIFICATIONS`)**: solicitud de permiso en Android 13+, canal `IMPORTANCE_HIGH` y aviso al activar Modo Colaborador o registrar solicitudes.
   - **Estado de red (`ConnectivityManager` / `ACCESS_NETWORK_STATE`)**: deteccion de conectividad antes de enviar solicitudes.
   - **Marcador telefonico (`Intent.ACTION_DIAL`)**: apertura segura del telefono sin permisos invasivos.
   - **Compartir nativo (`Intent.ACTION_SEND`)**: difusion de programas a traves de apps instaladas con manejo `try-catch`.
6. **Diseno Material 3, tema claro/oscuro y animaciones (`AnimacionesAlba.kt`, `EstadoScreen`):**
   - Cambio dinamico de tema en tiempo de ejecucion guardado en DataStore, adaptabilidad con `WindowWidthSizeClass` y animaciones funcionales (`LiquidToggle`, `SkeletonComprobantePulse`, `CheckAnimadoExito`, `Crossfade` y transiciones entre rutas).
7. **Principios POO y manejo de excepciones:**
   - Modelos inmutables (`ProgramaSocial`, `UsuarioUiState`, `SolicitudEntity`), herencia (`AndroidViewModel`, `ViewModel`, `RoomDatabase`, `JpaRepository`, `sealed class Screen`, `sealed class NavigationEvent`), polimorfismo (interfaces `SolicitudApiService`, `MindicadorApiService`, `SolicitudDao` y despacho por subtipo en `NavigationEvent`) y bloques `try-catch` (`SecurityException`, intents y errores de red/API).

---

## Credenciales de Prueba

La pantalla de inicio de sesion precarga credenciales ficticias para agilizar la evaluacion (pueden borrarse o editarse para probar errores de validacion):

| Campo | Valor de prueba |
| :--- | :--- |
| Correo electronico | `colaborador@ejemplo.cl` |
| Contrasena | `Alba2026!` |

---

## Arquitectura del Sistema

```text
+-------------------------------------------------------------------+
|                      CAPA UI (Jetpack Compose)                    |
|  10 pantallas Material 3 · Tema claro/oscuro · Animaciones        |
+---------------------------------+---------------------------------+
                                  | Eventos / StateFlow
                                  v
+-------------------------------------------------------------------+
|                     CAPA VIEWMODEL (MVVM / UDF)                   |
|  MainViewModel · UsuarioViewModel · EstadoViewModel · Indicadores |
+-----------------+-------------------------------+-----------------+
                  |                               |
                  v                               v
+---------------------------------+   +-----------------------------+
|        PERSISTENCIA LOCAL       |   |      CAPA REMOTA (Retrofit) |
|  Room SQLite (SolicitudDao)     |   |  SolicitudApiService        |
|  DataStore (EstadoDataStore)    |   |  MindicadorApiService       |
+---------------------------------+   +--------------+--------------+
                                                     | HTTP / JSON
                         +---------------------------+----------------------+
                         v                                                  v
      +-------------------------------------+        +------------------------------+
      |  MICROSERVICIO SPRING BOOT (:8080)  |        |  API EXTERNA (mindicador.cl) |
      |  Controller -> Service -> JPA -> H2 |        |  GET /api (UF, UTM, Dolar)   |
      +-------------------------------------+        +------------------------------+
```

---

## Endpoints Utilizados (Propios y Externos)

### 1. Microservicio propio - Spring Boot
- **URL local:** `http://localhost:8080`
- **URL desde emulador Android:** `http://10.0.2.2:8080/` (`RetrofitClient`, timeout de 5 segundos)

| Metodo | Ruta | Descripcion | Respuesta |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/solicitudes` | Lista todas las solicitudes registradas en H2 (ordenadas descendente) | `200 OK` |
| `GET` | `/api/v1/solicitudes/{id}` | Obtiene el detalle de una solicitud por su ID | `200 OK` / `404` |
| `POST` | `/api/v1/solicitudes` | Crea una nueva solicitud con validacion `@Valid` y genera folio | `201 Created` / `400` |
| `PUT` | `/api/v1/solicitudes/{id}` | Actualiza modalidad, datos de contacto, RUT o mensaje | `200 OK` / `404` |
| `DELETE` | `/api/v1/solicitudes/{id}` | Elimina una solicitud existente | `204 No Content` / `404` |

### 2. API externa - Indicadores economicos de Chile (`https://mindicador.cl/`)

| Metodo | Ruta | Descripcion |
| :--- | :--- | :--- |
| `GET` | `/api` | Consulta valores diarios de UF, UTM, Dolar y fecha en `ContactScreen` |

---

## Estructura del Repositorio

```text
AppCorpaliv_Grupo5/
├── app/                                      # Aplicacion Android (Kotlin + Compose)
│   ├── build.gradle.kts                      # Dependencias y signingConfigs.release
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml           # Permisos INTERNET, ACCESS_NETWORK_STATE, POST_NOTIFICATIONS
│       │   └── java/com/duoc/corpaliv/
│       │       ├── MainActivity.kt
│       │       ├── data/                     # AppDatabase, SolicitudDao, SolicitudEntity, EstadoDataStore, Repositorios
│       │       ├── model/                    # ProgramaSocial, UsuarioUiState, UsuarioErrores
│       │       ├── navigation/               # Screen, NavigationEvent, AppNavigation
│       │       ├── remote/                   # RetrofitClient, SolicitudApiService, SolicitudDto, MindicadorApiService, MindicadorDto
│       │       ├── ui/
│       │       │   ├── components/           # AppComponents, AnimacionesAlba, IlustracionPrograma
│       │       │   ├── screens/              # 10 pantallas Compose
│       │       │   ├── theme/                # Color, Shapes, Theme, Type
│       │       │   └── utils/                # NativeUtils, NotificacionHelper, WindowSizeUtils
│       │       ├── validation/               # Validadores.kt (reglas puras desacopladas)
│       │       └── viewmodel/                # MainViewModel, UsuarioViewModel, EstadoViewModel, IndicadoresViewModel
│       ├── test/java/com/duoc/corpaliv/      # 78 pruebas unitarias JVM (JUnit 4 + MockK)
│       └── androidTest/java/com/duoc/corpaliv/ui/ # 12 pruebas UI Compose
├── microservicio-corpaliv/                   # Microservicio Spring Boot (Kotlin + H2)
│   ├── pom.xml                               # Spring Boot 4.0.10, Java 21, Kotlin 2.2.21, JPA, Validation, H2
│   ├── mvnw / mvnw.cmd
│   ├── data/corpalivdb.mv.db                 # Base de datos H2 persistente en archivo
│   └── src/
│       ├── main/kotlin/com/duoc/corpaliv/api/
│       │   ├── CorpalivApiApplication.kt
│       │   ├── controller/SolicitudController.kt
│       │   ├── model/Solicitud.kt
│       │   ├── repository/SolicitudRepository.kt
│       │   └── service/SolicitudService.kt
│       ├── main/resources/application.properties
│       └── test/kotlin/com/duoc/corpaliv/api/CorpalivApiApplicationTests.kt
├── release/
│   ├── app-release.apk                       # APK firmado listo para instalar
│   ├── corpaliv-release.jks                  # Keystore de firma (alias: corpaliv_key)
│   └── captura-apk-jks.png
├── gradle/gradle-daemon-jvm.properties       # Daemon fijado en Java 21 LTS
└── README.md
```

---

## Instrucciones para Ejecutar el Proyecto

### Requisitos previos
- **Java 21 LTS** (para Gradle Daemon y Spring Boot).
- **Android Studio** con SDK 37 (`minSdk = 24`) y emulador Android (o dispositivo fisico).
- Acceso a internet (opcional para `mindicador.cl`; el microservicio corre en local y la app funciona tambien offline con Room).

### Paso 1: Levantar el microservicio Spring Boot
Desde la raiz del repositorio, ejecuta en una terminal PowerShell:

```powershell
cd microservicio-corpaliv
.\mvnw.cmd spring-boot:run
```

- El backend quedara escuchando en `http://localhost:8080`.
- Puedes probar los datos o endpoints directamente en:
  - API REST: `http://localhost:8080/api/v1/solicitudes`
  - Consola web H2: `http://localhost:8080/h2-console`
    - **JDBC URL:** `jdbc:h2:file:./data/corpalivdb;AUTO_SERVER=TRUE`
    - **User Name:** `sa`
    - **Password:** *(dejar vacio)*

### Paso 2: Ejecutar la aplicacion Android
1. Abre la carpeta raiz `AppCorpaliv_Grupo5` en Android Studio (o usa Gradle desde terminal).
2. Selecciona un emulador Android (se conecta automaticamente al microservicio mediante `http://10.0.2.2:8080/`) y presiona **Run**.
3. Tambien puedes compilar o instalar directamente por consola:

```powershell
# Compilar APK debug
.\gradlew.bat :app:assembleDebug

# Compilar APK release firmado
.\gradlew.bat :app:assembleRelease
```

> Si deseas instalar el APK firmado ya generado en un emulador o celular por ADB: `adb install -r release/app-release.apk`.

---

## Pruebas Unitarias y de Interfaz

El proyecto incluye **90 pruebas en la app Android** (78 unitarias JVM con JUnit 4, MockK y `kotlinx-coroutines-test` + 12 pruebas instrumentadas Jetpack Compose) y la prueba de contexto del microservicio Spring Boot:

| Modulo / Archivo | Tipo | Cantidad | Que valida |
| :--- | :--- | :---: | :--- |
| `validation/ValidadoresTest.kt` | Unitaria JVM | 27 | Validacion de correo, clave, nombre, apellido, RUT, colaboracion, mensaje y credenciales de login. |
| `remote/SolicitudDtoTest.kt` | Unitaria JVM | 12 | Mapeo bidireccional `SolicitudEntity` <-> `SolicitudDto`, flags de ID y valores por defecto. |
| `data/SolicitudRepositoryTest.kt` | Unitaria JVM (MockK) | 15 | Flujo online/offline, fallback `PENDIENTE SIN RED`, sincronizacion con `Mutex`, `PUT` y `DELETE`. |
| `data/MindicadorRepositoryTest.kt` | Unitaria JVM (MockK) | 6 | Consumo de `mindicador.cl`, formato de fecha y manejo de respuestas invalidas o errores de red. |
| `viewmodel/MainViewModelTest.kt` | Unitaria JVM | 12 | Emision de eventos de navegacion (`NavigateTo`, `NavigateBottom`, `LoginExitoso`, `CerrarSesion`, `PopBackStack`). |
| `viewmodel/IndicadoresViewModelTest.kt` | Unitaria JVM (MockK) | 6 | Carga inicial, recarga manual y estados de error manteniendo ultimos valores. |
| `ui/UiPantallasComposeTest.kt` | UI Compose (`androidTest`) | 12 | Renderizado, interaccion y validaciones visuales en pantallas Compose. |
| `CorpalivApiApplicationTests.kt` | Backend Spring Boot | 1 | Arranque de contexto Spring Boot + JPA + H2. |

### Comandos para ejecutar las pruebas

```powershell
# 1. Pruebas unitarias JVM de la app Android (78 tests)
.\gradlew.bat :app:testDebugUnitTest

# 2. Pruebas instrumentadas Jetpack Compose (12 tests, requiere emulador conectado)
.\gradlew.bat :app:connectedDebugAndroidTest

# 3. Pruebas del microservicio Spring Boot
cd microservicio-corpaliv; .\mvnw.cmd test
```

---

## APK Firmado y Keystore (`.jks`)

- **Archivo Keystore:** [`release/corpaliv-release.jks`](release/corpaliv-release.jks) (`alias: corpaliv_key`)
- **APK firmado:** [`release/app-release.apk`](release/app-release.apk)
- **Configuracion Gradle:** [`app/build.gradle.kts`](app/build.gradle.kts) (`signingConfigs.release` vinculado a `buildTypes.release` con `isMinifyEnabled = false` para proteger los DTOs de Gson).

![Captura del APK firmado y archivo JKS](release/captura-apk-jks.png)
