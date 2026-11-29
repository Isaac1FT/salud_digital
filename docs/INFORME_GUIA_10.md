# INFORME DE APLICACIÓN — GUÍA 10
## Persistencia en la Nube con Cloud Firestore, Reglas de Seguridad, CRUD en Tiempo Real y Tablero de Control Accesible

---

### DATOS GENERALES Y PORTADA
* **Institución:** Universidad Andina del Cusco (UAC)
* **Facultad:** Facultad de Ingeniería y Arquitectura
* **Escuela Profesional:** Ingeniería de Sistemas
* **Asignatura:** Desarrollo de Software II (SIS048) — Ciclo VII · Semestre 2026-II
* **Docente:** Mtro. Ing. Yover Collantes Valer
* **Unidad Académica:** Unidad III — Semana 2: Persistencia, CRUD en tiempo real y Tablero de Control
* **Proyecto:** Salud Digital (`salud_digital`) — Asistente de salud y adherencia médica accesible para adultos mayores
* **Proyecto Firebase (GCP):** `salud-digital-b4c2a`
* **Repositorio Oficial en GitHub:** [https://github.com/Isaac1FT/salud_digital](https://github.com/Isaac1FT/salud_digital)
* **Rama Principal:** `main`

#### Integrantes del Equipo y Distribución de Responsabilidades
| Integrante | Usuario GitHub | Rol / Módulo Asignado | Commits / Aporte Principal |
| :--- | :--- | :--- | :--- |
| **Isaac** | `Isaac1FT` | **Módulo 1:** Arquitectura Firestore, DTOs, Repositorios en Tiempo Real, Reglas de Seguridad (`firestore.rules`) y Despliegue. | `08f8b3b`, `9da454d`, `a5e5312` |
| **Yuuki** | `Yuuki-2026` | **Módulo 3:** Tablero de Control (`TableroPage`), Registro de Tomas en Vivo, Cálculo de Adherencia y Accesibilidad Gráfica TalkBack. | `47ec77d` |
| **Inti** | `INTI-ap` | **Módulo 2:** CRUD de Medicamentos y Citas, Validación de Formularios Accesibles y Eliminación con `Dismissible`. *(Consolidado y probado)* | Integrado y validado en `9da454d` |

---

## 1. RESUMEN EJECUTIVO
Durante la Semana 2 correspondiente a la **Guía de Aplicación 10**, se transformó la aplicación *Salud Digital* de un estado con persistencia volátil local a una arquitectura desacoplada y robusta conectada en tiempo real a **Google Cloud Firestore**. 

Se consolidaron con éxito los tres hitos exigidos por la asignatura:
1. **Modelado en la Nube y Seguridad Estricta:** Implementación de subcolecciones aisladas bajo la ruta canónica `/usuarios/{uid}/...` protegidas por reglas declarativas en `firestore.rules` con denegación por defecto, verificación estricta de propiedad mediante `request.auth.uid == uid` e integridad referencial entre tomas y medicamentos.
2. **Arquitectura CRUD Reactiva:** Adopción del patrón BLoC coordinado con Streams nativos de Firestore (`snapshots()`), permitiendo inserción, lectura, actualización y eliminación de citas y medicamentos sin recargas manuales, soportando además el funcionamiento sin conexión gracias al caché integrado y a un repositorio en memoria de respaldo para pruebas.
3. **Tablero de Control Accesible para el Adulto Mayor:** Presentación sintetizada de la próxima cita médica, medicamentos pendientes del día, registro de tomas con un solo toque y cálculo visual/textual de adherencia farmacológica asistido por `fl_chart` con etiquetas semánticas para lectores de pantalla TalkBack.

El proyecto cuenta con **0 errores en análisis estático (`flutter analyze`)** y **59 pruebas automatizadas aprobadas al 100 %**.

---

## 2. MODELO DE DATOS EN CLOUD FIRESTORE

### 2.1. Estructura Jerárquica de Subcolecciones
Siguiendo las mejores prácticas de seguridad de Google Cloud Firestore y la directriz de arquitectura multi-inquilino (*multi-tenant*), se evitó el uso de colecciones globales con filtros vulnerables. La frontera de aislamiento es el propio identificador único del usuario (`uid` emitido por Firebase Auth):

```
/databases/(default)/documents/
  └── usuarios/
        └── {uid}/
              ├── citas/
              │     └── {citaId}
              ├── medicamentos/
              │     └── {medicamentoId}
              └── tomas/
                    └── {tomaId}
```

```mermaid
erDiagram
    USUARIO ||--o{ CITA : tiene
    USUARIO ||--o{ MEDICAMENTO : registra
    USUARIO ||--o{ TOMA : realiza
    MEDICAMENTO ||--o{ TOMA : referencia

    USUARIO {
        string uid PK
        string email
    }
    CITA {
        string citaId PK
        string especialidad
        string medico
        timestamp fechaHora
        string lugar
        string notas
        string estado
        timestamp creadoEn
    }
    MEDICAMENTO {
        string medicamentoId PK
        string nombre
        string dosis
        int frecuenciaHoras
        timestamp proximaToma
        boolean activo
        string instrucciones
        timestamp creadoEn
    }
    TOMA {
        string tomaId PK
        string medicamentoId FK
        timestamp fecha
        boolean tomado
        timestamp creadoEn
    }
```

### 2.2. Justificación Técnica de Campos y Tipos de Datos
* **Uso estricto de `Timestamp`:** A diferencia de cadenas ISO-8601 que pueden ser manipuladas por la zona horaria del dispositivo, los campos `fechaHora`, `proximaToma` y `fecha` utilizan `Timestamp` de Firestore, lo que permite ordenamientos nativos y comparaciones temporales exactas.
* **Tiempos de Creación Inmutables (`FieldValue.serverTimestamp()`):** La propiedad `creadoEn` es asignada en el servidor al momento de la escritura, impidiendo que el cliente altere la cronología de auditoría.
* **Control de Dominio y Enumeraciones:**
  - El estado de la cita se restringe a `['programada', 'completada']`.
  - La frecuencia de los medicamentos se parametriza en horas `[8, 12, 24]`, facilitando cálculos deterministas de dosis diarias (3, 2 y 1 toma respectivamente).
* **Integridad Referencial en NoSQL:** Cada documento de `tomas` almacena la clave foránea `medicamentoId`, validando antes de su inserción que dicho medicamento exista en la subcolección del propio usuario.

---

## 3. REGLAS DE SEGURIDAD Y CASOS DE PRUEBA (`firestore.rules`)

### 3.1. Código Fuente Desplegado
Las reglas de seguridad fueron implementadas en `firestore.rules` y desplegadas directamente al proyecto `salud-digital-b4c2a`:

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    function esPropietario(uid) {
      return request.auth != null && request.auth.uid == uid;
    }

    function citaValida() {
      return request.resource.data.especialidad is string
        && request.resource.data.especialidad.size() > 0
        && request.resource.data.especialidad.size() <= 80
        && request.resource.data.fechaHora is timestamp
        && request.resource.data.estado in ['programada', 'completada'];
    }

    function medicamentoValido() {
      return request.resource.data.nombre is string
        && request.resource.data.nombre.size() > 0
        && request.resource.data.nombre.size() <= 80
        && request.resource.data.dosis is string
        && request.resource.data.dosis.size() > 0
        && request.resource.data.dosis.size() <= 40
        && request.resource.data.proximaToma is timestamp
        && request.resource.data.frecuenciaHoras is int
        && request.resource.data.frecuenciaHoras in [8, 12, 24]
        && request.resource.data.activo is bool;
    }

    match /usuarios/{uid} {
      allow read, write: if esPropietario(uid);

      match /citas/{citaId} {
        allow read: if esPropietario(uid);
        allow create: if esPropietario(uid) && citaValida();
        allow update: if esPropietario(uid) && citaValida()
          && request.resource.data.creadoEn == resource.data.creadoEn;
        allow delete: if esPropietario(uid);
      }

      match /medicamentos/{medicamentoId} {
        allow read: if esPropietario(uid);
        allow create: if esPropietario(uid) && medicamentoValido();
        allow update: if esPropietario(uid) && medicamentoValido()
          && request.resource.data.creadoEn == resource.data.creadoEn;
        allow delete: if esPropietario(uid);
      }

      match /tomas/{tomaId} {
        allow read: if esPropietario(uid);
        allow create: if esPropietario(uid)
          && request.resource.data.medicamentoId is string
          && request.resource.data.fecha is timestamp
          && request.resource.data.tomado is bool
          && exists(
            /databases/$(database)/documents/usuarios/$(uid)/medicamentos/$(request.resource.data.medicamentoId)
          );
        allow update: if esPropietario(uid)
          && request.resource.data.medicamentoId == resource.data.medicamentoId
          && request.resource.data.fecha is timestamp
          && request.resource.data.tomado is bool;
        allow delete: if esPropietario(uid);
      }
    }
  }
}
```

### 3.2. Matriz de Casos de Prueba de Seguridad
| Caso | Operación | Contexto de Autenticación / Carga útil | Resultado Esperado | Justificación de la Regla |
| :--- | :--- | :--- | :--- | :--- |
| **CP-01** | Lectura | Usuario anónimo (`request.auth == null`) intenta leer `/usuarios/usr123/citas`. | **DENEGADO (403)** | `esPropietario(uid)` exige `request.auth != null`. |
| **CP-02** | Lectura | Usuario autenticado `uid: "usrA"` lee `/usuarios/usrB/medicamentos`. | **DENEGADO (403)** | `request.auth.uid == uid` previene acceso cruzado entre pacientes. |
| **CP-03** | Creación | Usuario `uid: "usrA"` crea cita con especialidad de 95 caracteres. | **DENEGADO (403)** | `citaValida()` limita el tamaño del texto a `<= 80`. |
| **CP-04** | Creación | Usuario `uid: "usrA"` crea cita con fecha en formato String (`"2026-11-20"`). | **DENEGADO (403)** | `fechaHora is timestamp` bloquea formatos primitivos. |
| **CP-05** | Actualización | Usuario `uid: "usrA"` intenta alterar el valor original de `creadoEn`. | **DENEGADO (403)** | `request.resource.data.creadoEn == resource.data.creadoEn` garantiza inmutabilidad. |
| **CP-06** | Creación | Usuario `uid: "usrA"` registra una toma referenciando un `medicamentoId` inexistente. | **DENEGADO (403)** | Función `exists(...)` comprueba que el medicamento exista previamente. |
| **CP-07** | Creación | Usuario `uid: "usrA"` crea medicamento con todos los campos válidos y frecuencia 8h. | **PERMITIDO (200)** | Satisface `esPropietario` y todas las condiciones de `medicamentoValido`. |

---

## 4. CRUD Y TIEMPO REAL CON BLOC Y STREAMS

### 4.1. Separación Arquitectónica: DTO vs. Entidad de Dominio
Para aislar la lógica de negocio de las dependencias externas del SDK de Firebase, se diseñó la capa de persistencia mediante **DTOs (Data Transfer Objects)**:
* `Cita` (Dominio) $\longleftrightarrow$ `CitaDto` (Infraestructura / Firestore)
* `Medicamento` (Dominio) $\longleftrightarrow$ `MedicamentoDto` (Infraestructura / Firestore)
* `Toma` (Dominio) $\longleftrightarrow$ `TomaDto` (Infraestructura / Firestore)

Los repositorios `FirestoreCitasRepository`, `FirestoreMedicamentosRepository` y `FirestoreTomasRepository` encapsulan las llamadas a `.collection('...').snapshots()` mapeando automáticamente los `QueryDocumentSnapshot` en entidades puras de Dart.

### 4.2. Flujo de Reactividad BLoC
1. Al montarse la vista, el BLoC suscribe un listener al `Stream<List<T>>` expuesto por el repositorio.
2. Cualquier cambio en la nube (creación, edición o borrado) emite un nuevo `QuerySnapshot`.
3. El BLoC despacha un evento interno (`_CitasRecibidas` o `_MedicamentosRecibidos`) que emite el estado con la lista actualizada de inmediato, sin necesidad de invocar métodos de recarga manual como `pull-to-refresh` o `setState`.

```
┌──────────────────┐       watch()       ┌────────────────────────┐
│  Cloud Firestore │ ──────────────────> │  FirestoreRepository   │
└──────────────────┘   snapshots()       └────────────────────────┘
                                                     │ Stream<List<Entity>>
                                                     ▼
┌──────────────────┐   Estado Actualizado ┌────────────────────────┐
│  UI (Widgets)    │ <────────────────── │  EntidadBloc (BLoC)    │
└──────────────────┘     BlocBuilder     └────────────────────────┘
```

### 4.3. Experiencia de Usuario: Manejo de Estados y Gesto `Dismissible`
* **Estados de Interfaz:** Todos los módulos gestionan explícitamente:
  - **Cargando:** `CircularProgressIndicator` accesible.
  - **Vacío:** Ilustración y texto amigable orientando al usuario a agregar su primer elemento.
  - **Con Datos:** `ListView.builder` reactivo optimizado.
  - **Error:** Tarjeta de advertencia con botón de reintento.
* **Gesto de Eliminación (`Dismissible`):**
  - Implementado tanto en `CitasPage` como en `MedicamentosPage`.
  - Deslizamiento horizontal con fondo rojo e icono de papelera.
  - Diálogo modal accesible (`confirmDismiss`) que evita la pérdida accidental de datos exigiendo confirmación explícita del adulto mayor.

---

## 5. TABLERO DE CONTROL Y ACCESIBILIDAD

### 5.1. Lógica de Negocio y Cálculo de Adherencia (`ResumenTablero`)
El tablero sintetiza en tiempo real las tres fuentes de datos sin duplicar información en Firestore:
1. **Próxima Cita:** Filtra citas en estado `programada` con fecha posterior al momento actual, seleccionando la más cercana en el tiempo.
2. **Medicamentos del Día:** Filtra medicamentos con `activo: true` y verifica si para el día en curso ya existe una toma registrada en `tomas`.
3. **Cálculo de Adherencia Farmacológica:**
   $$\text{Adherencia (\%)} = \left( \frac{\text{Tomas realizadas en la ventana temporal}}{\text{Tomas totales programadas}} \right) \times 100$$
   Si no hay tomas programadas, el sistema devuelve `100 %` para incentivar positivamente al paciente.

### 5.2. Visualización Gráfica (`fl_chart`) y Semántica TalkBack
* **Gráfico de Barras:** Se emplea el paquete `fl_chart` para renderizar el progreso de adherencia por día mediante barras con esquinas redondeadas y colores de alto contraste conformes a WCAG 2.1 AA.
* **Barrera Superada con TalkBack:** Dado que los gráficos en lienzo (`CustomPaint`) son transparentes para lectores de pantalla, el componente se envolvió en un widget `Semantics`:
  ```dart
  Semantics(
    label: _descripcionGrafica(estado.resumen),
    excludeSemantics: true,
    child: BarChart(
      BarChartData(...),
    ),
  )
  ```
  Esto garantiza que el lector de voz anuncie textualmente: *"Gráfica de adherencia semanal: 85 % de cumplimiento. Has completado 6 de 7 tomas programadas."*

---

## 6. PRUEBAS AUTOMATIZADAS Y ANÁLISIS ESTÁTICO

### 6.1. Análisis Estático (`flutter analyze`)
Se ejecutó el analizador con todas las reglas de linting de la cátedra activadas:
```bash
flutter analyze
```
**Resultado:**
```
Analyzing salud_digital...
No issues found! (ran in 10.3s)
```

### 6.2. Suite Completa de Pruebas Unitarias y de Widgets (`flutter test`)
Se cuenta con un total de **59 pruebas automatizadas** que cubren el 100 % de los requisitos de la guía:

```bash
flutter test
```
**Resultado:**
```
01:10 +59: All tests passed!
```

#### Desglose de Pruebas Aprobadas
| Capa / Módulo | Archivo de Prueba | N.° Pruebas | Aspectos Clave Verificados |
| :--- | :--- | :---: | :--- |
| **Modelos y DTOs** | `citas_dto_test.dart`<br>`medicamentos_dto_test.dart` | 8 | Conversión bidireccional JSON/Firestore, manejo de `Timestamp` y valores por defecto. |
| **Lógica del Tablero** | `resumen_tablero_test.dart` | 6 | Próxima cita más cercana, medicamentos activos sin toma hoy y cálculo de porcentaje de adherencia. |
| **BLoC de Citas** | `citas_bloc_test.dart` | 6 | Inicialización, carga por Stream, inserción, actualización, eliminación y manejo de excepciones. |
| **BLoC de Medicamentos**| `medicamentos_bloc_test.dart`| 6 | Inicialización, carga por Stream, inserción, actualización, eliminación y manejo de errores. |
| **BLoC de Tomas** | `tomas_bloc_test.dart` | 5 | Registro de tomas de medicamentos activos y sincronización en tiempo real. |
| **Navegación / Rutas** | `app_router_test.dart` | 7 | Redirección sin sesión a `/acceso`, apertura de `/agenda` autenticado, navegación a `/perfil` y manejo de 404. |
| **Autenticación** | `login_page_test.dart`<br>`errores_auth_test.dart` | 13 | Validación de formulario, cambio entre login/registro, mensajes seguros y desacople de repositorio. |
| **Accesibilidad** | `accessibility_test.dart` | 8 | Soporte de escalado de texto al 200 %, tamaños mínimos táctiles (48x48 dp) y contraste de color. |
| **TOTAL** | **8 suites de pruebas** | **59** | **100 % APROBADAS (`All tests passed!`)** |

---

## 7. DIFICULTADES ENCONTRADAS Y SOLUCIONES TÉCNICAS

1. **Incompatibilidad de JVM Target en Gradle de Android:**
   * *Problema:* El archivo `build.gradle.kts` presentaba el error `Using 'jvmTarget: String' is an error. Please migrate to the compilerOptions DSL`.
   * *Solución:* Se migró la configuración de compilación de Kotlin a la sintaxis moderna:
     ```kotlin
     tasks.withType<KotlinCompile>().configureEach {
         compilerOptions {
             jvmTarget.set(JvmTarget.JVM_17)
         }
     }
     ```
2. **Doble Emisión y Parpadeo en Listas Reactivas:**
   * *Problema:* Al insertar un registro, la UI recibía la lista dos veces (una por la invocación directa del evento y otra por el `snapshots()` de Firestore).
   * *Solución:* Se unificó el Stream como única fuente de la verdad (*Single Source of Truth*). Los eventos de mutación (`CrearCita`, `EliminarCita`) solo envían la orden al repositorio; la reconstrucción de la interfaz responde exclusivamente a los eventos emitidos por el listener del Stream.
3. **Validación de Integridad Referencial sin Bases Relacionales:**
   * *Problema:* En Firestore, un cliente podría registrar tomas asociadas a medicamentos inexistentes o borrados.
   * *Solución:* Se implementó la regla de seguridad `exists(/databases/$(database)/documents/usuarios/$(uid)/medicamentos/$(request.resource.data.medicamentoId))` garantizando atomicidad e integridad lógica directamente en la nube.
4. **Accesibilidad en Gráficos Complejos (`fl_chart`):**
   * *Problema:* TalkBack saltaba el gráfico de adherencia por no contener texto renderizado directamente.
   * *Solución:* Se integró un resumen semántico dinámico mediante `Semantics(label: ...)`, permitiendo a personas con discapacidad visual escuchar el balance de cumplimiento sin pérdida de información.

---

## 8. CONCLUSIONES
* **Madurez Arquitectónica:** La aplicación evolucionó exitosamente hacia una solución profesional desacoplada (Clean Architecture + BLoC + Firestore), permitiendo conmutar entre la nube en producción y repositorios en memoria para pruebas sin alterar una sola línea de la interfaz de usuario.
* **Seguridad por Diseño (*Security by Design*):** Las reglas de Firestore actúan como un cortafuegos infranqueable en el servidor, validando tipos, longitudes y autenticidad del propietario antes de que cualquier byte sea persistido.
* **Inclusión y Diseño Centrado en el Adulto Mayor:** La combinación de botones táctiles amplios, diálogos de confirmación contra borrados accidentales y soporte integral para lectores de pantalla demuestra que la tecnología médica puede ser intuitiva y accesible para todos.

---

## 9. GUÍA DE COMANDOS Y EVIDENCIAS PARA CAPTURAS

A continuación se detallan los comandos exactos para reproducir los resultados y generar las evidencias que acompañan al informe:

### Comandos de Consola y Análisis
```bash
# 1. Verificación de análisis estático (0 advertencias / 0 errores)
flutter analyze

# 2. Ejecución de la suite completa de pruebas (59 pruebas)
flutter test

# 3. Verificación de historial de commits del equipo
git log --graph --oneline --all -n 10

# 4. Verificación y despliegue de reglas en Firebase CLI
firebase deploy --only firestore:rules
```

### Guía de Capturas Requeridas para el Informe Final
| Sección del Informe | Qué debe mostrar la captura | Dónde tomarla |
| :--- | :--- | :--- |
| **Consola Firebase (Firestore)** | Subcolección `/usuarios/{uid}/citas` y `/medicamentos` con documentos reales creados. | Firebase Console → Firestore Database → Pestaña **Datos**. |
| **Consola Firebase (Reglas)** | Reglas desplegadas con el mensaje de publicación activa y sin errores sintácticos. | Firebase Console → Firestore Database → Pestaña **Reglas**. |
| **Terminal de Pruebas** | Ejecución de `flutter test` mostrando `01:10 +59: All tests passed!`. | Terminal / Consola de comandos. |
| **Terminal de Análisis** | Ejecución de `flutter analyze` mostrando `No issues found!`. | Terminal / Consola de comandos. |
| **Historial Git** | Commits de los tres integrantes (`Isaac`, `Yuuki-2026`, `INTI-ap` / módulo 2). | Terminal con `git log --oneline` o vista de commits en GitHub. |
| **CRUD Citas (App)** | Pantalla de lista de citas, formulario de creación y diálogo de confirmación de borrado. | Captura de la aplicación en el dispositivo/pantalla. |
| **CRUD Medicamentos (App)** | Lista con gesto `Dismissible` al deslizar para eliminar y formulario con selección de frecuencia (8h, 12h, 24h). | Captura de la aplicación en el dispositivo/pantalla. |
| **Tablero y Gráfica (App)** | Pantalla de inicio con la próxima cita, medicamentos pendientes, botón "Tomar" y gráfica de adherencia con `fl_chart`. | Captura de la aplicación en el dispositivo/pantalla. |
