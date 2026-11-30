# Mi Blog en Django

Proyecto web de blog desarrollado en Python y Django con gestión de publicaciones (CRUD) y carga de imágenes.

# Autor
- Santiago Ariel Pileckas

# Tecnologías utilizadas
- Python
- Django
- Pillow
- python-decouple
- SQLite
- HTML / CSS

# Funcionalidades principales
- Listado de publicaciones en la vista principal y vista de detalle de cada post.
- Creación, edición y eliminación de publicaciones desde la interfaz web.
- Carga y visualización de imágenes asociadas a las publicaciones.
- Registro, inicio de sesión (`login`) y cierre de sesión (`logout`) de usuarios.
- Protección de rutas sensibles (`crear`, `editar`, `eliminar`) mediante autenticación.

# Instalación y ejecución local

1. **Clonar el repositorio:**
```bash
git clone https://github.com/santi08-1/preentrega7_blog.git
cd preentrega7_blog

2. **Crear y activar el entorno virtual:**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1

3. **Instalar dependencias:**
```powershell
pip install -r requirements.txt

4. **Configurar variables de entorno:**
```powershell
copy .env.example .env

5. **Preparar base de datos y superusuario:**
```powershell
python manage.py migrate
python manage.py createsuperuser

6. **Arrancar el servidor:**
```powershell
python manage.py runserver



