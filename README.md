# Ecommerce — Laboratorio 06 (Django Admin)

Proyecto base para el proyecto final del curso de **Desarrollo de Aplicaciones Web**. Es un sistema de **e-commerce** construido con Django, donde toda la gestión de datos se realiza a través del panel autogenerado de **Django Admin** (auto CRUDs). La base de datos está alojada en **Supabase (PostgreSQL)**.

## Tema

Django Admin: generación automática de interfaces CRUD a partir de los modelos, con redefinición de métodos `save()` y `__str__()`, y validaciones a nivel de modelo.

## Tecnologías

- Python 3
- Django 6.0.5
- PostgreSQL (Supabase) vía `psycopg2-binary`
- Entorno virtual (`venv`)

## Modelo de datos

El proyecto define 5 tablas en la app `ecommerce`, cada una en su propio archivo dentro de `models/`:

| Modelo | Descripción |
|---|---|
| **Categoria** | Categorías de productos. Normaliza el nombre a mayúsculas en `save()`. |
| **Producto** | Productos con precio, stock y categoría. Valida que el precio sea > 0 y el stock no sea negativo. Capitaliza el nombre en `save()`. |
| **Pedido** | Pedido de un usuario con estado (`pendiente`, `pagado`, `enviado`) y total. |
| **DetallePedido** | Líneas de un pedido. Calcula el `subtotal` (cantidad × precio unitario) en `save()`. |
| **Direccion** | Dirección de envío de un usuario. Normaliza ciudad y provincia con `.title()` en `save()`. |

### Características destacadas de los modelos

- **`save()` redefinido** para operaciones previas al guardado (normalización de texto, cálculo de subtotales).
- **`__str__()` redefinido** para mostrar representaciones legibles en el admin.
- **Validadores personalizados** a nivel de modelo: `validar_precio` y `validar_stock`.
- **Modelos separados en archivos independientes**, importados desde `models/__init__.py`.

## Estructura del proyecto

```
DjangoProyecto/
├── config/                 # Proyecto Django (settings, urls, wsgi)
├── ecommerce/              # App principal
│   └── models/
│       ├── __init__.py
│       ├── categoria.py
│       ├── producto.py
│       ├── pedido.py
│       ├── detalle_pedido.py
│       └── direccion.py
├── manage.py
├── requirements.txt
└── README.md
```

## Cómo correrlo

### 1. Clonar el repositorio

```bash
git clone https://github.com/Jose-Kana/Lab06-daw.git
cd Lab06-daw
```

### 2. Crear y activar el entorno virtual

```bash
python -m venv venv
# Linux / macOS
source venv/bin/activate
# Windows
venv\Scripts\activate
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4. Configurar la base de datos

Las credenciales **no** están incluidas en el repositorio por seguridad. Configura la conexión a tu instancia de Supabase/PostgreSQL en `config/settings.py` (o mediante variables de entorno):

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('DB_NAME'),
        'USER': os.environ.get('DB_USER'),
        'PASSWORD': os.environ.get('DB_PASSWORD'),
        'HOST': os.environ.get('DB_HOST'),
        'PORT': '5432',
    }
}
```

### 5. Aplicar migraciones

```bash
python manage.py migrate
```

### 6. Crear un superusuario

```bash
python manage.py createsuperuser
```

### 7. Levantar el servidor

```bash
python manage.py runserver
```

Luego entra al panel de administración en:

```
http://127.0.0.1:8000/admin/
```

Inicia sesión con el superusuario y gestiona categorías, productos, pedidos, detalles y direcciones desde los CRUDs autogenerados por Django Admin.

## Autores

- Marcelo Flores Solis — mfloresso@unsa.edu.pe
- Alejandro Mendoza Pantigoso — amendozapan@unsa.edu.pe
- Jose Kana Huanqque — jkanahuan@unsa.edu.pe

Escuela Profesional de Ingeniería de Sistemas — UNSA
