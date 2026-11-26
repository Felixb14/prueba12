# Guion para presentar OptiFlow

## Antes de empezar (10 minutos antes)

1. Abre **Swagger** (https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) para despertar Render. Si tarda, espera: la primera vez puede demorar ~1 minuto.
2. Abre el **emulador Android** y deja la app instalada y en la pantalla de login.
   - **Plan A:** `flutter run` desde VS Code o Android Studio (ver [guía de la Mac](guia-mac-flutter.md)).
   - **Plan B (si Flutter no compila):** descarga `optiflow-flutter-1.1.0.apk` de [Releases](https://github.com/Felixb14/prueba12/releases) y **arrástralo encima del emulador**; se instala solo.
3. Ten a mano las cuentas de prueba de cada rol (paciente, optometrista, asesor, técnico y admin). No van en este repo.
4. Si vas a mostrar la versión Kotlin, instala también `optiflow-kotlin-1.1.apk`. Las dos se llaman «Logix OptiFlow» y tienen el mismo ícono: abre la que corresponde desde la lista de apps recientes o desinstala la otra.

## Orden sugerido de la demo (8–10 minutos)

### 1. Contexto (1 min)
- OptiFlow: plataforma para ópticas. Pacientes reservan y siguen sus pedidos; el personal atiende, vende, produce y administra.
- Una sola API en Render y dos apps con el mismo comportamiento: **Kotlin** (Android nativo) y **Flutter** (Android e iOS con el mismo código).

### 2. Paciente (3 min)
1. **Login** como paciente → **Inicio**: próxima cita, accesos rápidos y monturas destacadas.
2. **Buscar**: ópticas en el **mapa**, distancia y primer horario libre.
3. **Reservar cita**: óptica → fecha → hora → confirmar. Mostrar que aparece en **Citas** (también se puede reprogramar o cancelar).
4. **Catálogo** → detalle de montura → **Probar virtualmente** (solo con cámara real; en el emulador solo se ve la cámara simulada).
5. **Pedidos**: avance de fabricación de los lentes. **Perfil**: recetas, historial y compras.

### 3. Personal (4 min)
1. **Optometrista**: agenda del día → atención clínica en 3 pasos (examen, antecedentes, receta).
2. **Asesor**: cotización con la receta del paciente → venta cobrada en efectivo → boleta. El paciente también puede pagar la venta desde su app con **Mercado Pago** (solo contra Render). Escáner de etiquetas (con el SKU escrito si no hay cámara).
3. **Técnico**: tablero de producción (por iniciar → en producción → control de calidad → listo).
4. **Admin**: inventario y stock crítico, alertas, reportes del mes con **exportación CSV**, personal, proveedores y horarios.

### 4. Cierre (1 min)
- Mismas historias de usuario (US01–US21) en Kotlin y Flutter.
- Distribución por **Firebase App Distribution** (vínculos en [links.md](links.md)).
- Modo sin conexión: las apps muestran lo último descargado si no hay internet.

## Qué decir si preguntan

| Pregunta | Respuesta corta |
|---|---|
| ¿Funciona en iOS? | Sí, el mismo código de Flutter compila para iOS. En el simulador no hay cámara (el probador avisa) y las notificaciones push son solo Android. |
| ¿Y en web? | Compila, pero el backend todavía no permite peticiones desde el navegador (CORS) y en web no hay cámara ni caché local. El alcance es móvil. |
| ¿Por qué dos apps? | Kotlin es la app nativa; Flutter demuestra la misma funcionalidad multiplataforma con una sola base de código. |
| ¿De dónde salen los datos? | Todo viene de la API en Render (Swagger lo muestra); no hay datos de demostración dentro de la app. |
| ¿Hora de las citas? | Siempre en hora de Lima, aunque el teléfono esté en otra zona horaria. |

## Si algo sale mal en vivo

| Problema | Qué hacer |
|---|---|
| La app se queda cargando | Render dormido: espera un minuto, o muestra Swagger mientras tanto. |
| Flutter no compila en la Mac | Plan B: arrastra el APK al emulador. |
| No hay citas para hoy (atención clínica) | Crea una con el asesor ("Nueva cita") o reserva como paciente para hoy. |
| El emulador no abre | Abre Android Studio → Device Manager → ▶ en el emulador. |
