# Instalación de n8n y primer flujo de automatización

## Objetivo de la actividad
El objetivo de esta actividad es realizar la instalación funcional de n8n en el computador y construir un primer flujo de automatización sencillo ("Hola Mundo"), documentando detalladamente todo el proceso.

---

## Autor
- Juan José Acevedo Morales

---

## Método de instalación utilizado
**Opción 2 — Docker**  
Instalación usando Docker Desktop y docker compose. Este método es más profesional y cercano a un entorno de producción.

---

## Requisitos previos
- **Sistema Operativo:** Windows 10/11 con WSL2 habilitado
- **WSL2:** Windows Subsystem for Linux versión 2
- **Docker Desktop:** Versión 4.0 o superior con integración WSL2 activada
- **Terminal:** PowerShell o terminal de Ubuntu en WSL
- **Conexión a Internet:** Para descargar imágenes de Docker

---
## Problemas encontrados

### Problema 1: Docker no reconocido en WSL

El comando `docker` no se reconocía dentro de la distribución de Linux.

**Solución:**
- Abrir Docker Desktop en Windows
- Ir a **Settings > Resources > WSL Integration**
- Activar la casilla de la distribución Ubuntu
- Aplicar cambios y reiniciar Docker Desktop

### Problema 2: Permisos de volúmenes

**Solución:** Usar volúmenes nombrados de Docker en lugar de bind mounts para evitar conflictos de permisos.

---

## Workflow "Hola Mundo"

### Descripción
Workflow básico compuesto por un **Webhook**, un nodo **Set** que genera el mensaje y un nodo de **Discord** que lo envía.

### Nodos utilizados

#### Nodo 1: Webhook
- **Tipo:** Webhook
- **Función:** Iniciar el workflow escuchando unos datos por el nodo webhook

#### Nodo 2: Set
- **Tipo:** Set Node
- **Función:** Generar el mensaje "Hola soy n8n"

#### Nodo 3: Discord
- **Tipo:** Send a message
- **Función:** Generar el mensaje "Hola soy n8n"

## Dashboard n8n

![Captura 1](Capturas/Captura1.png)

## Funcionando en discord

![Captura 2](Capturas/Captura2.png)

## Integracion de docker

![Integración con Docker](Capturas/Captura3.png)

## Reflexión Técnica

### 1. ¿Qué fue lo más difícil de la instalación?
Lo más desafiante fue configurar correctamente la integración entre Docker Desktop y WSL2. Inicialmente, el comando `docker` no era reconocido dentro de la distribución de Linux en WSL, lo que requería activar manualmente la integración en la configuración de Docker Desktop. Una vez comprendido el flujo de configuración, el proceso fue sencillo.

### 2. ¿Qué ventajas tiene n8n?
- **Código abierto:** Es auto-hospedable y gratuito, lo que da control total sobre los datos.
- **Interfaz visual intuitiva:** Permite crear automatizaciones complejas sin código.
- **Múltiples integraciones:** Soporta más de 200 aplicaciones y servicios.
- **Auto-hospedaje:** Puedes instalarlo en tu propio servidor o usar Docker.
- **Flexibilidad:** Permite usar JavaScript/TypeScript para personalizaciones avanzadas.

### 3. ¿Qué diferencia encontraron entre Docker y local?
- **Docker:** Más limpio, no instala dependencias en el sistema, fácil de eliminar, ideal para producción.
- **Local (npm):** Requiere instalar Node.js y dependencias, más propenso a conflictos de versiones, pero más rápido para desarrollo.

### 4. ¿Para qué casos reales usarían automatización?
- Notificaciones automáticas de formularios web.
- Sincronización de datos entre diferentes aplicaciones.
- Procesamiento de archivos y datos.
- Envío de reportes periódicos por email.
- Integración con redes sociales y mensajería.
- Webhooks para recibir datos de externos.

### 5. ¿Qué les gustaría automatizar en el futuro?
- Procesamiento de facturas y documentos.
- Respuestas automáticas a correos electrónicos.
- Sincronización de bases de datos.
- Monitoreo de sitios web y alertas.
- Publicación automática en redes sociales.
- Integración con inteligencia artificial (OpenAI).

---

## Conclusiones

La instalación de n8n mediante Docker resultó ser una opción eficiente y profesional. A pesar de los desafíos iniciales con la configuración de WSL2, una vez resueltos, el proceso fue fluido. La creación del primer workflow "Hola Mundo" permitió comprender la lógica de funcionamiento de n8n y su potencial para automatizar tareas. Las integraciones adicionales como Discord demuestran la versatilidad de la plataforma.
