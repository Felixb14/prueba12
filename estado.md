# Estado del proyecto (26/11/2026)

## App Flutter

**Terminada para Android.** Mismas pantallas y reglas que la app Kotlin, conectada a la API real.

- Código en `develop` del repo de Flutter (PR #5 a #16 fusionadas). En GitHub solo quedan `main` y `develop`.
- Versión **1.1.0 (2)**, nombre «Logix OptiFlow», ícono de OptiFlow, firmada con la clave de release.
- Publicada en Firebase App Distribution (ver [links.md](links.md)).

### Probado en el emulador Android (backend local)
Los 5 roles completos: paciente (búsqueda y mapa, reservar, reprogramar, cancelar, catálogo, pedidos, recetas, historial, perfil), optometrista (agenda, ficha, atención clínica), asesor (nuevo paciente, nueva cita, cotización, venta con boleta, escáner por SKU), técnico (tablero de producción hasta "listo para entrega") y admin (inventario, nueva montura, precios, reposición, alertas, reportes y CSV, personal, proveedores, horarios). También: permiso y cámara del probador virtual, permiso de notificaciones y registro del celular para push, y hora de Lima con el emulador en otra zona horaria.

### Falta probar (necesita celular real o Render)
- Que llegue una notificación push y que al tocarla abra Notificaciones.
- Probador virtual con un rostro real.
- Escáner con la cámara real.
- Pago con Mercado Pago (solo funciona contra Render).
- Modo sin conexión (cortar internet y ver lo último guardado).

### Plataformas

| Plataforma | Estado |
|---|---|
| Android | Lista y probada. |
| iOS | Configurada (permisos, enlace de vuelta de Mercado Pago, aviso de "sin cámara"), **nunca compilada** (solo se puede en Mac). Push no disponible en iOS. |
| Web | Compila, pero no conecta: el backend no permite CORS desde el navegador. Fuera del alcance. |

## Pendiente (Fase 8)

1. Pruebas en el celular (lista de arriba).
2. Prueba por roles contra Render.
3. Tabla US01–US21 de Flutter para el informe.
4. Actualizar el informe: filas de Flutter (Tablas 134 y 135, secciones 4.2.2.x) y el vínculo de Firebase de Flutter.
5. PR de `develop` a `main` en el repo de Flutter (`main` todavía tiene la versión del 11/11): https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/compare/main...develop?expand=1
6. Compilar y probar iOS en la Mac.
7. (Opcional) Para web: activar CORS en la configuración de seguridad del backend.
