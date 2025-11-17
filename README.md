# 🔐 Proyecto: Gestión de Cursos con Spring Security

Aplicación web simple desarrollada en Spring Boot que implementa un CRUD de Cursos protegido con Spring Security. El objetivo principal es demostrar la autenticación y autorización basadas en roles.

Este proyecto gestiona dos tipos de usuarios:
* **ADMIN:** Control total (Crear, Leer, Editar, Eliminar Cursos).
* **USER:** Permisos limitados (Solo puede Leer Cursos).

## ✨ Características Principales

* **Sistema de Login:** Formulario de inicio de sesión personalizado (`/login`).
* **Seguridad por Roles:** URLs y botones protegidos usando `hasRole()` y `sec:authorize`.
* **Gestión de Cursos (CRUD):** Funcionalidad completa para administrar cursos.
* **Diseño Personalizado:** Interfaz restilizada con un tema "Corporate Blue" (azul/oscuro) usando Bootstrap 5 y CSS.
* **Error Handling:** Página de error `403` (Acceso Denegado) personalizada.
* **Datos de Inicio:** Creación automática de usuarios (`admin` y `user`) al arrancar.

## 🛠️ Tecnologías Utilizadas

* **Backend:**
    * Spring Boot
    * Spring Security 6
    * Spring Data JPA
    * Thymeleaf (Server-Side Rendering)
* **Base de Datos:**
    * MySQL
* **Frontend:**
    * Bootstrap 5
    * HTML5 / CSS3
* **Build:**
    * Maven

## 🚀 Puesta en Marcha

Sigue estos pasos para ejecutar el proyecto localmente.

### 1. Prerrequisitos
* JDK 17 o superior.
* Maven 3+.
* Un servidor MySQL en funcionamiento.

### 2. Configuración de la Base de Datos

El proyecto espera una base de datos llamada `security_db`.

Abre tu cliente de MySQL (Workbench, etc.) y ejecuta:
```sql
CREATE DATABASE security_db;
spring.datasource.url=jdbc:mysql://localhost:3306/security_db
spring.datasource.username=root
spring.datasource.password=tu_contraseña

4. Ejecutar la Aplicación
Puedes ejecutar la aplicación desde tu IDE o usando Maven en la terminal:

👤 Usuarios de Prueba
El sistema crea dos usuarios automáticamente gracias al archivo DataInitializer.java.

Rol,Usuario,Contraseña
Administrador,admin,12345
Usuario,user,12345

🗂️ Estructura del Proyecto
src/main/
├── java/tarea11/demo
│   ├── config/         # (SpringSecurityConfig, DataInitializer, etc.)
│   ├── controller/     # (CursoController, MainController)
│   ├── entities/       # (Curso, Rol, Usuario)
│   ├── persistence/    # (CursoDao, UsuarioDao)
│   └── services/       # (CursoService, UsuarioService)
│
└── resources/
    ├── static/css/
    │   └── styles.css  # (¡Aquí está el diseño personalizado!)
    ├── templates/
    │   ├── cursos/
    │   │   ├── form.html
    │   │   ├── listar.html
    │   │   └── ver.html
    │   ├── layout/
    │   │   ├── error_403.html
    │   │   ├── home.html
    │   │   └── login.html
    └── application.properties

👨‍💻 Autor
Yair Araujo