<br>

<p align="center">
  <img src="docs/logos/app-icon.png" width="140" alt="OcosinGO" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Lobster&size=52&duration=1&pause=999999&color=0E3B21&center=true&vCenter=true&repeat=false&width=350&height=70&lines=OcosinGO" alt="OcosinGO" />
</p>

<p align="center">
  <b>La primera app de entregas a domicilio de Ocosingo, Chiapas</b><br>
  <sub>Restaurantes, tiendas y mandaditos, a un toque</sub>
</p>

<p align="center">
  <a href="https://apps.apple.com/mx/app/ocosingo/id6757369923">
    <img src="docs/badges/app-store.svg" height="48" alt="Descargar en el App Store" />
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.ocosin.go">
    <img src="docs/badges/google-play.svg" height="48" alt="Disponible en Google Play" />
  </a>
</p>

<p align="center">
  <a href="https://ocosingo.app"><b>ocosingo.app</b></a>
</p>

<br>

<p align="center">
  <img src="docs/banner.jpg" width="820" alt="OcosinGO: restaurantes, tiendas y mandaditos a domicilio" />
</p>

<br>

---

<br>

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/screenshots/bienvenida.jpg" width="180" alt="Bienvenida"><br><sub><b>Bienvenida</b></sub></td>
<td align="center"><img src="docs/screenshots/inicio.jpg" width="180" alt="Inicio"><br><sub><b>Inicio</b></sub></td>
<td align="center"><img src="docs/screenshots/menu.jpg" width="180" alt="Menú"><br><sub><b>Menú</b></sub></td>
<td align="center"><img src="docs/screenshots/platillo.jpg" width="180" alt="Platillo"><br><sub><b>Platillo</b></sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/confirmar.jpg" width="180" alt="Confirmar pedido"><br><sub><b>Confirmar pedido</b></sub></td>
<td align="center"><img src="docs/screenshots/tiendas.jpg" width="180" alt="Tiendas"><br><sub><b>Tiendas</b></sub></td>
<td align="center"><img src="docs/screenshots/mandadito.jpg" width="180" alt="Mandadito"><br><sub><b>Mandadito</b></sub></td>
<td align="center"><img src="docs/screenshots/repartidor.jpg" width="180" alt="App del repartidor"><br><sub><b>Repartidor</b></sub></td>
</tr>
</table>
</div>

<br>

---

## Acerca del proyecto

OcosinGO conecta a los negocios y repartidores de Ocosingo, Chiapas, con la gente que vive ahí. Antes no existía ninguna opción digital de entregas en la ciudad: todo se hacía por llamada o por WhatsApp, sin menús, sin seguimiento y sin confirmaciones.

Hoy la app reúne **más de 20 negocios locales** (14 restaurantes con 17 sucursales, además de tiendas de conveniencia, supermercado y ferretería) en tres servicios:

| Servicio | Qué hace |
|:---|:---|
| **Restaurantes** | Menús con foto de cada platillo, opciones y extras. El restaurante acepta, prepara y avisa al repartidor. |
| **Tiendas** | El cliente arma su lista, el repartidor la compra y comparte la foto del ticket. |
| **Mandaditos** | Recoger algo ya pagado o comprar lo que el cliente necesite, con chat y fotos en el camino. |

El pago es en efectivo al recibir. Está publicada en **App Store** y **Google Play** desde febrero de 2026.

<br>

## Funcionalidades

<table>
<tr>
<td width="50%" valign="top">

**Cliente**

- Portada con Restaurantes, Tiendas y Mandaditos
- Categorías, lo más pedido y promociones del día con precio tachado
- Varias direcciones con pin en el mapa y búsqueda de lugares
- Seguimiento del repartidor en vivo, con ruta por calles
- Chat con el restaurante; chat con fotos en mandaditos
- Historial, favoritos y reseñas con sello de compra verificada
- Avisos push, modo invitado y soporte por WhatsApp

</td>
<td width="50%" valign="top">

**Restaurante**

- Pedidos en tiempo real con alerta sonora que insiste hasta atenderlos
- Aceptar, preparar, marcar listo y avisar al repartidor
- Menú editable: platillos, fotos, opciones y disponibilidad
- Horario por día, pausa con hora de regreso y confirmación de apertura
- Proponer otra opción cuando falta un producto
- Ventas y reseñas
- Servicio en primer plano en Android para no perder pedidos

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Repartidor**

- Mapa con ofertas cercanas de restaurantes, tiendas y mandaditos
- Desliza para tomar: el primero que lo toma se lo queda
- Navegación dentro de la app y salto a Google Maps
- GPS en vivo para el seguimiento del cliente
- Mandaditos con chat, fotos y ticket de compra
- Ganancias y estado de cuenta
- Botón de emergencia entre compañeros

</td>
<td width="50%" valign="top">

**Administración (web)**

- Panel con 20 secciones y dos perfiles: Admin y Soporte
- Pedidos, mandaditos, soporte y conversaciones
- Restaurantes, disponibilidad, solicitudes y altas nuevas
- Repartidores, mapa en vivo y cortes
- Usuarios, reseñas, banners, avisos y categorías
- Métricas, auditoría y configuración remota

</td>
</tr>
</table>

<br>

## Roles

La app maneja **4 roles** desde una sola base de código:

| Rol | Dónde vive | Qué hace |
|:---|:---|:---|
| **Cliente** | App móvil | Explorar, pedir, seguir su pedido y calificar |
| **Restaurante** | App móvil | Gestionar pedidos, menú, horario y ventas |
| **Repartidor** | App móvil | Tomar entregas desde el mapa, navegar y cobrar |
| **Admin / Soporte** | Panel web | Operar la plataforma y atender incidencias |

<br>

## Tech Stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=flutter,dart,firebase,nodejs,gcp&theme=light" alt="Tech Stack" />
  </a>
</p>

| Capa | Tecnologías |
|:---|:---|
| **App** | Flutter, Dart, Provider |
| **Backend** | Cloud Functions (Node.js 22), Cloud Firestore, Firebase Storage |
| **Acceso** | Firebase Auth: teléfono con código SMS, código por WhatsApp de respaldo, Google, Apple y modo invitado |
| **Mapas** | Google Maps SDK y Google Places para direcciones; flutter_map con OpenFreeMap para el seguimiento; OSRM para rutas por calles; Geolocator |
| **Avisos** | Firebase Cloud Messaging, notificaciones locales, servicio en primer plano en Android |
| **Operación** | Crashlytics, Remote Config, App Check |
| **Web** | Flutter Web para el panel, Firebase Hosting para el sitio público |

<br>

## Ingeniería

- **El servidor manda en el dinero.** Una Cloud Function recalcula cada precio del pedido al crearse; la app no puede alterar montos. Todo se maneja en pesos enteros, con la misma fórmula en la app y en el servidor.
- **Asignación sin choques.** Tomar un pedido es una transacción: si dos repartidores deslizan al mismo tiempo, solo uno se lo queda.
- **Pedidos sin duplicados.** Crear un pedido o un mandadito es idempotente: si la señal se cae y la app reintenta, no se cobra dos veces.
- **Seguridad en capas.** Las escrituras privilegiadas solo pasan por Cloud Functions con rol verificado y quedan en una bitácora de auditoría. Las reglas de Firestore y Storage se prueban en emulador con usuarios sin privilegios.
- **Cambios sin esperar a las tiendas.** Las funciones nuevas viajan apagadas y se encienden desde la configuración remota, así una falla se apaga en segundos.
- **Pruebas.** Más de 3,800 pruebas en Flutter y más de 1,200 en el backend.

<br>

<details>
<summary><b>Arquitectura del proyecto</b></summary>

<br>

```
lib/
├── main.dart
├── delivery/              # App móvil: cliente, restaurante y repartidor
│   ├── models/            # Pedido, restaurante, usuario, repartidor, reseña...
│   ├── services/          # 42 servicios (pedidos, mapas, avisos, chat...)
│   ├── screens/
│   │   ├── auth/          # Teléfono, WhatsApp, Google, Apple, invitado
│   │   ├── servicios/     # Tiendas y Mandaditos
│   │   ├── restaurant/    # Panel del restaurante
│   │   └── driver/        # App del repartidor
│   ├── widgets/           # Componentes reutilizables
│   └── utils/             # Lógica pura con pruebas
└── web/                   # Panel de administración (20 secciones)

functions/                 # 95 Cloud Functions en Node.js 22
                           # (56 llamables, 29 disparadores, 9 programadas, 1 webhook)
```

Versión publicada: más de 400 archivos de Dart y alrededor de 190 mil líneas en `lib/`.

</details>

<br>

## Descarga

<p align="center">
  <a href="https://apps.apple.com/mx/app/ocosingo/id6757369923">
    <img src="docs/badges/app-store.svg" height="54" alt="Descargar en el App Store" />
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.ocosin.go">
    <img src="docs/badges/google-play.svg" height="54" alt="Disponible en Google Play" />
  </a>
</p>

<p align="center">
  <a href="https://ocosingo.app"><b>ocosingo.app</b></a>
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
