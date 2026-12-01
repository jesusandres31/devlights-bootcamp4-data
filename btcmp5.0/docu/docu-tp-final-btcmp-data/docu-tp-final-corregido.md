# TP Final | Bootcamp Data & Cloud

## Objetivo

Que el grupo realice un trabajo de ingeniería y análisis de datos aplicando los conceptos y herramientas vistos en clase. A partir de una base de datos transaccional normalizada, se va a desnormalizar y armar un modelo analítico (por ejemplo, un modelo estrella), con criterios claros sobre cómo y por qué armarlo. Luego, conectar esa base analítica a una herramienta de BI y crear dashboards que reflejen KPIs importantes para el negocio.

Por último, desplegar la solución en internet, preferentemente en la nube, para que esté disponible para sus usuarios. En esta etapa el alumno pone en práctica conceptos de Linux, Git, Docker, AWS y networking (como la apertura de puertos), de forma que pueda realizar tareas propias tanto del ingeniero como del analista de datos.

## Consignas

1. Conseguir una base de datos transaccional en PostgreSQL, con varias tablas y al menos una relación N:N. Preferentemente, con miles de registros.
2. A partir de ella, crear la base de datos analítica, desnormalizando y armando un modelo estrella (o el modelo que aplique a su caso).
3. Conectar la base analítica a una herramienta de BI y crear gráficos con criterio.
4. Desplegar la solución en internet, preferentemente en la nube.
5. Entregar un informe que explique:
   - De qué se trata la base de datos transaccional.
   - Qué criterios se tuvieron en cuenta para la desnormalización.
   - Qué criterios se tuvieron en cuenta para crear el dashboard.
   - Qué herramientas, servicios y lenguajes se usaron, y para qué.
   - Un diagrama simple que resuma todo el TP (ejemplo abajo).

## Ejemplo de TP

### DB transaccional

Elegimos Northwind, una base de datos de ejemplo creada originalmente por Microsoft. Representa a "Northwind Traders", una empresa ficticia que importa y exporta productos alimenticios, y registra sus operaciones de venta: quién compra, qué productos se venden, quién atiende cada pedido y cómo se envía.

Sus tablas principales son:

- **orders** y **order_details:** los pedidos y su detalle (producto, cantidad, precio y descuento).
- **customers:** los clientes.
- **products**, **categories** y **suppliers:** el catálogo de productos, sus categorías y proveedores.
- **employees**, **territories** y **region:** los empleados de ventas y las zonas que tienen asignadas.
- **shippers:** las empresas de transporte.

Cumple con la consigna de tener relaciones N:N: un pedido tiene muchos productos y un producto aparece en muchos pedidos (resuelto con `order_details`), y lo mismo ocurre entre empleados y territorios (`employee_territories`). Tiene alrededor de 830 pedidos y más de 2.000 líneas de detalle.

### Criterios de desnormalización

Antes de escribir SQL, definimos qué preguntas de negocio queremos responder: ¿cuánto vendemos por producto, por categoría, por país del cliente, por empleado, por mes y por empresa de envío? A partir de eso armamos un **modelo estrella**:

- **Tabla de hechos (`fact_sales`):** el evento que medimos es la **venta**. Cada fila es **una línea de pedido** (un producto dentro de un pedido), el nivel más detallado disponible, desde el cual se puede sumar a cualquier nivel. Se arma a partir de `orders` + `order_details` y guarda las claves de las dimensiones y las métricas: cantidad, precio unitario, descuento y monto total (`cantidad * precio * (1 - descuento)`).
- **Dimensiones:** cada "por…" de las preguntas es una dimensión: `dim_customer` (quién compra), `dim_product` (qué se vende), `dim_employee` (quién vende), `dim_shipper` (cómo se envía) y `dim_date` (cuándo ocurre: año, trimestre, mes y día, generada desde la fecha del pedido).
- **Desnormalización:** `dim_product` junta en una sola tabla lo que en Northwind está separado en `products`, `categories` y `suppliers`, así no hace falta hacer esos JOINs en cada consulta.
- **Respetar la granularidad:** el flete (`freight`) es un dato por pedido, no por línea, por eso no se incluye en la tabla de hechos: si se copiara en cada línea, al sumarlo se contaría varias veces.
- **Por qué no una sola tabla gigante:** los nombres de categoría, proveedor, país, etc. se repetirían en cada línea. Separando en dimensiones, la tabla de hechos queda angosta (claves + números) y cada dimensión se puede consultar y filtrar por sí sola.

Las tablas se crean con `CREATE TABLE ... AS SELECT` en un schema aparte, para no mezclar el modelo analítico con el transaccional.

### Criterios de creación del dashboard

Para cada gráfico partimos de una pregunta de negocio y elegimos la visualización que mejor la responde. Organizamos el dashboard en cuatro pestañas que van de lo general (cuánto vendemos) a lo particular (quién, qué y dónde).

**KPIs**

- **Ventas totales y cantidad de órdenes:** visualización **Número**, porque responden "¿cuánto en total?" con un solo valor que se lee de un vistazo.

**Tendencias**

- **Ventas y órdenes anuales:** **líneas**, porque muestran cómo evolucionó el negocio en el tiempo.
- **Ventas por mes del año:** **barras**, para comparar los meses entre sí y detectar estacionalidad.

**Ranking**

- **Top 10 clientes, ranking de vendedores y top 10 productos:** **barras horizontales ordenadas de mayor a menor**, porque responden "¿quién es más grande?" y así los nombres largos se leen bien. Limitamos a 10 para no saturar el gráfico.

**Segmentación**

- **Ventas por país:** **mapa**, porque la ubicación se entiende más rápido en un mapa que en una lista.
- **Ventas por categoría:** **dona**, porque muestra qué parte del total aporta cada categoría y, al ser pocas, las porciones se distinguen bien.

**Criterios generales**

- **Filtros comunes:** por categoría y por año, que actualizan todos los gráficos a la vez.
- **Una métrica, una sola fórmula:** la venta se calcula siempre igual, para que dos gráficos nunca muestren números distintos para lo mismo.
- **Conectado a la base analítica:** Metabase consulta el modelo estrella y no la base transaccional, para no cargar el sistema con el que opera la empresa.

### Herramientas utilizadas

- **PostgreSQL y SQL:** base de datos transaccional y analítica, y creación del modelo estrella.
- **pgAdmin:** administrar la base y ejecutar las consultas.
- **Metabase:** gráficos y dashboards.
- **Docker y Docker Compose:** levantar los servicios en contenedores.
- **Git y GitHub:** versionar el proyecto y clonarlo en el servidor.
- **AWS EC2 (Linux):** servidor en la nube donde se despliega la solución.
- **AWS Security Group:** abrir los puertos de acceso.

### Diagrama

[imagen]

---

# Ejemplo del TP final por defecto utilizando Northwind

## ACLARACIONES

**SOBRE LA ENTREGA:** esto es solo un ejemplo para guiarse, pero el TP no tiene que hacerse NECESARIAMENTE así. También puede usarse como TP final por defecto si no consiguen otra base de datos transaccional y quieren usar Northwind. Acá se muestra todo paso a paso, pero NO se espera que la entrega tenga ese nivel de detalle en imágenes y descripciones.

**SOBRE EL DATASET:** por conveniencia y tiempo, en este ejemplo no vamos a hacer las cosas del todo "bien": vamos a commitear los datos (`*.sql`) en el repositorio.

EN UN PROYECTO REAL ESTO NO SE HACE. Git es para versionar código fuente, no backups ni datos; si lo hicimos en el bootcamp (con `datasets/northwind.sql` y `datasets/minimercado.sql`) fue solo por practicidad, pero es una mala práctica. Para guardar y mover datos existen otras herramientas, por ejemplo: almacenamiento de objetos como AWS S3 o Azure Blob Storage, backups con `pg_dump`/`pg_restore`, o herramientas de versionado de datos como DVC.

Quien quiera hacerlo "bien" está invitado, y puede consultarnos lo que necesite. En ese caso, no debería commitear los datos: puede usar la carpeta `datasets` solo como lugar de trabajo (local o en el servidor) e ignorar su contenido en el `.gitignore`. El trabajo se dividiría en dos pasos: desnormalizar y crear la base analítica localmente, y luego subir ese dump a AWS S3. Como vimos en las clases de nube, habría que darle permisos a la EC2 para leer el bucket, descargar el dump, hacer el restore en el servidor y conectarlo a Metabase. Este ejemplo está pensado para ser simple, así nadie (ni los más principiantes) se queda sin hacer el TP final.

**SOBRE LA SEGURIDAD:** es fundamental que cambien los valores del `.env` y NO USEN los que vienen por defecto en `.env.example`. Hay bots escaneando todo el tiempo los servidores expuestos a internet: si dejan contraseñas fáciles, es cuestión de horas o minutos para que los hackeen. De hecho, exponer estos servicios ya es inseguro de por sí; hay temas de VPC, firewall, whitelists, etc. que no vamos a ver por cuestiones de tiempo, pero como mínimo usen contraseñas seguras. Pueden usar un generador de contraseñas, por ejemplo: https://www.lastpass.com/features/password-generator

---

## ARRANCAMOS

### Creación del repositorio

Vamos a usar Northwind en su versión para PostgreSQL.
Fuente: https://github.com/pthom/northwind_psql

Creamos un repositorio de trabajo.

[imagen]

Abrimos una terminal y clonamos el repo vacío en el directorio que queramos (en mi caso, `~/projects/devlights`).

**Aclaración:** lo clono de esta forma:

```
git clone https://<gh_user>:<gh_token>@github.com/<gh_repository_owner>/<gh_repository>.git
```

Uso `<gh_user>:<gh_token>` porque en esta PC ya tengo sesión iniciada con otra cuenta de GitHub; así, este repo en particular usa la otra cuenta.

[imagen]

Abro el repo en VS Code y creo los archivos y carpetas necesarios. Pueden copiar los archivos de mi repo (https://github.com/jesusandres31/tp-final-btcmp5), pero súbanlos a SU propio repo.

Por favor, lean el `README.md`.

[imagen]

Hacemos push de los cambios.

[imagen]

### Instancia EC2: configuración inicial

Creamos una instancia EC2 elegible para la capa gratuita (free tier eligible).

[imagen]

En "Instance type" elegimos la de 2 GB de RAM, que es el mínimo que necesita Metabase.

[imagen]

Hacemos clic en "Create new key pair".

[imagen]

### Instancia EC2: Network settings

**IMPORTANTE:** en "Network settings", asegúrense de que la instancia esté en una VPC con acceso a internet (más información en el material de la clase de AWS EC2).

En "Auto-assign public IP" ponemos "Enable", porque vamos a entrar a Metabase y pgAdmin usando la IP. No vamos a configurar un dominio para acotar el TP; quien quiera, puede hacerlo.

En "Security groups" elegimos "Create security group", ya que más adelante vamos a abrir los puertos de pgAdmin y Metabase.

En las "Inbound rules" verificamos que esté habilitado SSH (puerto 22) para poder conectarnos a la instancia. Los puertos de pgAdmin y Metabase los abrimos más adelante.

[imagen]

### Instancia EC2: Storage

En "Storage" dejamos el volumen EBS por defecto.

[imagen]

### Instancia EC2: Summary y creación

Revisamos que todo esté configurado correctamente y lanzamos la instancia.

[imagen]
[imagen]

### Conexión a la instancia

Entramos a la instancia recién creada y hacemos clic en "Connect".

[imagen]
[imagen]

### Configuración de la instancia EC2 (Linux)

Instalamos Git:

```
sudo dnf update -y
sudo dnf install git -y
git --version
```

[imagen]

Instalamos Docker:

```
sudo dnf install docker -y
sudo systemctl enable --now docker
sudo usermod -aG docker ec2-user
docker --version
```

[imagen]

Instalamos Docker Compose:

```
sudo mkdir -p /usr/local/lib/docker/cli-plugins
sudo curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 -o /usr/local/lib/docker/cli-plugins/docker-compose
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
docker compose version
```

[imagen]

Clonamos el repo y entramos a la carpeta.

[imagen]

Configuramos el `.env` como explica el `README.md`.

[imagen]

Creamos el `.env` con `cp .env.example .env`.

**¡¡MUY IMPORTANTE!!:** editen el archivo y cambien usuarios y contraseñas. Esto va a estar expuesto a internet y, con credenciales fáciles, nos pueden hackear.

**OTRA ACLARACIÓN:** usen solo caracteres alfanuméricos, porque PostgreSQL no siempre procesa bien los símbolos.

Abrimos el archivo con el editor "nano" (`sudo nano .env`), actualizamos las contraseñas, guardamos con `Ctrl + O` (y Enter) y salimos con `Ctrl + X`.

Con `cat .env` verificamos que se hayan guardado los cambios.

[imagen]
[imagen]

### Levantamos los servicios con Docker

Levantamos los servicios con `sudo docker compose up -d` y verificamos que estén corriendo con `sudo docker ps`.

[imagen]

### Obtener la IP pública de la instancia

**ACLARACIÓN:** como NO configuramos una "Elastic IP" (servicio de AWS que asigna una IP pública fija), cada vez que se reinicie la instancia va a cambiar su IP pública. Tengan esto en cuenta, porque es la IP que usamos para entrar a pgAdmin y Metabase desde el navegador.

La IP pública actual aparece en los detalles de la instancia.

[imagen]

También podemos obtenerla desde la consola con `curl ip.me`.

[imagen]

Si intentamos entrar ahora a pgAdmin o a Metabase, no va a funcionar.

[imagen]

Esto es porque primero tenemos que abrir esos puertos en el Security Group.

### Abrimos los puertos en el Security Group

En los detalles de la instancia, vamos a la pestaña "Security" y hacemos clic en el Security Group.

[imagen]

Vemos que el único puerto habilitado es el 22 (SSH).

[imagen]

Agregamos los puertos de pgAdmin (8080) y Metabase (4000). Alcanza con las Inbound rules, porque los Security Groups son **stateful**: si se permite el tráfico de entrada, la respuesta sale automáticamente. (Las Network ACL, en cambio, son **stateless** y requieren reglas en ambos sentidos).

Hacemos clic en "Edit inbound rules" y agregamos los puertos con "Add rule":

[imagen]

Ahora los puertos aparecen habilitados.

[imagen]

Volvemos a intentar entrar y comprobamos que funciona.

**ATENCIÓN:** usen `http://` en el navegador, NO `https://`, porque no configuramos SSL/TLS. Si el navegador cambia la dirección a `https://`, no va a cargar.

[imagen]

### Nos conectamos a pgAdmin para desnormalizar

Iniciamos sesión con las credenciales que configuramos.

Registramos el servidor usando el nombre del container y los valores del `.env`.

[imagen]
[imagen]

**ACLARACIÓN:** el `docker-compose` usa `docker-entrypoint-initdb.d` para restaurar automáticamente `northwind.sql`, así que no hace falta hacer el restore a mano. Una vez iniciado el container, la base Northwind ya está cargada.

Ahora les toca armar la base analítica a partir de la transaccional. Para desnormalizar y crear el modelo estrella, sigan los pasos de la clase 15: https://github.com/jesusandres31/btcmp-data-devli/blob/main/notes/semana_8/clase_15.md

### Nos conectamos a Metabase para crear los gráficos

En Metabase hay que registrarse (sign up). Guarden bien el usuario y la contraseña, porque los van a necesitar para volver a entrar.

[imagen]

El paso "Add your data" es clave: asegúrense de completarlo con los valores correctos.

[imagen]
[imagen]

Para conectar Metabase con la base analítica y crear los gráficos y dashboards, sigan los pasos de la clase 16: https://github.com/jesusandres31/btcmp-data-devli/blob/main/notes/semana_8/clase_16.md

[imagen]
