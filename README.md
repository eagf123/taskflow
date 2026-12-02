# TaskFlow – Aplicación de gestión de tareas

## Descripción del proyecto

TaskFlow es una aplicación móvil desarrollada con Flutter y Dart que permite gestionar tareas mediante una API REST. El proyecto aplica una arquitectura organizada por funcionalidades, separación de responsabilidades y gestión de estados utilizando Provider.

Durante el desarrollo se implementaron operaciones HTTP para consultar, crear, actualizar y eliminar tareas. Además, se incorporó un sistema de manejo de errores que permite identificar problemas de conexión, tiempos de espera agotados y respuestas HTTP del servidor.

## Objetivo general

Desarrollar una aplicación móvil para gestionar tareas mediante operaciones CRUD, integrando servicios HTTP y mecanismos de recuperación ante errores.

## Tecnologías utilizadas

- Flutter 3.47.9
- Dart
- Android Studio
- Visual Studio Code
- Dio
- Provider
- GoRouter
- JSONPlaceholder API
- Git y GitHub

## Estructura del proyecto

```text
lib/
├── main.dart
├── app/
│   └── taskflow_app.dart
├── core/
│   ├── app_theme.dart
│   └── task_failure.dart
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
            ├── tasks_view_model.dart
            ├── task_list_screen.dart
            ├── task_detail_screen.dart
            └── task_form_screen.dart
```

## Funcionalidades implementadas

### 1. Listado de tareas

- Consulta las tareas desde una API REST.
- Presenta las tareas en una lista.
- Muestra el título y la prioridad.
- Permite acceder al detalle de cada tarea.
- Incluye actualización manual de la información.

### 2. Detalle de tareas

- Muestra el título.
- Presenta la descripción.
- Indica la prioridad.
- Muestra el estado de la tarea.
- Presenta el identificador del usuario.

### 3. Formulario de tareas

- Permite ingresar el título.
- Permite ingresar la descripción.
- Permite seleccionar la prioridad.
- Valida que los campos obligatorios estén completos.
- Comprueba que el título tenga al menos tres caracteres.

### 4. Operaciones CRUD mediante HTTP

| Operación | Método HTTP | Endpoint |
|---|---|---|
| Consultar tareas | GET | /todos |
| Crear tarea | POST | /todos |
| Actualizar tarea | PATCH | /todos/{id} |
| Eliminar tarea | DELETE | /todos/{id} |

La aplicación utiliza JSONPlaceholder como API REST de prueba.

## Sesión 11 – Explicar errores y permitir recuperarse

En esta sesión se incorporó un manejo de errores para mejorar la comunicación entre la aplicación y el servidor.

### 1. Excepción personalizada TaskFailure

Se creó el archivo:

`lib/core/task_failure.dart`

Esta clase permite mostrar mensajes comprensibles al usuario sin exponer directamente los detalles técnicos de las excepciones.

### 2. Manejo de errores en RemoteTaskRepository

Se incorporó el manejo de excepciones DioException y FormatException.

Los errores se clasifican de la siguiente manera:

| Tipo de error | Mensaje mostrado |
|---|---|
| Tiempo de espera agotado | El servidor tardó demasiado. |
| Respuesta HTTP | La API respondió con HTTP correspondiente. |
| Problema de conexión | Revisa tu conexión a internet. |
| Datos inesperados | La API devolvió datos inesperados. |

### 3. Actualización de TasksViewModel

Se mejoró el método `loadTasks()` para:

- Capturar excepciones TaskFailure.
- Mostrar mensajes específicos.
- Gestionar errores inesperados.
- Registrar detalles técnicos en la consola.
- Restablecer el estado de carga mediante `finally`.

### 4. Control de envíos repetidos

Se incorporó la variable `isSaving` para controlar las operaciones de creación, actualización y eliminación.

Esto permite evitar que una operación se ejecute repetidamente mientras existe una solicitud pendiente.

### 5. Recuperación ante errores

La pantalla principal conserva:

- Indicador de carga.
- Mensaje de error.
- Botón Reintentar.
- Botón para actualizar las tareas.

## Pruebas realizadas de la Sesión 11

### Prueba 1: Error de conexión

Procedimiento:

1. Desactivar temporalmente la conexión a internet.
2. Abrir TaskFlow.
3. Pulsar el botón Actualizar.
4. Comprobar el mensaje de error.

Resultado esperado:

`Revisa tu conexión a internet.`

### Prueba 2: Respuesta HTTP 404

Procedimiento:

1. Cambiar temporalmente el endpoint GET `/todos` por `/ruta-inexistente`.
2. Ejecutar la aplicación.
3. Pulsar Actualizar.
4. Comprobar la respuesta HTTP.

Resultado esperado:

`La API respondió con HTTP 404.`

Después de la prueba se restauró el endpoint original `/todos`.

### Prueba 3: Recuperación del servicio

1. Restaurar la conexión a internet.
2. Verificar que el endpoint sea `/todos`.
3. Ejecutar nuevamente TaskFlow.
4. Pulsar Actualizar.
5. Comprobar que se carguen las tareas.

Resultado esperado:

La aplicación recupera la conexión y muestra nuevamente el listado de tareas.

## Instalación y ejecución

### Requisitos

- Flutter instalado.
- Dart instalado.
- Android Studio o Visual Studio Code.
- Un emulador Android o dispositivo físico.
- Conexión a internet para consultar la API.

### Clonar el repositorio

```bash
git clone https://github.com/eagf123/taskflow.git
```

### Entrar al proyecto

```bash
cd taskflow
```

### Instalar dependencias

```bash
flutter pub get
```

### Formatear el código

```bash
dart format lib
```

### Analizar el proyecto

```bash
flutter analyze
```

### Ejecutar la aplicación

```bash
flutter run
```

## Dependencias principales

- `dio`: realizar solicitudes HTTP.
- `provider`: administrar el estado de la aplicación.
- `go_router`: gestionar la navegación entre pantallas.

## Control de versiones

El proyecto utiliza Git y GitHub para registrar los avances de desarrollo.

Commit correspondiente a la Sesión 11:

```bash
git add README.md lib test pubspec.yaml pubspec.lock
git commit -m "feat: mejorar manejo de errores"
git push origin main
```

## Resultado de la Sesión 11

Al finalizar esta sesión, TaskFlow incorpora mecanismos para distinguir fallos de conexión, tiempos de espera agotados y respuestas HTTP del servidor.

También permite mostrar mensajes comprensibles, reintentar la carga de tareas y controlar los envíos repetidos durante las operaciones CRUD.

## Autor

Eduardo García Flores

Proyecto académico: Desarrollo de aplicaciones móviles.

Repositorio GitHub:

https://github.com/eagf123/taskflow
