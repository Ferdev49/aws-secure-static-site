# AWS Cloud Architecture: Secure Static Hosting

## 📌 Descripción
Despliegue de una arquitectura web segura utilizando el principio de "Menor Privilegio". El contenido se sirve a través de una CDN (Content Delivery Network) evitando la exposición directa de los recursos de almacenamiento.

## 🏗️ Arquitectura
* **Amazon S3:** Repositorio de objetos configurado como privado (Block Public Access: ON).
* **Amazon CloudFront:** Actúa como proxy inverso y distribución global.
* **Origin Access Control (OAC):** Mecanismo de seguridad que permite que S3 solo responda a peticiones firmadas por CloudFront.

![Privacidad S3](01-s3-access-denied.png)
![Política OAC](02-bucket-policy-oac.png)
![Sitio en vivo](03-website-live.png)

## 🛡️ Ventajas de Seguridad
1. **Reducción de Superficie de Ataque:** Al cerrar el acceso público al S3, evitamos escaneos de vulnerabilidades directos.
2. **Mitigación de DDoS:** CloudFront absorbe ataques a nivel de red antes de que lleguen a la infraestructura.
3. **Cifrado en Tránsito:** Forzado de HTTPS mediante certificados SSL/TLS.