# Gestor de archivos para el Karoo

El Karoo no trae el gestor de archivos de Android. Sin él, ninguna app puede pedir permiso para
copiar archivos en la carpeta de mapas del Karoo (`offline/maps`). Hace falta, por ejemplo, para
instalar los mapas de [BocasMTB](https://github.com/Bocas84/KarooBocasMaps).

Solo se necesita **una vez**: cuando la app ya tiene el permiso de la carpeta, se puede borrar.

## Descarga

**[Karoo-GestorArchivos.apk](https://github.com/Bocas84/karoo-gestor-archivos/releases/latest/download/Karoo-GestorArchivos.apk)** (6,2 MB)

## Instalación

1. En el móvil, abre el enlace de descarga de arriba.
2. Pulsa **Compartir** y elige la app **Hammerhead Companion**. El Karoo lo instala solo.
3. Abre BocasMTB en el Karoo. Si te lo pide, pulsa **Dar permiso de archivos**, activa
   **Dar acceso para gestionar todos los archivos** y vuelve atrás.
4. Pulsa instalar el mapa → **Continuar**.
5. Se abre el gestor de archivos en la carpeta principal del Karoo (pone «No se puede usar esta
   carpeta»; es normal). Baja hasta la carpeta **offline** y entra; dentro, entra en **maps**.
6. Pulsa **Usar esta carpeta** → **Permitir**.

Listo. A partir de ahí la app recuerda el permiso.

## Qué es exactamente

- Es el gestor de archivos estándar de Android 12 (`com.android.documentsui`, versión 12), sin
  cambios, sacado del sistema del Karoo.
- Lleva la firma del sistema del Karoo. Por eso funciona: otros gestores de archivos no pueden dar
  permiso sobre esa carpeta.
- Es software libre del Android Open Source Project, con licencia Apache 2.0 (ver `LICENSE`).
  Código fuente: https://android.googlesource.com/platform/packages/apps/DocumentsUI
- SHA-256 del archivo:
  `eb87709c25b205850caf93de01b1c69964d1e3b59070f271fb9aa7a36cbb83a9`

Este repositorio no tiene relación con Hammerhead ni con Google. Android es una marca de Google LLC.
