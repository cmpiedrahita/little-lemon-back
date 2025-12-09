LITTLE LEMON RESTAURANT - BACKEND API
======================================

Este proyecto es una aplicación Django con Django REST Framework que implementa
un sistema de gestión para el restaurante Little Lemon.

CARACTERÍSTICAS
---------------
✓ Aplicación web Django con contenido HTML estático
✓ Backend conectado a base de datos MySQL
✓ API REST para gestión de menú
✓ API REST para gestión de reservas de mesas
✓ Sistema de registro y autenticación de usuarios
✓ Pruebas unitarias implementadas
✓ Compatible con cliente REST Insomnia

RUTAS API PARA PROBAR
----------------------

1. MENÚ (Menu API):
   GET    /api/menu/           - Listar todos los items del menú
   POST   /api/menu/           - Crear nuevo item (requiere autenticación)
   GET    /api/menu/{id}/      - Obtener detalle de un item
   PUT    /api/menu/{id}/      - Actualizar item (requiere autenticación)
   DELETE /api/menu/{id}/      - Eliminar item (requiere autenticación)

2. RESERVAS (Booking API):
   GET    /api/bookings/       - Listar todas las reservas (requiere autenticación)
   POST   /api/bookings/       - Crear nueva reserva (requiere autenticación)
   GET    /api/bookings/{id}/  - Obtener detalle de una reserva (requiere autenticación)
   PUT    /api/bookings/{id}/  - Actualizar reserva (requiere autenticación)
   DELETE /api/bookings/{id}/  - Eliminar reserva (requiere autenticación)

3. AUTENTICACIÓN:
   POST   /api/registration/   - Registrar nuevo usuario
   POST   /api/login/          - Obtener token de autenticación

INSTALACIÓN
-----------
1. Crear entorno virtual:
   python -m venv venv
   venv\Scripts\activate  (Windows)

2. Instalar dependencias:
   pip install -r requirements.txt

3. Configurar MySQL:
   - Crear base de datos: CREATE DATABASE littlelemon;
   - Actualizar credenciales en littlelemon/settings.py

4. Ejecutar migraciones:
   python manage.py makemigrations
   python manage.py migrate

5. Crear superusuario:
   python manage.py createsuperuser

6. Ejecutar servidor:
   python manage.py runserver

PRUEBAS UNITARIAS
-----------------
Ejecutar todas las pruebas:
   python manage.py test

EJEMPLOS PARA INSOMNIA
-----------------------

1. Registrar usuario:
   POST http://localhost:8000/api/registration/
   Body (JSON):
   {
     "username": "usuario1",
     "email": "usuario1@example.com",
     "password": "password123"
   }

2. Login:
   POST http://localhost:8000/api/login/
   Body (JSON):
   {
     "username": "usuario1",
     "password": "password123"
   }

3. Crear item de menú (con token):
   POST http://localhost:8000/api/menu/
   Headers: Authorization: Token <tu_token_aqui>
   Body (JSON):
   {
     "title": "Pasta Carbonara",
     "price": 15.99,
     "inventory": 20
   }

4. Crear reserva (con token):
   POST http://localhost:8000/api/bookings/
   Headers: Authorization: Token <tu_token_aqui>
   Body (JSON):
   {
     "name": "Juan Pérez",
     "no_of_guests": 4,
     "booking_date": "2024-12-25T19:00:00Z"
   }

ESTRUCTURA DEL PROYECTO
------------------------
little-lemon-back/
├── littlelemon/          # Configuración principal del proyecto
│   ├── settings.py       # Configuración (MySQL, REST Framework)
│   ├── urls.py           # URLs principales
│   └── wsgi.py           # WSGI para deployment
├── restaurant/           # App principal
│   ├── models.py         # Modelos Menu y Booking
│   ├── serializers.py    # Serializers para API
│   ├── views.py          # Views y ViewSets
│   ├── urls.py           # URLs de la app
│   ├── admin.py          # Configuración admin
│   └── tests.py          # Pruebas unitarias
├── templates/            # Templates HTML
│   └── index.html        # Página principal estática
├── static/               # Archivos estáticos
├── manage.py             # Script de gestión Django
├── requirements.txt      # Dependencias
└── README.txt            # Este archivo

NOTAS
-----
- El proyecto usa Token Authentication para las APIs
- Las APIs de booking requieren autenticación
- Las APIs de menu permiten lectura sin autenticación
- Incluye panel de administración en /admin/
