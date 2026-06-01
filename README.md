# Máquina de Café en Python

## Descripción

**Máquina de Café en Python** es una aplicación de consola desarrollada como proyecto académico que simula el funcionamiento básico de una máquina expendedora de café.

El sistema permite al usuario seleccionar diferentes tipos de café, registrar cada pedido en un archivo de historial y consultar posteriormente todos los pedidos realizados.

El proyecto fue desarrollado utilizando programación modular en Python, separando las responsabilidades en distintos módulos para facilitar el mantenimiento y la escalabilidad del código.

---

## Objetivos del Proyecto

- Practicar programación modular en Python.
- Implementar menús interactivos en consola.
- Trabajar con archivos de texto para almacenamiento persistente.
- Aplicar estructuras de control y funciones.
- Simular un sistema básico de gestión de pedidos.

---

## Funcionalidades

### Menú principal interactivo

El sistema presenta un menú con las siguientes opciones:

1. Pedir un café.
2. Ver historial de pedidos.
3. Salir del programa.

### Registro de pedidos

Cada vez que el usuario selecciona un café, el pedido se almacena automáticamente en un archivo de texto.

### Historial persistente

Los pedidos permanecen guardados incluso después de cerrar el programa.

### Gestión de errores

El sistema valida las opciones ingresadas por el usuario y muestra mensajes adecuados cuando se seleccionan opciones inválidas.

---

## Tipos de Café Disponibles

| Opción | Café |
|----------|----------|
| 1 | Espresso |
| 2 | Cappuccino |
| 3 | Latte |
| 4 | Americano |

---

## Arquitectura del Proyecto

```text
trabajo-final-maquina-cafe/
│
├── main.py
├── menu.py
├── pedidos.py
├── historial.py
└── pedidos.txt
```

### main.py

Archivo principal de ejecución.

Responsabilidades:

- Controlar el flujo general del programa.
- Mostrar el menú principal.
- Gestionar la navegación entre opciones.

### menu.py

Contiene la función encargada de mostrar el menú principal de la aplicación.

### pedidos.py

Gestiona:

- Selección de cafés.
- Registro de pedidos.
- Escritura en el archivo de historial.

### historial.py

Gestiona:

- Lectura del archivo de pedidos.
- Visualización del historial almacenado.

### pedidos.txt

Archivo generado automáticamente para almacenar los pedidos realizados por los usuarios.

---

## Tecnologías Utilizadas

- Python 3
- Programación modular
- Manejo de archivos de texto
- Consola interactiva

---

## Requisitos

### Software

- Python 3.8 o superior

Verificar instalación:

```bash
python --version
```

---

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/jedalosa/trabajo-final-maquina-cafe.git
```

### 2. Acceder al proyecto

```bash
cd trabajo-final-maquina-cafe
```

### 3. Ejecutar el programa

```bash
python main.py
```

---

## Ejemplo de Uso

```text
Bienvenido a la máquina de café

1. Pedir un café
2. Ver el historial de pedidos
3. Salir

Selecciona una opción: 1
```

### Selección de café

```text
Elige el café que prefieras

1. Espresso
2. Cappuccino
3. Latte
4. Americano

Opción: 2

Has pedido un Cappuccino. ¡Preparando tu café!
```

### Consulta del historial

```text
Historial de pedidos

1. Espresso
2. Cappuccino
3. Latte
```

---

## Persistencia de Datos

Los pedidos se almacenan en el archivo:

```text
pedidos.txt
```

Cada línea representa un pedido realizado.

Ejemplo:

```text
Espresso
Latte
Americano
Cappuccino
```

---

## Conceptos de Programación Aplicados

Este proyecto implementa:

- Funciones
- Módulos
- Importación de módulos
- Diccionarios
- Condicionales
- Bucles
- Manejo de excepciones
- Lectura de archivos
- Escritura de archivos
- Persistencia de datos

---

## Posibles Mejoras Futuras

- Agregar precios para cada café.
- Generar facturas automáticas.
- Implementar inventario de ingredientes.
- Agregar autenticación de usuarios.
- Crear una interfaz gráfica con Tkinter.
- Conectar el sistema a una base de datos SQLite.
- Generar reportes de ventas.
- Implementar estadísticas de consumo.

---

## Contribuciones

Las contribuciones son bienvenidas.

Si deseas mejorar este proyecto:

1. Haz un Fork del repositorio.
2. Crea una rama para tu mejora.
3. Realiza los cambios.
4. Envía un Pull Request.

---

## Licencia

Este proyecto se distribuye con fines educativos y académicos.

---

## Autor

Desarrollado como proyecto académico utilizando Python.

Si este proyecto te resulta útil, considera darle una estrella al repositorio en GitHub.
