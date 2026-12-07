# Auditoría de Reconocimiento — EchoStar (`2026-12-06`)

## 1. Resumen Ejecutivo
Evaluación pasiva y análisis estático offline sobre dos subdominios de pruebas de EchoStar con arquitecturas opuestas:
- **`sit2installs-test2.echostar.com`**: Aplicación empresarial heredada en **Java / JSP** detrás de un balanceador F5 BIG-IP.
- **`visiontest.echostar.com` / `visionint.echostar.com`**: SPA moderna en **React** respaldada por **AWS Serverless** (API Gateway, Lambda Authorizer y Amazon Bedrock).

**Veredicto:** No se identificaron vulnerabilidades explotables sin credenciales. Ambos entornos aplican controles de sesión y autorización adecuados en su frontera pública.

---

## 2. Hallazgos por Objetivo

### A. `sit2installs-test2.echostar.com` (Java / JSP)
* **Perímetro:** Balanceador F5 BIG-IP con cookies de persistencia cifradas (`!`), cabeceras `HSTS`, `SameSite=Strict` y `CSP frame-ancestors 'self'`.
* **Autenticación:** Delegada a Okta mediante OAuth 2.0 + OIDC con PKCE (`S256`).
* **Control de acceso (`JSESSIONID`):**
  * Rutas internas (`/ajax/fetchReportCount.jsp`, `/childWindow/RecentResultTransaction.jsp`) validan la sesión en el servidor y rechazan peticiones no autenticadas.
  * Ruta retirada (`/start/ForgotPassword.jsp`, ticket `IP-13734`) neutralizada con mensaje estático.
  * `/childWindow/CommaConverter.jsp` es accesible sin sesión, pero es una utilidad estática de formateo de texto en el navegador sin interacción con backend ni base de datos (impacto informativo / no reportable).

### B. `visiontest.echostar.com` & `visionint.echostar.com` (React + AWS)
* **Reconocimiento offline (`main.3ef506f1.js`):** Se mapeó la arquitectura interna (AWS API Gateway, Lambda Authorizer, Okta PKCE `aus18cezfnrMzbgp32p8` y conexión WebSocket hacia Amazon Bedrock para ITOps Advisor).
* **Verificación de control de acceso:** Todos los endpoints descubiertos (`/health`, `/metrics/health`, `/admin/stats`, `/auth/check-admin`, `/auth/permissions`, `/entities`, `/changes`, `/prompts`) rechazan peticiones sin token válido (`401 Unauthorized` / `403 Missing Authentication Token`).
* **Entorno `visionint`:** Responde `403 AccessDenied` (XML de CloudFront/S3) bajo `/api`, indicando ausencia de API Gateway desplegado en esa ruta.

---

## 3. Lecciones Técnicas Aprendidas
1. **Validación de `200 OK` en JSP:** En aplicaciones Java antiguas, una respuesta HTTP `200` en cabecera puede ocultar una redirección HTML o un bloqueo de sesión en el cuerpo; siempre se debe inspeccionar el contenido real antes de asumir un bypass.
2. **Identificadores públicos en PKCE:** Los `clientId` de Okta embebidos en aplicaciones SPA forman parte estándar del flujo OAuth 2.0 + PKCE y no constituyen fuga de secretos.
