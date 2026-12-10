
# 🏠 InmoBot AI – Real Estate Automation

![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71)
![Gemini](https://img.shields.io/badge/Gemini-Generative_AI-4285F4)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-Integration-34A853)
![Gmail](https://img.shields.io/badge/Gmail-Notifications-EA4335)

## 📌 Descripción

InmoBot AI es un proyecto personal de automatización de procesos inmobiliarios mediante inteligencia artificial generativa, diseñado para optimizar la recepción, clasificación, registro y seguimiento de potenciales clientes.

La solución integra n8n, Google Gemini, Google Sheets y Gmail en un flujo automatizado, facilitando la gestión de solicitudes comerciales y reduciendo tareas manuales.

## 🎯 Objetivos

- Automatizar la captación de potenciales clientes.
- Clasificar solicitudes según su prioridad comercial.
- Centralizar información en Google Sheets.
- Generar recomendaciones y respuestas personalizadas mediante IA.
- Notificar automáticamente al asesor inmobiliario.

## ⚙️ Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| n8n | Orquestación y automatización de procesos |
| Google Gemini | Procesamiento de lenguaje natural e IA generativa |
| Google Sheets | Registro centralizado de solicitudes |
| Gmail | Notificaciones automáticas |
| OAuth 2.0 | Autenticación de servicios de Google |
| JSON | Intercambio de datos estructurados |
| Docker | Entorno de ejecución local |
| Git y GitHub | Control de versiones y documentación |

## 🔄 Arquitectura del workflow

```mermaid
flowchart TD
    A[Formulario inmobiliario] --> B[Basic LLM Chain]
    C[Google Gemini] --> B
    D[Structured Output Parser] --> B
    B --> E[Google Sheets]
    E --> F[Gmail]
```

## 🚀 Funcionalidades

### 1. Captación de clientes

Formulario para recopilar información del cliente, distrito, presupuesto, tipo de inmueble, operación y consultas adicionales.

### 2. Procesamiento mediante IA

Google Gemini analiza la solicitud y genera:

- Prioridad comercial: Alta, Media o Baja.
- Resumen de la solicitud.
- Acción comercial recomendada.
- Propuesta de respuesta personalizada.

### 3. Registro automatizado

Almacenamiento de los datos del cliente y del análisis generado por IA en Google Sheets.

### 4. Notificación automática

Envío de un correo electrónico al asesor inmobiliario con los datos de la solicitud y las recomendaciones generadas.

## 🔐 Seguridad y buenas prácticas

- Las credenciales y claves API no se incluyen en el repositorio.
- Autenticación mediante OAuth 2.0 para los servicios de Google.
- Instrucciones para evitar la generación de propiedades, precios o disponibilidades ficticias.
- Supervisión humana antes de contactar al cliente.

## 📥 Instalación y configuración

1. Instalar n8n localmente o mediante Docker.
2. Descargar el archivo `workflow.json`.
3. Importar el workflow desde n8n.
4. Configurar las credenciales de Google Gemini, Google Sheets y Gmail.
5. Crear una hoja de cálculo con las siguientes columnas:

   `fecha`, `nombre`, `correo`, `distrito`, `presupuesto`, `tipo_inmueble`, `operacion`, `mensaje`, `prioridad`, `resumen`, `accion_recomendada`, `respuesta`.

6. Seleccionar la hoja de cálculo en el nodo correspondiente.
7. Configurar el correo electrónico del asesor.
8. Ejecutar las pruebas del formulario y activar el workflow cuando esté correctamente configurado.

## 🧪 Estado del proyecto

Prototipo funcional desarrollado en un entorno local.

Se realizaron pruebas individuales de recepción de formularios, procesamiento mediante IA, registro en Google Sheets y envío de notificaciones por Gmail.

## 📈 Futuras mejoras

- Integración con WhatsApp Business.
- Integración con plataformas CRM.
- Seguimiento automatizado de clientes.
- Dashboard de indicadores comerciales.
- Gestión de errores y reintentos automáticos.

## 👨‍💻 Autor

**Yeral Francesco Pacherre Trujillo**

Estudiante de Ingeniería de Sistemas Computacionales.

Interés en Data Analytics, Business Intelligence, Inteligencia Artificial y Automatización de Procesos.

- [LinkedIn](https://www.linkedin.com/in/yeral-pacherre/)
- [GitHub](https://github.com/YeralPacherreTrujillo)

---

Proyecto personal desarrollado con fines de aprendizaje y portafolio profesional – 2026.
