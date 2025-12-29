# Plan de Negocio y Legal: App de Short Dramas

## 1. Modelo de Monetización Híbrido

Diseñado para maximizar ingresos (ARPU) sin alienar a usuarios gratuitos.

### A. Freemium (Ad-Supported)
*   **Mecánica:** "Wait to unlock" o "Watch to unlock".
*   **Reward Ads:** El usuario ve un video de 30s (AdMob) para desbloquear **un** capítulo específico.
*   **Interstitials:** Anuncios estáticos cada 5-10 deslizamientos en el feed (menos intrusivo).

### B. Microtransacciones (Monedas Virtuales)
*   Sistema de "Coins" o "Tokens".
*   **Uso:** Desbloqueo inmediato de capítulos sin ver publicidad.
*   **Packs (Ejemplo Google Play Billing):**
    *   100 Monedas: $0.99
    *   550 Monedas: $4.99
    *   1200 Monedas: $9.99
*   *Psicología:* Desvincular el gasto real del consumo de contenido.

### C. Suscripción Mensual (VIP)
*   **Precio:** $1.00 - $2.99 USD / mes.
*   **Beneficios:**
    *   Acceso ilimitado a todo el catálogo.
    *   Sin publicidad.
    *   Descarga offline (DRM protegido).
    *   Insignia VIP en comentarios.

---

## 2. Análisis de Riesgos Legales y Propiedad Intelectual

**⚠️ ALERTA CRÍTICA:**
La solicitud menciona integrar contenido de plataformas como *Huevo, RepiShorts, Grababox, Neck Shorts*.

### El Riesgo
*   **Copyright:** La mayoría de estas apps (similares a ReelShort, DramaBox) producen contenido exclusivo o licencian derechos exclusivos.
*   **Scraping:** Extraer videos de estas apps mediante bots o ingeniería inversa es **ILEGAL** y viola los Términos de Servicio.
*   **Consecuencias:**
    1.  **Baneo de Google Play:** Google suspenderá la cuenta de desarrollador de por vida por violación de PI (DMCA).
    2.  **Demandas:** Las productoras (ej. Crazy Maple Studio) pueden demandar por daños.
    3.  **Bloqueo Técnico:** Las apps usan DRM y tokens que harán que el scraper falle constantemente.

### Soluciones y Alternativas Legales

Para que el negocio sea viable y aprobable en la Store, debe optar por una de estas vías:

#### Opción A: Licenciamiento (Agregador)
*   Contactar a productoras de dramas cortos en China/Corea que busquen distribución en LATAM/Global.
*   Firmar contratos de "Revenue Share" (repartir ganancias 50/50).
*   **Ventaja:** Contenido legal y de alta calidad.

#### Opción B: Producción Original / Localización
*   Usar herramientas de IA o contratar actores locales para doblar dramas existentes de dominio público o con licencias baratas.
*   Producir contenido propio de bajo presupuesto (UGC Pro).

#### Opción C: Modelo Plataforma (YouTube de Dramas)
*   Permitir que creadores suban sus propias miniseries.
*   Repartir ingresos de monedas/ads con ellos.
*   Requiere estricta moderación (DMCA takedown system).

---

## 3. Plan de Acción Recomendado

1.  **Desarrollo del MVP:** Usar el stack Flutter + Firebase descrito en el Diseño Técnico.
2.  **Adquisición de Contenido:** **NO** scrapear. Buscar 5-10 miniseries con licencia "White Label" o Creative Commons para el lanzamiento.
3.  **Compliance:** Implementar sistema de reporte de copyright y Términos de Uso claros.
4.  **Lanzamiento:** Soft launch en un país específico para probar métricas de retención antes de invertir en publicidad masiva.
