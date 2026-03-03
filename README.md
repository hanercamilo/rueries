![Rueries Logo](assets/vite-C49brna2.svg)

# Rueries — Modern HTTP Client

**Cliente HTTP web minimalista y funcional, pensado como alternativa ligera a Postman. Permite construir y lanzar peticiones HTTP directamente desde el navegador, con soporte para parámetros arrastrables, headers, body, historial de peticiones, proxy CORS y más. Creado con vibe coding en Bolt.new.**

[![Demo en Vivo](https://img.shields.io/badge/Demo-Vivo-brightgreen?style=for-the-badge)](https://rueries.milacho.com)
[![GitHub](https://img.shields.io/badge/GitHub-hanercamilo-181717?style=for-the-badge&logo=github)](https://github.com/hanercamilo)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-hanercamilo-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/hanercamilo)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-hanercamilo-FFDD00?style=for-the-badge&logo=buymeacoffee)](https://buymeacoffee.com/hanercamilo)

---

## Tabla de Contenidos

- [¿Qué es Rueries?](#qué-es-rueries)
- [Características Principales](#características-principales)
- [Tecnologías Utilizadas](#tecnologías-utilizadas)
- [Características Detalladas](#características-detalladas)
- [Casos de Uso](#casos-de-uso)
- [Demo](#demo)

---

## ¿Qué es Rueries?

**Rueries** es un cliente HTTP web moderno y liviano que permite construir, configurar y ejecutar peticiones HTTP desde el navegador sin instalar nada. Su interfaz limpia e intuitiva lo convierte en una herramienta práctica para desarrolladores que necesitan probar APIs, depurar endpoints o explorar servicios REST rápidamente, tanto en entornos locales como remotos.

Con soporte para proxy CORS integrado, Rueries puede ejecutar peticiones contra cualquier URL, incluyendo APIs que normalmente bloquearían las solicitudes desde el navegador. Es el mini Postman que siempre tienes a mano, sin fricción y sin instalación.

---

## Características Principales

🌐 **Métodos HTTP** - Soporte para GET, POST, PUT, PATCH, DELETE y demás métodos estándar  
🔧 **Query Parameters** - Agrega, edita y activa/desactiva parámetros de consulta con checkboxes individuales  
↕️ **Drag & Drop** - Reordena parámetros, headers y demás campos arrastrándolos según tu conveniencia  
📋 **Headers Configurables** - Gestiona todos los headers de la petición de forma visual e individual  
📦 **Body** - Configura el cuerpo de la petición para métodos que lo requieran  
📜 **Historial de Peticiones** - Accede y reutiliza peticiones anteriores desde el panel lateral  
🔁 **Import desde cURL** - Importa peticiones directamente pegando un comando cURL  
🛡️ **CORS Proxy Integrado** - Ejecuta peticiones contra cualquier URL externa sin restricciones de CORS  
🌙 **Modo Claro / Oscuro** - Cambia el tema de la interfaz según tu preferencia  
⏱️ **Timeout Configurable** - Define el tiempo máximo de espera de cada petición en milisegundos (0 = sin límite)  
⚡ **Sin Registro** - No requiere login ni cuenta, abre y empieza a usarlo  
📱 **Responsive Design** - Funciona desde el navegador en cualquier dispositivo  

---

## Tecnologías Utilizadas

[![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![Bolt.new](https://img.shields.io/badge/Bolt.new-VibeCoding-FF6B6B?style=flat-square)](https://bolt.new)
[![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://vercel.com)

---

## Características Detalladas

### 🔧 Configuración de la Petición

El panel principal permite construir la petición completa desde cero: selecciona el método HTTP, ingresa la URL y ajusta los parámetros, headers y body según lo necesites. Cada campo es independiente y activable con un checkbox, lo que te permite preparar múltiples configuraciones y activar solo las que necesitas en cada prueba.

### ↕️ Parámetros Arrastrables

Los query parameters, headers y demás filas se pueden reordenar mediante drag & drop, lo que facilita organizar y priorizar visualmente los campos sin tener que borrar y volver a crear entradas.

### 📜 Historial de Peticiones

El panel lateral almacena el historial de todas las peticiones ejecutadas durante la sesión, permitiéndote reutilizarlas con un clic. Ideal para iterar sobre el mismo endpoint con diferentes parámetros o comparar respuestas rápidamente.

### 🔁 Import desde cURL

¿Tienes un comando cURL copiado de la documentación de una API, de DevTools o de un colega? Pégalo directamente en Rueries y la app construye automáticamente la petición completa con todos sus headers, parámetros y método. Ahorra tiempo y elimina errores de transcripción.

### 🛡️ CORS Proxy Integrado

Muchas APIs bloquean peticiones directas desde el navegador por políticas CORS. Rueries incluye un proxy configurable que enruta las peticiones para superar estas restricciones, permitiendo probar endpoints tanto en entornos locales como en internet sin necesidad de configuración adicional.

### ⏱️ Timeout Configurable

Define cuánto tiempo debe esperar Rueries antes de cancelar una petición sin respuesta. Configura el valor en milisegundos o déjalo en 0 para no establecer ningún límite.

---

## Casos de Uso

### 👨‍💻 Desarrolladores Backend

- Prueba rápida de endpoints REST durante el desarrollo sin salir del navegador
- Depuración de APIs con headers personalizados y body JSON
- Reutilización de peticiones frecuentes desde el historial

### 🔍 QA y Testing de APIs

- Verificación de respuestas de endpoints con diferentes combinaciones de parámetros
- Importación de peticiones desde cURL para reproducir escenarios exactos
- Pruebas contra APIs con restricciones CORS gracias al proxy integrado

### 🎓 Aprendizaje y Educación

- Exploración de APIs públicas para aprender sobre HTTP y REST sin instalar software
- Herramienta didáctica para explicar métodos HTTP, headers y parámetros de forma visual
- Entorno de prueba accesible desde cualquier dispositivo en el aula

### 🚀 Prototipado Rápido

- Validación rápida de endpoints de terceros antes de integrarlos en un proyecto
- Exploración de APIs desconocidas sin configurar ningún entorno local

---

## Demo

**Prueba Rueries ahora mismo en:** https://rueries.milacho.com

No requiere instalación ni registro. Abre la app, ingresa tu URL y empieza a lanzar peticiones.

---

### 🚀 Query faster. Build smarter. Work efficiently.

**Desarrollado con ❤️ y vibe coding por [hanercamilo](https://github.com/hanercamilo)**

[![GitHub](https://img.shields.io/badge/GitHub-hanercamilo-181717?style=flat-square&logo=github)](https://github.com/hanercamilo) • [![LinkedIn](https://img.shields.io/badge/LinkedIn-hanercamilo-0077B5?style=flat-square&logo=linkedin)](https://linkedin.com/in/hanercamilo) • [![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-hanercamilo-FFDD00?style=flat-square&logo=buymeacoffee)](https://buymeacoffee.com/hanercamilo)
