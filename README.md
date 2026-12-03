# DAS — Danjes Assistant Study

Plataforma integral de estudio, análisis documental, teología, ofimática y productividad diseñada con arquitectura Local-First.

🌐 **Página oficial de descargas:** [https://Danjes3.github.io/DAS-Project-Multiplatform-downloads/](https://danjes3.github.io/DAS-Project-Multiplatform-downloads/)

## Descargas oficiales (v1.0.1.1)

Elige el instalador correspondiente a tu sistema operativo *(también puedes ver todos los archivos en [Releases → Latest](https://github.com/Danjes3/DAS-Project-Multiplatform-downloads/releases/latest))*:

| Plataforma | Edición | Descarga directa | Requisitos mínimos |
| :--- | :--- | :--- | :--- |
| **Android** | Para celulares (DAS Pro) | [`DAS_Project_Pro-v1.0.1.1-release-signed.apk`](https://github.com/Danjes3/DAS-Project-Multiplatform-downloads/releases/latest/download/DAS_Project_Pro-v1.0.1.1-release-signed.apk) | Android 8.0+ |
| **Android** | Nexo Cuántico (v1.0.1.1) | [`nexo-cuantico-v1.0.1.1-signed.apk`](https://github.com/Danjes3/DAS-Project-Multiplatform-downloads/releases/latest/download/nexo-cuantico-v1.0.1.0-signed.apk) | Android 8.0+ |
| **macOS** | Computer MAC | [`DAS.Project.Multiplatform-1.0.10.dmg`](https://github.com/Danjes3/DAS-Project-Multiplatform-downloads/releases/latest/download/DAS.Project.Multiplatform-1.0.10.dmg) | macOS 12+ |
| **Windows** | Computer Windows | [`DAS.Project.Multiplatform-1.0.10.msi`](https://github.com/Danjes3/DAS-Project-Multiplatform-downloads/releases/latest/download/DAS.Project.Multiplatform-1.0.10.msi) | Windows 10+ (64-bit) |

> **Nota de instalación (macOS y Windows):** Los instaladores de escritorio de descarga directa no cuentan aún con firma comercial de Apple Developer / Microsoft Authenticode. En macOS, si aparece el aviso de desarrollador no verificado, abre la app desde *Ajustes del Sistema → Privacidad y seguridad → Abrir de todas formas*. En Windows SmartScreen, pulsa *Más información → Ejecutar de todas formas*. Los APK de Android sí están firmados oficialmente con el certificado de lanzamiento de Danjesp.

---

## Todas las funciones, herramientas y módulos de DAS

### 1. Lectura, Edición y Herramientas PDF
- **Visor PDF avanzado:** zoom fluido de dos dedos/trackpad, modo página por página, desplazamiento continuo y modo libro físico.
- **Búsqueda profesional:** búsqueda contextual con salto directo y resaltado sobre la página original, además de salto por número de página.
- **Lienzo de anotaciones:** dibujo libre, reconocimiento inteligente de formas (*SmartShape*), subrayado, resaltado y cuadros de texto persistentes.
- **Caja de herramientas PDF:** unir varios PDFs, dividir rangos de páginas, optimizar/comprimir y exportar documentos anotados.

### 2. Escáner Inteligente y OCR Local
- **Digitalización por cámara o imagen:** recorte de perspectiva y mejora visual de documentos impresos, libros y apuntes.
- **Reconocimiento Óptico de Caracteres (OCR) offline:** extracción de texto multilingüe en el dispositivo mediante **Tesseract 5**, **ML Kit *on-device*** (Android) y **PaddleOCR** (escritorio), con generación de PDFs buscables.

### 3. Suite Ofimática Offline y Conversor Universal
- **Lectura, creación y edición local:** compatibilidad con Word (`.docx`, `.doc`, `.odt`, `.pages`), Excel (`.xlsx`, `.xls`, `.ods`, `.csv`, `.numbers`), PowerPoint (`.pptx`, `.ppt`, `.ppsx`, `.key`), texto plano, Markdown, RTF, JSON y XML.
- **Editor avanzado integrado (Univer)** y modo presentación con animaciones y transiciones, más conversor universal entre formatos documentales.

### 4. IA Local, RAG y Asistente Académico
- **Privacidad total en tus análisis:** ejecución 100 % local mediante **`llama.cpp` (modelos `.gguf`)** y cliente compatible con **Ollama** en `localhost:11434`.
- **RAG sobre tus documentos:** consulta tus PDFs y apuntes sin subirlos a la nube, con modo de estudio analítico, asistente gramatical y descarga opcional de modelos *open-weight* (Qwen, Gemma, Llama, DeepSeek) desde Hugging Face.

### 5. Voz, TTS y Registro Vocal
- **Lectura en voz alta (TTS):** motor de voz natural con reproducción en segundo plano, barra de control de audio y **normalizador de latín eclesiástico** (soporte para Piper, Sherpa-ONNX y voces del sistema).
- **Registro Vocal:** grabación de audio en `.wav` y transcripción local *offline* de clases y conferencias, además de asistente de voz interactivo.

### 6. Biblioteca Sagrada, Liturgia y Diccionario
- **Sagrada Escritura:** Biblia completa offline multilingüe con navegación por libro, capítulo y versículo, resaltado y lectura en voz alta.
- **Magisterio, Misal Romano, Liturgia del Día y Papas:** acceso offline al Catecismo, Código de Derecho Canónico, Concilio Vaticano II, Encíclicas, Misal Romano, Liturgia del Día (con sincronización opcional de lecturas y documentos papales) y cronología histórica de los Sumos Pontífices.
- **Diccionario y Traductor:** consulta rápida al seleccionar palabras con léxicos universales, académicos, teológicos, de derecho canónico y latín eclesiástico (traducción offline en escritorio y consultas online opcionales bajo demanda).

### 7. Notas, Recordatorios y Contabilidad Personal
- **Notas D.A.S.:** cuaderno enriquecido multilingüe para organizar tus estudios e investigaciones.
- **Recordatorios y Alarmas:** avisos programados exactos con alertas visuales y sonoras.
- **Contabilidad Personal integrada:** registro local de movimientos, gestión de tarjetas, balances por divisa y exportación de reportes en PDF.

### 8. Quark Chat (E2EE) y DAS Sinc (P2P LAN)
- **Quark Chat:** mensajería cifrada de extremo a extremo con **Libsodium** (`Ed25519` + `X25519` + `XChaCha20-Poly1305`), envío de archivos y notas de voz, foto de perfil, *Guardar como*, confirmación de entrega (`✓✓`), notificaciones en segundo plano, descubrimiento automático en Wi-Fi local (mDNS) y transporte cifrado por relay (`das-relay`) o relays Nostr con claves efímeras.
- **DAS Sinc:** sincronización directa entre dispositivos en tu red Wi-Fi local mediante códigos QR sin pasar por la nube.

---

## Privacidad y Seguridad
- **Local-First real:** tus documentos PDF, archivos Office, notas, grabaciones, consultas de IA local y registros de contabilidad se almacenan y procesan en tu propio dispositivo.
- **Cero telemetría:** DAS no incluye rastreadores publicitarios, analítica de uso ni envío automático de informes de fallos.
- **Transparencia de red:** las conexiones a internet ocurren únicamente si utilizas **Quark Chat** fuera de tu red Wi-Fi local (mediante sobres cifrados opacos E2EE) o si activas manualmente descargas de modelos de IA, textos litúrgicos/papales o consultas de diccionario/traducción online.

## Verificar integridad de las descargas (SHA-256)
Si las notas de la Release incluyen el código SHA-256, puedes comprobar que tu archivo descargado no ha sido alterado:
- **macOS:** `shasum -a 256 "DAS.Project.Multiplatform-1.0.4.dmg"`
- **Windows (CMD):** `certutil -hashfile "DAS.Project.Multiplatform-1.0.4.msi" SHA256`
- **Android (DAS Pro):** `sha256sum "DAS_Project_Pro-v1.0.0.2.1-release-signed.apk"`
- **Android (Nexo Cuántico):** `sha256sum "nexo-cuantico-v1.0.0-signed.apk"`

## Apoya el desarrollo de DAS
DAS ha sido creada por este humilde servidor dedicando muchísimas horas de trabajo, esfuerzo, dedicación y mucho cariño para que te pueda ser realmente útil en tu día a día.

Es un proyecto independiente y gratuito. Si te ahorra tiempo, te ayuda a estudiar, organizar tus cuentas o simplemente valoras el trabajo que hay detrás, cualquier aporte —por pequeño que sea— ayuda a mantener los servidores activos, seguir mejorando la app y lanzar nuevas funciones. ¡Muchas gracias por tu apoyo!

- **Colaborar vía PayPal:** https://paypal.me/danjesp3

## Documentación Legal
Al descargar o utilizar la aplicación aceptas:
- [Términos de Servicio y EULA](https://danjes3.github.io/DAS-Project-Multiplatform-downloads/terminos.html)
- [Política de Privacidad](https://danjes3.github.io/DAS-Project-Multiplatform-downloads/privacidad.html)
