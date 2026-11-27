# Cliente Lealtad: PWA y Android

Este repositorio contiene la aplicación web original y la configuración para generar dos entregables:

## PWA (instalable desde Chrome)

El workflow **Deploy Cliente Lealtad PWA** prepara las páginas y publica la PWA en GitHub Pages. En el primer uso puede ser necesario habilitar GitHub Pages en Settings → Pages → Build and deployment → Source: GitHub Actions.

La PWA incluye:
- Registro de clientes y generación de QR.
- Recuperación de QR.
- Pantalla de cajero y lectura de QR.
- Firebase Realtime Database.
- Instalación desde el menú de Chrome cuando se visita por HTTPS.

## APK Android

El workflow **Build Android APK** empaqueta las páginas con Capacitor y genera un APK de depuración. Se ejecuta desde Actions o al hacer push a main.

El APK se entrega como artefacto de GitHub Actions llamado `cliente-lealtad-android-debug`. Es un APK de depuración, no firmado para distribución en Play Store.

## Datos y configuración

La aplicación sigue utilizando el proyecto Firebase configurado en los HTML. Las reglas de seguridad de Firebase deben restringir el acceso de acuerdo con el modelo de negocio; la configuración web de Firebase no sustituye autenticación ni reglas de base de datos.

La cámara requiere permiso del usuario en Android y permiso del navegador en la PWA. En PWA, el lector QR necesita HTTPS.

## Nota

Se conserva el código funcional existente. Los HTML alternativos y archivos históricos del repositorio no se copian al paquete para evitar publicar pantallas duplicadas o páginas ajenas al flujo principal.
