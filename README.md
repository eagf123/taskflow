# TaskFlow – Aplicación de gestión de tareas

Aplicación móvil desarrollada con Flutter y Dart para gestionar tareas mediante una interfaz sencilla, organizada y conectada a una API REST.

## Información del proyecto

- **Proyecto:** TaskFlow
- **Tecnología:** Flutter
- **Lenguaje:** Dart
- **Arquitectura:** Separación por capas (Data, Domain y Presentation)
- **Gestión de estado:** Provider y ChangeNotifier
- **Navegación:** GoRouter
- **Cliente HTTP:** Dio
- **API REST:** JSONPlaceholder
- **Pruebas:** flutter_test

## Objetivo

Desarrollar una aplicación móvil que permita visualizar, consultar, crear, actualizar y eliminar tareas, aplicando buenas prácticas de arquitectura, consumo de servicios REST y pruebas automatizadas.

## Funcionalidades implementadas

### Sesiones anteriores

- Creación del proyecto Flutter.
- Configuración de la aplicación TaskFlow.
- Pantalla de bienvenida.
- Modelo de datos Task.
- Listado de tareas.
- Visualización del detalle de cada tarea.
- Organización del código por capas.
- Navegación mediante GoRouter.
- Gestión del estado con Provider.
- Repositorio local y remoto.

### Sesión 9 – Lectura de tareas desde API REST

- Configuración de Dio.
- Conexión con JSONPlaceholder.
- Consulta de tareas mediante HTTP GET.
- Conversión de respuestas JSON al modelo Task.
- Filtrado de tareas por usuario.
- Visualización de estados de carga, error y lista vacía.

### Sesión 10 – Operaciones HTTP

- Implementación de operaciones CRUD.
- Creación de tareas mediante HTTP POST.
- Actualización de tareas mediante HTTP PUT.
- Eliminación de tareas mediante HTTP DELETE.
- Separación de responsabilidades entre API y repositorio.

### Sesión 11 – Formulario de tareas

- Creación de `TaskFormScreen`.
- Validación del título.
- Validación de la descripción.
- Selección de prioridad.
- Preparación de nuevos datos mediante `TaskDraft`.
- Navegación y retorno de datos mediante GoRouter.

### Sesión 12 – Pruebas automatizadas

Implementación de pruebas unitarias y de widgets utilizando `flutter_test`.

Se utiliza un repositorio falso (`FakeTaskRepository`) para ejecutar las pruebas sin depender de internet ni consultar la API real.

Pruebas implementadas:

1. **Modelo Task:** comprueba la conversión de JSON y los valores predeterminados.
2. **TasksViewModel:** comprueba la carga de una lista vacía y la ausencia de errores.
3. **Formulario:** verifica que no se pueda guardar una tarea sin escribir un título.
4. **Lista de tareas:** comprueba que se muestre el mensaje correspondiente cuando no existen tareas.

## Arquitectura del proyecto

```text
lib/
├── main.dart
├── app/
│   └── taskflow_app.dart
├── core/
│   └── app_theme.dart
└── features/
    └── tasks/
        ├── data/
        │   ├── local_task_repository.dart
        │   ├── remote_task_repository.dart
        │   ├── task_api_service.dart
        │   └── task_repository.dart
        ├── domain/
        │   └── task.dart
        └── presentation/
            ├── task_detail_screen.dart
            ├── task_form_screen.dart
            ├── task_list_screen.dart
            └── tasks_view_model.dart

test/
├── fake_task_repository.dart
├── task_model_test.dart
├── tasks_view_model_test.dart
└── task_widgets_test.dart
```

## Tecnologías y dependencias

- Flutter y Dart.
- Provider.
- GoRouter.
- Dio.
- Flutter Test.

Las dependencias se encuentran configuradas en `pubspec.yaml`.

## API utilizada

Se utiliza JSONPlaceholder como servicio REST de prueba.

URL base:

https://jsonplaceholder.typicode.com

Recurso de tareas:

https://jsonplaceholder.typicode.com/todos

Las solicitudes utilizan el identificador de usuario configurado en `TaskApiService`.

**Nota:** JSONPlaceholder es una API de demostración. Las operaciones de escritura no representan persistencia real en una base de datos.

## Instalación y ejecución

Clonar el repositorio:

```bash
git clone https://github.com/eagf123/taskflow.git
```

Entrar en la carpeta:

```bash
cd taskflow
```

Instalar dependencias:

```bash
flutter pub get
```

Analizar el proyecto:

```bash
flutter analyze
```

Ejecutar la aplicación:

```bash
flutter run
```

## Ejecutar las pruebas

Para formatear el código:

```bash
dart format lib test
```

Para ejecutar todas las pruebas automatizadas:

```bash
flutter test
```

Las pruebas utilizan `FakeTaskRepository` para evitar llamadas a servicios externos.

### Resultado esperado

Cuatro pruebas aprobadas:

- Conversión del modelo JSON.
- Carga vacía del ViewModel.
- Validación del formulario.
- Visualización del estado vacío de la lista.

## Control de versiones

El proyecto utiliza Git y GitHub para el seguimiento de cambios.

Repositorio:

https://github.com/eagf123/taskflow

Commit de la sesión 12:

```bash
git add README.md lib test pubspec.yaml pubspec.lock

git commit -m "test: cubrir flujo esencial de tareas"

git push origin main
```

## Autor

**Eduardo García Flores**

Proyecto académico desarrollado como parte del curso de Desarrollo de Aplicaciones Móviles.

---

**Estado del proyecto:** Desarrollo progresivo hasta la sesión 12, con implementación de pruebas automatizadas para los componentes principales de TaskFlow.