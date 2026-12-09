# Investigación Didáctica: Arquitectura de Software y Clean Architecture en Flutter

> **Asignatura:** Desarrollo de Aplicaciones Móviles  
> **Objetivo:** Analizar la organización de código desde arquitecturas tradicionales hasta **Clean Architecture** en Flutter para construir aplicaciones móviles escalables, mantenibles y altamente testeables.

---

## Bloque 1: Conceptos Fundamentales de Arquitectura de Software

### 1.1 Definición general: ¿Qué es la arquitectura de software y por qué planificarla antes de programar?

La **arquitectura de software** es el conjunto de decisiones estructurales de alto nivel que definen cómo se divide un sistema en módulos o capas, qué responsabilidades cumple cada parte y cómo se comunican entre sí. No se trata solo de "dónde poner las carpetas", sino de definir **límites, contratos y direcciones de dependencia** que protejan la lógica del negocio frente a cambios de tecnología.

Planificarla antes de escribir código es fundamental porque:

1. **Reduce el costo del cambio:** cambiar una base de datos, un proveedor de API o un widget de interfaz no obliga a reescribir las reglas de negocio.
2. **Facilita el trabajo en equipo:** varios desarrolladores pueden trabajar en paralelo en distintas capas o *features* sin pisarse el código.
3. **Mejora la mantenibilidad y escalabilidad:** conforme la aplicación crece de 3 pantallas a 50, la complejidad permanece controlada.
4. **Habilita pruebas automatizadas (TDD):** una arquitectura bien separada permite probar reglas de negocio en milisegundos sin emuladores, red ni base de datos real.

---

### 1.2 Problema técnico: "Código Espagueti" (*Spaghetti Code*) y deuda técnica en desarrollo móvil

El **Código Espagueti** aparece cuando la interfaz de usuario, las peticiones HTTP, la base de datos local, la navegación y las validaciones de negocio viven mezcladas dentro de los mismos archivos o widgets (por ejemplo, un `StatefulWidget` de 800 líneas que llama directamente a `http.get`, parsea JSON, calcula totales con IVA y hace `setState`).

Sus consecuencias directas en desarrollo móvil son:

- **Alto acoplamiento:** modificar un endpoint o un campo JSON rompe directamente la pantalla.
- **Imposibilidad de probar:** no se puede probar un cálculo o validación sin levantar toda la UI y depender de internet o hardware (GPS, cámara).
- **Bugs en cascada:** arreglar un fallo en un lugar genera regresiones inesperadas en otros módulos.
- **Deuda técnica acumulada:** cada "atajo rápido" (*quick hack*) genera intereses en forma de tiempo perdido en futuras entregas. En aplicaciones móviles, donde el ciclo de lanzamientos en Play Store y App Store es constante y el hardware/OS cambia cada año, una deuda técnica alta paraliza la evolución del producto.

---

### 1.3 Patrones clásicos: MVC y MVVM

| Aspecto | MVC (Modelo–Vista–Controlador) | MVVM (Modelo–Vista–VistaModelo) |
| :--- | :--- | :--- |
| **Componentes** | **Model** (datos/negocio), **View** (UI), **Controller** (recibe eventos del usuario y coordina Model y View). | **Model** (datos/negocio), **View** (UI declarativa), **ViewModel** (expone estado observable y comandos). |
| **Flujo de comunicación** | La Vista envía acciones al Controlador, que actualiza el Modelo y decide qué Vista actualizar. | La Vista observa el estado del ViewModel (`ChangeNotifier`, `Stream`, `StateNotifier`) y se reconstruye automáticamente cuando este cambia. |
| **Acoplamiento en Flutter** | En Flutter la UI es declarativa (árbol inmutable de Widgets), por lo que un Controlador que manipula vistas imperativamente encaja menos natural. | Encaja de forma excelente con Flutter: la Vista es un `Widget` reactivo y el `ViewModel` expone estado inmutable o notificable sin importar widgets de Material/Cupertino. |
| **Testabilidad** | Media: el Controlador suele acoplarse a objetos de vista o ciclo de vida. | Alta: el `ViewModel` se prueba con pruebas unitarias puras inyectando dobles de prueba (*mocks/fakes*). |

---

## Bloque 2: Introducción a la Arquitectura Limpia (*Clean Architecture*)

### 2.1 Origen: Robert C. Martin ("Tío Bob") y su propósito arquitectónico

**Robert C. Martin**, conocido en la industria como **"Uncle Bob" ("Tío Bob")**, es uno de los autores del *Manifiesto Ágil* y referente de los principios **SOLID**. En 2012 propuso **Clean Architecture** (y lo profundizó en su libro homónimo de 2017) integrando ideas de arquitecturas previas como la *Arquitectura Hexagonal (Ports & Adapters)* de Alistair Cockburn y *Onion Architecture* de Jeffrey Palermo.

Su propósito central es claro: **minimizar el esfuerzo humano necesario para construir y mantener un sistema a lo largo de su vida**, logrando que los detalles técnicos (framework UI, base de datos, red, sensores) sean **plugins intercambiables** alrededor de las reglas de negocio.

---

### 2.2 La Regla de Dependencia (*The Dependency Rule*)

```mermaid
flowchart TB
    subgraph Outer["Capas Externas (Detalles técnicos)"]
        UI["Presentación / Widgets / UI"]
        Data["Datos / APIs / SQLite / SharedPreferences"]
    end
    subgraph Middle["Capa de Aplicación"]
        UC["Casos de Uso (Use Cases) & Interfaces de Repositorio"]
    end
    subgraph Inner["Núcleo (Centro)"]
        Ent["Entidades de Dominio (Reglas puras en Dart)"]
    end

    UI --> UC
    Data --> UC
    UC --> Ent
```

**Regla de oro:** *Las dependencias del código fuente SOLO pueden apuntar hacia adentro, nunca hacia afuera.*

Esto implica que:
- El **Dominio** (círculo interno) **no sabe nada** sobre si la interfaz usa Flutter, Web o consola, ni si los datos vienen de SQLite, Firebase o una API REST. No puede importar `package:flutter/material.dart`, `http`, `sqflite` ni `shared_preferences`.
- Las capas externas (**Presentación** y **Datos**) sí conocen al Dominio y se adaptan a los contratos que este define.
- Si cambia la librería HTTP, la versión de Flutter o el motor de base de datos, el círculo interno permanece intacto.

---

### 2.3 Ventajas clave de Clean Architecture

1. **Independiente de los frameworks (UI):** Flutter es una herramienta para dibujar la interfaz, no el dueño de las reglas de negocio. La lógica de dominio vive en **Dart puro** y podría reutilizarse en un servidor Dart, CLI o una nueva versión de UI sin reescribirla.
2. **Altamente testeable (Pruebas unitarias y TDD):** Al no depender de UI, red, GPS ni base de datos real, las entidades, casos de uso y ViewModels se prueban con `flutter test` en milisegundos usando dobles en memoria.
3. **Independiente de agentes externos (Bases de datos o APIs):** Puedes cambiar `SharedPreferences` por `SQLite`, o pasar de una API REST a GraphQL o un modo *offline* demo, implementando únicamente una nueva clase en la capa de datos sin tocar una sola línea del dominio.

---

## Bloque 3: Implementación de Arquitectura Limpia en Flutter

### 3.1 Estructura de carpetas recomendada (por *feature* y por capas)

```text
lib/
├── core/                         # Utilidades comunes, temas, manejo de errores, red global
│   ├── error/
│   │   └── failures.dart
│   ├── theme/
│   │   └── app_theme.dart
│   └── network/
│       └── api_client.dart
└── features/                     # Funcionalidades de la app (Ej: auth, productos, carrito)
    └── productos/
        ├── domain/               # Capa más pura (Dart puro, sin Flutter ni paquetes externos)
        │   ├── entities/
        │   │   └── producto.dart
        │   ├── repositories/
        │   │   └── producto_repository.dart   # Contrato (abstract class)
        │   └── usecases/
        │       └── obtener_productos.dart
        ├── data/                 # Implementación técnica de datos
        │   ├── models/
        │   │   └── producto_model.dart        # Mapeo JSON <-> Entidad
        │   ├── datasources/
        │   │   ├── producto_remote_datasource.dart
        │   │   └── producto_local_datasource.dart
        │   └── repositories/
        │       └── producto_repository_impl.dart
        └── presentation/         # UI + Gestor de estado
            ├── bloc/ (o providers/ o viewmodel/)
            │   └── productos_cubit.dart
            ├── pages/
            │   └── productos_page.dart
            └── widgets/
                └── producto_card.dart
```

---

### 3.2 Responsabilidad de cada capa en Flutter

#### 1. Capa de Dominio (`domain/`)
Es el corazón de la aplicación y la capa **más aislada y pura** (100% Dart puro, cero imports de Flutter o librerías de terceros):
- **Entidades (`entities/`):** Objetos de negocio con sus reglas e invariantes (por ejemplo, `Producto`, `Carrito`, `Partida`). No contienen lógica de JSON ni anotaciones de SQLite.
- **Casos de Uso (`usecases/`):** Representan una acción concreta que el usuario o sistema puede realizar (por ejemplo, `ObtenerProductos`, `RegistrarAportacion`, `CobrarVenta`). Orquestan entidades y contratos de repositorio.
- **Interfaces de Repositorio (`repositories/`):** Clases abstractas que definen **qué** operaciones de datos necesita el dominio, sin decir **cómo** se ejecutan.

#### 2. Capa de Datos (`data/`)
Se encarga de obtener, transformar y persistir información desde el mundo exterior:
- **Modelos (`models/`):** Extienden o mapean hacia las Entidades del dominio y añaden serialización (`fromJson`, `toJson`, `fromMap`, `toMap`). Así, si la API cambia el nombre de una clave JSON, solo se modifica el Modelo y no la Entidad.
- **Fuentes de Datos (`datasources/`):** Clases concretas que hablan directamente con tecnologías externas:
  - *Remote Data Source:* peticiones HTTP con `http` o `dio` a una API REST.
  - *Local Data Source:* almacenamiento local con `sqflite`, `shared_preferences` o caché en memoria.
- **Implementación de Repositorios (`repositories/`):** Implementan los contratos definidos en `domain/repositories/`, decidiendo si leer de caché local o API remota y traduciendo excepciones técnicas a fallos de dominio.

#### 3. Capa de Presentación (`presentation/`)
Responsable exclusivamente de mostrar información y capturar interacciones del usuario:
- **Widgets / Páginas (`pages/`, `widgets/`):** Interfaz declarativa de Flutter. No contienen lógica de negocio ni llamadas HTTP directas.
- **Gestor de Estado (`BLoC`, `Riverpod`, `Provider` o `ChangeNotifier`/ViewModel):** Actúa como puente entre la UI y los Casos de Uso del dominio:
  - **BLoC / Cubit:** basado en flujos de eventos y estados inmutables; excelente para apps grandes y trazabilidad estricta.
  - **Riverpod:** inyección de dependencias y gestión de estado reactiva segura en tiempo de compilación, sin depender de `BuildContext`.
  - **Provider / `ChangeNotifier`:** ligero, oficial y muy directo para conectar `ViewModel` con `ListenableBuilder` / `Consumer`.

---

### 3.3 Inversión de Dependencias y el Patrón *Repository*

En una arquitectura tradicional, el dominio llamaría directamente a la base de datos o a la API (`Dominio → Datos`), violando la Regla de Dependencia.

Con el **Principio de Inversión de Dependencias (D de SOLID)** y el **Patrón Repository**, invertimos la flecha mediante un contrato:

```mermaid
flowchart LR
    UC["Caso de Uso (domain/)"] --> RepoIf["«abstract» ProductoRepository (domain/)"]
    RepoImpl["ProductoRepositoryImpl (data/)"] -. implementa .-> RepoIf
    RepoImpl --> DS["Remote / Local DataSource (data/)"]
```

**Ejemplo mínimo en Dart:**

```dart
// 1. Contrato en domain/repositories/producto_repository.dart (Dart puro)
abstract class ProductoRepository {
  Future<List<Producto>> obtenerTodos();
}

// 2. Caso de uso en domain/usecases/obtener_productos.dart (solo conoce el contrato)
class ObtenerProductos {
  final ProductoRepository repository;
  const ObtenerProductos(this.repository);

  Future<List<Producto>> call() => repository.obtenerTodos();
}

// 3. Implementación real en data/repositories/producto_repository_impl.dart
class ProductoRepositoryImpl implements ProductoRepository {
  final ProductoRemoteDataSource remote;
  const ProductoRepositoryImpl(this.remote);

  @override
  Future<List<Producto>> obtenerTodos() async {
    final modelos = await remote.fetchProductos();
    return modelos.map((m) => m.toEntity()).toList();
  }
}
```

De este modo:
1. `domain/` **solo depende de sí mismo** (`ProductoRepository`).
2. `data/` apunta hacia adentro implementando `ProductoRepository`.
3. En pruebas unitarias basta crear un `FakeProductoRepository implements ProductoRepository` en memoria, sin modificar ni una sola línea del caso de uso ni de la UI.

---

## Conclusión

Adoptar **Clean Architecture** en Flutter transforma proyectos frágiles en software profesional: separa la presentación reactiva de las reglas puras en Dart, aísla las dependencias externas mediante el patrón *Repository* e inversión de dependencias, y permite aplicar **TDD** de forma rápida y confiable durante todo el ciclo de vida de la aplicación.
