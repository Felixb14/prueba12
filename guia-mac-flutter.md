# Guía: correr OptiFlow Flutter en una Mac

Repo: `https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter` (rama `develop`).

La app usa el backend de Render por defecto, así que no necesitas levantar nada más. La primera petición puede tardar ~1 minuto si Render está dormido.

---

## 1. Revisar qué tiene instalado la Mac

Abre la app **Terminal** y corre:

```bash
flutter --version
flutter doctor
```

- **Flutter:** yo lo probé con la **3.47**. Si la Mac tiene una mucho más vieja (3.2x o menos), actualízala con `flutter upgrade`. Si no te deja (Mac del salón con permisos limitados), avísame.
- **`flutter doctor`** debe salir con ✓ en:
  - **Android toolchain** y **Android Studio**, para el emulador Android.
  - **Xcode**, para el simulador iOS.
  - **VS Code**, si lo vas a usar.
- Si `flutter doctor` pide aceptar las licencias de Android: `flutter doctor --android-licenses` y responde `y` a todo.
- Si pide **CocoaPods** para iOS: `brew install cocoapods` (o `sudo gem install cocoapods`).

## 2. Bajar el proyecto

```bash
cd ~/Desktop
git clone https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter.git
cd Logix-OptiFlow-Flutter
git checkout develop
flutter pub get
```

Si ya lo tenías clonado: `git checkout develop` y `git pull`.

---

## 3. Opción A — Emulador Android (la recomendada para presentar)

Es lo mismo que ya probamos en Windows, así que es lo más seguro.

### Con VS Code

1. Abre la carpeta `Logix-OptiFlow-Flutter` en VS Code (**File → Open Folder**).
2. Instala la extensión **Flutter** si no está (trae Dart).
3. Abajo a la derecha, en la barra azul, haz clic en el dispositivo (o `Cmd+Shift+P` → **Flutter: Select Device**) y elige un emulador Android. Si no hay ninguno, créalo en Android Studio → **Device Manager → Create device** (por ejemplo, Pixel 8).
4. Abre `lib/main.dart` y presiona **F5** (o **Run → Start Debugging**).

### Con la Terminal

```bash
flutter emulators              # lista los emuladores
flutter emulators --launch <id> # abre uno
flutter run                     # compila e instala
```

### Con Android Studio

**File → Open** → la carpeta del proyecto → elige el emulador arriba → botón ▶ **Run**.

---

## 4. Opción B — Simulador iOS

iOS nunca se compiló todavía (solo se puede en Mac), así que **hazlo antes de la clase**. La primera compilación tarda bastante porque descarga ML Kit y Firebase.

### Paso único: configurar Xcode

1. Abre **`ios/Runner.xcworkspace`** (el `.xcworkspace`, no el `.xcodeproj`):
   ```bash
   open ios/Runner.xcworkspace
   ```
2. En la izquierda elige **Runner** (el ícono azul) → target **Runner**.
3. Pestaña **Signing & Capabilities**:
   - **Team:** elige tu Apple ID (si no aparece: **Xcode → Settings → Accounts → +** y entra con tu Apple ID; una cuenta gratis sirve).
   - Si dice que el **Bundle Identifier** `com.logix.logixOptiflow` ya está usado, cámbialo por uno tuyo, por ejemplo `com.felixb14.optiflow`.
   - Para el **simulador** basta con esto; el equipo solo es obligatorio para un iPhone real.
4. Pestaña **Build Settings** → busca **Other Linker Flags** → agrega `-ObjC` y `-all_load` (es para el probador virtual con ML Kit).

### Correrlo desde Xcode

1. Arriba, al lado del botón ▶, elige un simulador (por ejemplo, **iPhone 16**).
2. Presiona ▶ **Run** (o `Cmd+R`).

### Correrlo desde VS Code o la Terminal

```bash
open -a Simulator   # abre el simulador de iOS
flutter run         # elige el iPhone de la lista
```

En VS Code: abre el simulador, elige el iPhone en **Flutter: Select Device** y presiona **F5**.

### En un iPhone real (opcional)

1. Conecta el iPhone por cable, desbloquéalo y toca **Confiar**.
2. En el iPhone activa **Ajustes → Privacidad y seguridad → Modo de desarrollador** (se reinicia).
3. En Xcode elige tu iPhone arriba y ▶ **Run**.
4. La primera vez el iPhone dice "desarrollador no confiable": **Ajustes → General → VPN y gestión de dispositivos →** tu Apple ID **→ Confiar**.

Con una cuenta gratis la app dura 7 días instalada.

---

## 5. Qué esperar en cada plataforma

| Función | Emulador Android | Simulador iOS | iPhone real |
|---|---|---|---|
| Login, citas, catálogo, pedidos, personal, admin | Sí | Sí | Sí |
| Mapa de ópticas y ubicación | Sí | Sí (ubicación simulada: **Features → Location** en el simulador) | Sí |
| Probador virtual (cámara) | Cámara simulada | No hay cámara: avisa que no está disponible | Sí |
| Escáner | Cámara simulada; el SKU escrito sí | No hay cámara; el SKU escrito sí | Sí |
| Pago con Mercado Pago | Sí | Sí (vuelve a la app al terminar) | Sí |
| Notificaciones push | Sí, si el emulador tiene Google Play (sin probar todavía con un aviso real) | No (solo Android) | No (solo Android) |
| Hora de Lima en citas | Sí | Sí | Sí |

---

## 6. Usar el backend local en vez de Render (opcional)

Solo si levantas el backend en la misma Mac (`mvn spring-boot:run` en `Logix-OptiFlow-Back-End`):

```bash
# Emulador Android
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8080/api/v1/

# Simulador iOS
flutter run --dart-define=API_BASE_URL=http://localhost:8080/api/v1/
```

En VS Code puedes poner lo mismo en `.vscode/launch.json` → `"args": ["--dart-define=API_BASE_URL=..."]`.

---

## 7. Si algo falla

| Problema | Qué hacer |
|---|---|
| `flutter pub get` da error de versiones | La Mac tiene un Flutter viejo: `flutter upgrade`. |
| Error raro después de cambiar de rama o actualizar | `flutter clean` y luego `flutter pub get`. |
| iOS: errores de CocoaPods / `pod install` | `cd ios && pod install --repo-update && cd ..`, y vuelve a correr. |
| iOS: "Signing for Runner requires a development team" | Elige tu **Team** en **Signing & Capabilities** (paso 4.3). |
| iOS: errores de ML Kit al enlazar (`Undefined symbols`) | Revisa que estén `-ObjC` y `-all_load` en **Other Linker Flags**. |
| iOS: "minimum deployment target" | En **Runner → General → Minimum Deployments** pon **15.0**. |
| Android: "No devices found" | Abre el emulador primero (Android Studio → Device Manager → ▶). |
| La app se queda cargando al entrar | Render estaba dormido: espera ~1 minuto y vuelve a intentar. |
| VS Code no ve los emuladores | `Cmd+Shift+P` → **Flutter: Select Device**; si no aparecen, ábrelos desde Android Studio o con `open -a Simulator`. |

Si algo no está en esta tabla, cópiame el error completo y lo vemos.
