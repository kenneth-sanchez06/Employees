# Práctica de Bases de Datos Relacionales y SQL sobre `employees`

Conjunto de scripts SQL para instalar, verificar, consultar y administrar la base de datos relacional `employees` en MySQL, abarcando consultas con `JOIN`, agregaciones, subconsultas, vistas, procedimientos almacenados y triggers de auditoría.

## Tecnologías
- MySQL / SQL (`InnoDB`, `DELIMITER`, vistas, procedimientos almacenados y triggers)

## Estructura del proyecto
```text
├── employees.sql: Crea la base de datos employees y las tablas employees, departments, dept_manager, dept_emp, titles y salaries, además de vistas auxiliares (dept_emp_latest_date y current_dept_emp) y la carga de datos mediante archivos .dump.
├── test_employees_md5.sql: Valida la integridad de la instalación comparando conteos de registros y sumas de verificación MD5 contra los valores esperados en expected_values.
├── Instalación de la base de datos Employees.sql: Comprueba la creación de la base de datos, las tablas principales y el conteo de filas de cada tabla.
├── Exploración inicial de la base de datos.sql: Inspecciona la estructura de columnas y tipos de datos mediante DESC sobre las seis tablas principales.
├── Consultas.sql: Reúne 12 consultas de selección, filtrado por fecha/vigencia ('9999-01-01'), JOIN, GROUP BY, HAVING, funciones de agregación y subconsultas (listado de empleados, contratación por año, departamentos actuales, métricas salariales, historial de puestos, gerentes y último puesto por empleado).
├── Vista.sql: Define la vista vista_empleados_actuales (unión de empleados activos, departamentos, puestos y salarios vigentes) y muestra consultas de filtrado y promedio salarial por departamento sobre ella.
├── Procedimientos almacenados.sql: Crea y prueba los procedimientos sp_buscar_empleados_por_apellido, sp_empleados_por_departamento y sp_resumen_salarial_departamento.
├── trigger.sql: Crea la tabla auditoria_salarios y el disparador trg_bd1_auditoria_insert_salario (AFTER INSERT ON salaries) para registrar automáticamente nuevos movimientos salariales junto con un ejemplo de prueba.
└── README.md
```

## Ejecución
- Asegúrate de contar con los archivos .dump y show_elapsed.sql del dataset employees junto con employees.sql y test_employees_md5.sql si deseas ejecutar la carga y prueba de integridad completa.
- Ejecuta los scripts en MySQL (desde consola o MySQL Workbench) en orden:
      - Carga e integridad: employees.sql y test_employees_md5.sql.
      - Verificación y estructura: Instalación de la base de datos Employees.sql y Exploración inicial de la base de datos.sql.
      - Consultas y objetos de base de datos: Consultas.sql, Vista.sql, Procedimientos almacenados.sql y trigger.sql

## Autor
Angel Kenneth Sánchez Sandoval
