
# IDE para conexión de bases de datos SQL (PostgreSQL) y NoSQL (MongoDB) con Flet

## 🧩 Descripción del proyecto
Este proyecto consiste en un entorno gráfico interactivo (**IDE**) desarrollado con el framework **Flet**, que permite conectarse y trabajar con dos motores de bases de datos distintos:
- **SQL:** PostgreSQL
- **NoSQL:** MongoDB

El sistema facilita la conexión, exploración, creación y ejecución de consultas tanto SQL como JSON desde una interfaz visual moderna. Además, se integra con **Docker Compose** para el despliegue de los servicios de base de datos de forma rápida y controlada.

Entre sus principales características:
- Conexión simultánea a PostgreSQL y MongoDB.
- Visualización de tablas o colecciones disponibles.
- Ejecución de consultas SQL y filtros JSON.
- Creación de nuevas bases de datos o colecciones.
- Interfaz intuitiva y diseño oscuro con DataTables dinámicas.

---

## ⚙️ Instrucciones de instalación y ejecución

### 1. Clonar el repositorio e instalar dependencias
```bash
git clone https://github.com/USUARIO/ide-db-flet
cd ide-db-flet
python -m venv .venv
.venv\Scripts\activate  # En Windows
# source .venv/bin/activate  # En Linux/Mac
pip install -r requirements.txt
```

### 2. Levantar los servicios de bases de datos con Docker
```bash
docker compose up -d
```
Esto iniciará dos contenedores:
- **Postgres 16:** Usuario `postgres`, Contraseña `fernando`, Puerto `5432`
- **MongoDB 7:** Usuario `admin`, Contraseña `admin123`, Puerto `27017`

### 3. Ejecutar el IDE
```bash
python main.py
```
La aplicación abrirá una ventana o interfaz web donde podrás seleccionar el tipo de base de datos, conectarte, listar tablas o colecciones y ejecutar consultas.

---

## 🗄️ Explicación de las bases de datos utilizadas

### PostgreSQL (SQL)
- **Versión:** 16
- **Tipo:** Relacional (SQL)
- **Conexión predeterminada:**
  - Host: `localhost`
  - Puerto: `5432`
  - Usuario: `postgres`
  - Contraseña: `fernando`

Soporta consultas estándar SQL (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, etc.) y muestra los resultados en tablas dinámicas dentro de la interfaz.

### MongoDB (NoSQL)
- **Versión:** 7
- **Tipo:** Documental (JSON / BSON)
- **Conexión predeterminada:**
  - Host: `localhost`
  - Puerto: `27017`
  - Usuario: `admin`
  - Contraseña: `admin123`

Permite ejecutar filtros JSON directamente, por ejemplo:
```json
{ "nombre": "Fernando" }
```

---

## 🖼️ Capturas de pantalla del sistema funcionando

se incluye en el pdf
---

## 💭 Reflexión personal
Durante el desarrollo del proyecto, uno de los mayores retos fue integrar el manejo de dos motores de bases de datos con naturalezas distintas (relacional y documental) bajo una misma interfaz de usuario. Se requirió diseñar una estructura modular capaz de interpretar resultados tanto en formato de filas y columnas (SQL) como en documentos (NoSQL).

Otro desafío fue la gestión visual mediante **Flet**, especialmente para representar resultados dinámicos en `DataTables` y mantener una experiencia fluida al actualizar consultas. Asimismo, el despliegue mediante **Docker Compose** permitió entender mejor el entorno de servicios y la configuración simultánea de contenedores.

De este proyecto aprendí la importancia de la modularidad, el manejo de excepciones en conexiones de red, y la optimización de interfaces interactivas que conectan múltiples tecnologías en tiempo real.

---

📌 **Autor:** Fernando Otuc Chan  
🎓 **Carnet:** 16874  
📅 **Fecha:** 26 de October de 2025  