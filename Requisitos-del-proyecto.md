## 1. Alcance general del proyecto

Sistema web de información turística para municipios de Antioquia, pensado como MVP digital con proyección a kioskos físicos en parques principales. Permitirá a turistas consultar sitios de interés y a administradores gestionar el contenido.

---

## 2. Roles del sistema

* Turista (anónimo)
* Turista registrado
* Administrador

---

## 3. Requisitos funcionales (RF)

### RF-01. Visualización de municipios

**Descripción:** El sistema debe permitir visualizar un listado de municipios disponibles.

**Criterios de aceptación:**

* Se muestra listado con nombre e imagen representativa
* Cada municipio es seleccionable
* No requiere autenticación

---

### RF-02. Visualización de lugares turísticos

**Descripción:** El sistema debe permitir ver los lugares turísticos asociados a un municipio.

**Criterios de aceptación:**

* Los lugares están organizados por categorías
* Cada lugar muestra nombre, descripción corta e imagen
* El usuario puede acceder al detalle del lugar

---

### RF-03. Filtro y búsqueda de lugares

**Descripción:** El sistema debe permitir filtrar y buscar lugares turísticos.

**Criterios de aceptación:**

* Filtro por categoría
* Búsqueda por nombre
* Resultados se actualizan sin recargar la página

---

### RF-04. Detalle de lugar turístico

**Descripción:** El sistema debe mostrar información detallada de un lugar.

**Criterios de aceptación:**

* Información completa del lugar
* Galería de imágenes
* Categoría y municipio visibles

---

### RF-05. Agenda de eventos del municipio

**Descripción:** El sistema debe permitir visualizar eventos y actividades.

**Criterios de aceptación:**

* Eventos asociados a un municipio
* Fecha y descripción visibles
* No requiere login

---

### RF-06. Registro e inicio de sesión

**Descripción:** El sistema debe permitir a los turistas registrarse e iniciar sesión.

**Criterios de aceptación:**

* Registro con email y contraseña
* Inicio de sesión exitoso
* Manejo de errores visibles

---

### RF-07. Sistema de reseñas

**Descripción:** Los usuarios registrados pueden dejar reseñas en los lugares.

**Criterios de aceptación:**

* Solo usuarios autenticados pueden reseñar
* Reseña incluye comentario y calificación
* Reseñas visibles públicamente

---

### RF-08. Panel administrador

**Descripción:** El sistema debe contar con un panel de administración.

**Criterios de aceptación:**

* Acceso restringido
* CRUD de municipios
* CRUD de categorías
* CRUD de lugares turísticos
* Gestión básica de reseñas

---

## 4. Requisitos no funcionales (RNF)

### RNF-01. Usabilidad

* Interfaz intuitiva
* Navegación clara
* Diseño responsive

### RNF-02. Rendimiento

* Carga inicial menor a 3 segundos
* Optimización de imágenes

### RNF-03. Seguridad

* Contraseñas cifradas
* Protección de rutas administrativas

### RNF-04. Escalabilidad

* Arquitectura preparada para crecimiento
* Posibilidad de integración futura con kioskos

### RNF-05. Disponibilidad

* Sistema accesible 24/7

---
