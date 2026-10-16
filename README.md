# 🏨 API Booking System

API RESTful desarrollada con **FastAPI**, **Pydantic** y **Uvicorn** que implementa el **CRUD básico de un sistema de reservas** (hotel). Permite crear, consultar, actualizar y eliminar reservas mediante endpoints HTTP.

## 📌 Descripción

Proyecto introductorio de desarrollo de APIs con Python. Los datos se validan con esquemas Pydantic y se almacenan **en memoria**, por lo que se pierden al reiniciar el servidor.

## 🧩 Modelo de datos

Cada reserva contiene:

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `int` | Identificador generado automáticamente. |
| `huesped` | `str` | Nombre del huésped. |
| `habitacion` | `int` | Número de habitación. |
| `precio_noche` | `float` | Precio por noche. |
| `notas` | `str` (opcional) | Notas adicionales. |

**Esquemas Pydantic:** `ReservaBase`, `ReservaCrear` (entrada), `ReservaActualizar` (actualización parcial) y `ReservaRespuesta` (salida).

## 🔗 Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/` | Mensaje de bienvenida del sistema. |
| `GET` | `/reservas/` | Lista todas las reservas. |
| `GET` | `/reservas/{reserva_id}/` | Consulta una reserva por su ID. |
| `POST` | `/reservas/` | Crea una nueva reserva. |
| `PUT` | `/reservas/{reserva_id}/` | Actualiza una reserva (campos parciales). |
| `DELETE` | `/reservas/{reserva_id}/` | Elimina una reserva. |

Las respuestas usan códigos HTTP `200`, `201` y `404` (cuando no existen reservas o el ID no se encuentra).

## 📁 Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `main.py` | Aplicación FastAPI: esquemas y endpoints. |
| `requirements.txt` | Dependencias del proyecto. |
| `diagrama_uml_reservas_hotel.pdf` | Diagrama UML del sistema de reservas. |

## 🛠️ Tecnologías

- Python 3.10 o superior
- FastAPI
- Pydantic
- Uvicorn

## 🚀 Cómo ejecutarlo

1. Clona el repositorio:
```bash
   git clone https://github.com/Astra-Dev01/API_Booking_System.git
   cd API_Booking_System
```
2. Instala las dependencias:
```bash
   pip install -r requirements.txt
```
3. Inicia el servidor:
```bash
   uvicorn main:app --reload
```
4. Abre la documentación interactiva en `http://127.0.0.1:8000/docs`.

## 🔮 Posibles mejoras

- Persistencia con base de datos (SQLite/PostgreSQL) en lugar de memoria.
- Generar IDs únicos (hoy se calculan con `len(reservas) + 1`, por lo que pueden repetirse tras eliminar reservas).
- Usar `HTTPException` y códigos de error estándar en lugar de respuestas `JSONResponse` manuales.
- Validaciones de negocio: fechas de entrada/salida y disponibilidad de habitaciones.
- Pruebas automatizadas y separación en capas (modelos, rutas, servicios).
- Excluir `__pycache__/` con un `.gitignore`.

## 👤 Autor

Desarrollado por [Astra-Dev01](https://github.com/Astra-Dev01).
