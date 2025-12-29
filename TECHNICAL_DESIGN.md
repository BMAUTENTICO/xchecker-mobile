# Diseño Técnico: App de Short Dramas (Estilo TikTok)

## 1. Stack Tecnológico Recomendado

Para lograr un equilibrio entre velocidad de desarrollo, escalabilidad y costo, se recomienda el siguiente stack:

### Frontend (App Móvil)
*   **Framework:** **Flutter** (Dart).
    *   *Por qué:* Permite un solo código para Android e iOS. Alto rendimiento (cercano a nativo) crucial para el scroll de video fluido.
*   **Reproductor de Video:** `video_player` (oficial) o `better_player` (manejo de caché y streaming avanzado).
*   **Gestión de Estado:** Riverpod o Bloc.

### Backend (Servidor y API)
*   **Arquitectura:** Serverless / Microservicios (Híbrido).
*   **Plataforma:** **Firebase** (Google Cloud Platform).
    *   *Auth:* Firebase Authentication (Login Google/Email).
    *   *Base de Datos:* Firestore (NoSQL, escalable, tiempo real).
    *   *Backend Logic:* Cloud Functions (Node.js o Python) para procesos de pago y validación.
*   **Alternativa Escalable (Fase 2):** Golang + PostgreSQL alojado en AWS/GCP si los costos de Firebase escalan demasiado.

### Almacenamiento y Streaming (CDN)
*   **Video Hosting:** No usar el servidor web directamente.
    *   *Opción Pro:* **Mux** o **AWS Elemental MediaConvert** + **CloudFront**.
    *   *Opción MVP:* Google Cloud Storage + CDN.
*   **Formato:** HLS (HTTP Live Streaming) para adaptar la calidad a la conexión del usuario.

### Pagos y Monetización
*   **In-App Purchases:** `in_app_purchase` (Flutter plugin) conectando con Google Play Billing.
*   **Publicidad:** Google AdMob SDK.

---

## 2. Arquitectura del Sistema

```mermaid
graph TD
    UserApp[App Móvil (Flutter)]
    Auth[Firebase Auth]
    DB[(Firestore DB)]
    CDN[Video CDN (CloudFront)]
    Pay[Google Play Billing]
    AdMob[Google AdMob]
    Functions[Cloud Functions (Node.js)]

    UserApp -->|Login| Auth
    UserApp -->|Lee Metadata| DB
    UserApp -->|Stream Video| CDN
    UserApp -->|Compra Monedas| Pay
    Pay -->|Webhook Éxito| Functions
    Functions -->|Actualiza Saldo| DB
    UserApp -->|Muestra Ads| AdMob
```

## 3. Flujo de Usuario (User Flow)

1.  **Onboarding:**
    *   Splash Screen.
    *   Selección de intereses (Romance, Thriller, Comedia).
    *   *Feed Principal (Guest Mode):* Permite ver el primer capítulo gratis inmediatamente (Hooks user).

2.  **Consumo (Feed):**
    *   Scroll vertical infinito.
    *   Auto-play del siguiente video.
    *   UI superpuesta: Botón de Like, Comentarios, "Ver Serie Completa".

3.  **Monetización (Bloqueo):**
    *   Al llegar al Capítulo 2 o 3 (Premium):
        *   Popup: "Desbloquear capítulo".
        *   Opciones:
            *   a) Ver anuncio (20s).
            *   b) Pagar 5 monedas.
            *   c) Suscribirse (VIP).

4.  **Perfil y Wallet:**
    *   Historial de series vistas.
    *   Recarga de monedas (Packs: 100 monedas por $0.99, etc.).
    *   Gestión de Suscripción.

---

## 4. Estructura de Base de Datos (Firestore Schema)

*   **users/**
    *   `uid`: String
    *   `wallet_balance`: Integer
    *   `is_subscriber`: Boolean
    *   `unlocked_episodes`: Array<String> (IDs de capítulos comprados)
    *   `favorites`: Array<String>
*   **series/**
    *   `series_id`: String
    *   `title`: String
    *   `genre`: String
    *   `thumbnail_url`: String
*   **episodes/**
    *   `episode_id`: String
    *   `series_id`: String
    *   `video_url_hls`: String
    *   `is_premium`: Boolean
    *   `price_coins`: Integer
    *   `order`: Integer
