# Ejemplo TP Final – Northwind

Entorno de análisis con **PostgreSQL + pgAdmin + Metabase** sobre la base de ejemplo [Northwind](dataset/northwind.sql) (ventas de una distribuidora de alimentos: clientes, pedidos, productos, empleados y envíos).

## Cómo levantarlo

```bash
cp .env.sample .env      # completar usuarios, contraseñas y puertos
docker compose up -d
```

La primera vez, Postgres carga `dataset/northwind.sql` automáticamente.

| Servicio | URL                                | Acceso                                              |
|----------|------------------------------------|-----------------------------------------------------|
| Postgres | `postgres-db:5432` (solo red interna de Docker) | `POSTGRES_USER` / `POSTGRES_PASSWORD`  |
| pgAdmin  | http://localhost:${PGADMIN_PORT}   | `PGADMIN_DEFAULT_EMAIL` / `PGADMIN_DEFAULT_PASSWORD` |
| Metabase | http://localhost:${METABASE_PORT}  | se crea el usuario en el primer ingreso             |

Para conectar pgAdmin o Metabase a la base, usar host **`postgres-db`**, puerto **`5432`** y la base `POSTGRES_DB`.

## Notas

- Para recargar el dataset desde cero: `docker compose down -v && docker compose up -d` (**borra todos los datos**, incluidos los dashboards de Metabase).
- Metabase guarda su configuración en un volumen propio, así no mezcla sus tablas con Northwind.
