========================================================================
                       TASKHUB - PLATAFORMA WEB
          Gestión de Proyectos y Tareas Colaborativas en Tiempo Real
========================================================================

1. DESCRIPCIÓN GENERAL Y PROPÓSITO
------------------------------------------------------------------------
TaskHub es una aplicación web interactiva diseñada para la organización y 
seguimiento de proyectos académicos y profesionales. Ofrece control de 
acceso por roles (RBAC), gestión de proyectos con asignación de equipos 
(relación N:M), administración de tareas (CRUD) y utilidades en tiempo real.

2. ARQUITECTURA Y TECNOLOGÍAS
------------------------------------------------------------------------
- Front-End: HTML5 (validación semántica y nativa), CSS3 (Bootstrap 5.3),
  FontAwesome 6 y Vanilla JavaScript (ES6+).
- Back-End: PHP 8.x con arquitectura modular y control de sesiones.
- Base de Datos: MySQL 8.x (`taskhub_db`) con 5 tablas relacionales 
  (`usuarios`, `proyectos`, `tareas`, `comentarios`, `asignaciones`).
- Seguridad: Cifrado bcrypt (`password_hash` y `password_verify`), 
  consultas preparadas con mysqli para prevenir Inyección SQL y control 
  de acceso mediante sesiones HTTP.

3. ESTRUCTURA DE ARCHIVOS PRINCIPALES
------------------------------------------------------------------------
- /includes/conexion.php : Conexión centralizada a MySQL con mysqli.
- /includes/header.php   : Encabezado general, barra de navegación y control de sesión.
- /includes/footer.php   : Pie de página y carga de scripts globales.
- index.php              : Pantalla principal, widget de reloj/fecha y calculadora de horas.
- registro.php           : Módulo de creación de cuenta con validaciones y hash de contraseña.
- login.php              : Autenticación de usuarios e inicio de sesión.
- logout.php             : Destrucción limpia de sesiones e invalidación de cookies.
- proyectos.php          : Dashboard central de CRUD de proyectos, tareas y asignación de equipo.
- /js/validation.js      : Validaciones en cliente (Front-End) y control del envío POST.
- /js/calculator.js      : Estimación de horas laborales y conversión a horas/minutos.
- /js/main.js            : Actualización en tiempo real de fecha y hora.
- schema.sql             : Script DDL de creación de la base de datos y sus 5 tablas relacionales.

4. INSTRUCCIONES RÁPIDAS DE INSTALACIÓN
------------------------------------------------------------------------
1. Copiar la carpeta del proyecto en el directorio servidor (`htdocs` o `www`).
2. Importar `schema.sql` en MySQL a través de phpMyAdmin o línea de comandos.
3. Configurar credenciales en `includes/conexion.php` si varían de `localhost` / `root` / sin clave.
4. Acceder vía navegador a `http://localhost/htdocs/index.php`.
========================================================================