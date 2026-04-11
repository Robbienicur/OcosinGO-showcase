<br>

<p align="center">
  <img src="docs/logos/app-icon.png" width="140" alt="OcosinGO" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Lobster&size=52&duration=1&pause=999999&color=0E3B21&center=true&vCenter=true&repeat=false&width=350&height=70&lines=OcosinGO" alt="OcosinGO" />
</p>

<p align="center">
  <b>La primera app de comida a domicilio en Ocosingo, Chiapas</b><br>
  <sub>Tu comida favorita, a un toque</sub>
</p>

<p align="center">
  <a href="https://apps.apple.com/mx/app/ocosingo/id6757369923">
    <img src="docs/badges/app-store.svg" height="48" alt="Download on the App Store" />
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.ocosin.go">
    <img src="docs/badges/google-play.svg" height="48" alt="Get it on Google Play" />
  </a>
</p>

<p align="center">
  <a href="https://ocosingo.app"><b>🌐 ocosingo.app</b></a>
</p>

<br>

---

<br>

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/screenshots/welcome.jpg" width="160" alt="Login"><br><sub><b>Bienvenida</b></sub></td>
<td align="center"><img src="docs/screenshots/home.jpg" width="160" alt="Home"><br><sub><b>Inicio</b></sub></td>
<td align="center"><img src="docs/screenshots/restaurant.jpg" width="160" alt="Restaurant"><br><sub><b>Menú</b></sub></td>
<td align="center"><img src="docs/screenshots/history.jpg" width="160" alt="History"><br><sub><b>Historial</b></sub></td>
<td align="center"><img src="docs/screenshots/support.jpg" width="160" alt="Support"><br><sub><b>Soporte</b></sub></td>
</tr>
</table>
</div>

<br>

---

## Acerca del proyecto

OcosinGO es una plataforma de delivery que conecta a los restaurantes locales de Ocosingo, Chiapas con sus clientes. Antes no existía ninguna opción de delivery digital en la ciudad — todo se hacía por llamadas o WhatsApp, sin menús, sin rastreo y sin confirmaciones.

Hoy, **15+ restaurantes** operan a través de la app. Los clientes exploran menús, hacen pedidos y rastrean su entrega en tiempo real desde su celular.

Publicada en **App Store** y **Google Play**.

<br>

## Funcionalidades

<table>
<tr>
<td width="50%">

**Para el cliente**

| | |
|:---|:---|
| 🔍 | Explorar restaurantes por categoría |
| 📋 | Menús con precios, opciones y fotos |
| 🛒 | Carrito de compras en tiempo real |
| 📍 | Múltiples direcciones de entrega |
| 🗺️ | Rastreo en vivo del repartidor |
| 📜 | Historial completo de pedidos |
| ❤️ | Guardar restaurantes favoritos |
| ⭐ | Reseñas y calificaciones |
| 🎟️ | Códigos de descuento |
| 🔔 | Notificaciones push |
| 💬 | Soporte por WhatsApp |

</td>
<td width="50%">

**Para el negocio**

| | |
|:---|:---|
| 📊 | Dashboard de pedidos en tiempo real |
| ✅ | Aceptar, preparar y despachar órdenes |
| 🍔 | Gestión completa de menú |
| ⏰ | Configurar horarios de operación |
| 📈 | Métricas de ventas |
| 🛵 | Asignación de repartidores |
| ⏸️ | Pausar/reanudar restaurante |

</td>
</tr>
</table>

<br>

## Roles

La app maneja **4 interfaces independientes**:

| Rol | Descripción |
|:---|:---|
| **👤 Cliente** | Explorar, pedir, rastrear, calificar |
| **🏪 Restaurante** | Gestionar pedidos, menú y métricas |
| **🛵 Repartidor** | Aceptar entregas, navegar con Maps |
| **🔧 Admin** | Dashboard web con 14+ secciones |

<br>

## Tech Stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=flutter,dart,firebase,gcp&theme=light" alt="Tech Stack" />
  </a>
</p>

| Capa | Tecnologías |
|:---|:---|
| **Frontend** | Flutter, Dart, Provider |
| **Backend** | Cloud Firestore, Cloud Functions (Node.js), Firebase Storage |
| **Auth** | Firebase Auth — Teléfono (OTP), Google Sign-In, Apple Sign-In |
| **Mapas** | Google Maps SDK, Geolocator, Geocoding |
| **Notificaciones** | Firebase Cloud Messaging, Local Notifications |
| **Monitoreo** | Crashlytics, Remote Config, App Check |
| **Hosting** | Firebase Hosting |

<br>

<details>
<summary><b>Arquitectura del proyecto</b></summary>

<br>

```
lib/
├── main.dart
└── delivery/
    ├── models/          # Restaurant, Order, User, Driver, Review...
    ├── services/        # 18 servicios (auth, orders, FCM, maps...)
    ├── screens/
    │   ├── auth/        # Login, OTP, registro
    │   ├── restaurant/  # Panel del restaurante (10 pantallas)
    │   ├── driver/      # Panel del repartidor (6 pantallas)
    │   └── admin/       # Dashboard web (22 pantallas)
    ├── widgets/         # Componentes reutilizables
    └── config/          # Configuración de la app
```

</details>

<details>
<summary><b>Panel de administración (Web)</b></summary>

<br>

Dashboard centralizado con **14 secciones**:

- Dashboard con métricas en tiempo real
- Gestión de pedidos con filtros y estados
- Administración de restaurantes
- Control de repartidores
- Gestión de usuarios
- Panel de soporte
- Moderación de reseñas
- Cupones y banners promocionales
- Categorías y zonas de entrega
- Notificaciones push masivas
- Alertas automáticas

</details>

<br>

## Descarga

<p align="center">
  <a href="https://apps.apple.com/mx/app/ocosingo/id6757369923">
    <img src="docs/badges/app-store.svg" height="54" alt="Download on the App Store" />
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.ocosin.go">
    <img src="docs/badges/google-play.svg" height="54" alt="Get it on Google Play" />
  </a>
</p>

<p align="center">
  <a href="https://ocosingo.app"><b>🌐 ocosingo.app</b></a>
</p>

<br>

## Licencia

Todos los derechos reservados. Este repositorio es para demostración y portafolio.
El código fuente no está disponible para uso, modificación o distribución pública.

---

<p align="center">
  <img src="docs/logos/elemento.png" width="50" alt="OcosinGO" />
  <br><br>
  <sub>Hecho desde Chiapas, México</sub>
</p>
