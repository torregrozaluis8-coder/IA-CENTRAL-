# IA Central — Aplicación Android Nativa (Kotlin + Jetpack Compose)

Asistente personal de inteligencia artificial para Android activado por voz con el comando **«Hola IA»**, arquitectura limpia multimódulo y diseño futurista oscuro.

## Arquitectura por Módulos (10 módulos)

- `:app` — Punto de entrada, `MainActivity`, `IaCentralApplication`, contenedor de dependencias (`AppContainer`), `AndroidManifest.xml`, `FileProvider`.
- `:core:model` — Modelos de dominio (`AssistantAction`, `AutomationMacro`, `MemorySnapshot`, `PendingCommandDraft`, `SequenceExecutionState`, etc.).
- `:core:permissions` — Gestor de permisos (`RECORD_AUDIO`, `POST_NOTIFICATIONS`, `WRITE_SETTINGS`, almacenamiento, Accesibilidad) y puerta de confirmación sensible (`SensitiveActionGate`).
- `:core:voice` — Reconocimiento continuo en español (`SpeechRecognizer` `es-ES`) con detección de **«Hola IA»**, servicio en primer plano (`VoiceWakeForegroundService`) y síntesis de voz (`TextToSpeech`).
- `:core:ai` — Motor conversacional (`ConversationalAiEngine`), respaldo local sin conexión (`LocalAndroidCommandEngine`), memoria persistente (`AssistantMemoryEngine`) y ejecutor nativo (`NativeCommandExecutor`).
- `:core:accessibility` — `IaCentralAccessibilityService` autorizado por el usuario para leer pantalla, pulsar elementos, escribir, desplazarse y navegar.
- `:core:system` — Control real de volumen (`AudioManager`), brillo (`Settings.System`), linterna (`CameraManager`), paneles de Ajustes, lanzador de aplicaciones (`PackageManager`) y `Intent`s de llamada/mensaje tras confirmación.
- `:core:files` — Explorador, búsqueda y apertura de archivos (`FileProvider`), creación de carpetas y borrado protegido.
- `:core:automation` — Rutinas multi-paso persistidas con `DataStore` y programación diaria compatible con Android 8–15 mediante `AlarmManager` (`ScheduledAutomationScheduler` + `ScheduledRoutineReceiver`).
- `:feature:assistant` — UI Jetpack Compose Material 3 oscura con botón central de voz, Centro de Control Nativo, borrador editable antes de ejecutar, pestañas de Pantalla, Sistema, Archivos, Automatizaciones, Memoria y Permisos.

## Cómo compilar, firmar e instalar en tu teléfono Android

### 1. Requisitos en tu PC/Mac
- **Android Studio** (Ladybug / Meerkat o superior) con **JDK 17** y **Android SDK 35**.
- Copia `local.properties.example` como `local.properties` y añade tu clave opcional de Gemini (`GEMINI_API_KEY=...`). Los comandos locales funcionan incluso sin clave o sin Internet.

### 2. Compilar e instalar versión de prueba firmada (APK)
#### Desde Android Studio:
1. Abre la carpeta `android-ia-central`.
2. Espera a que Android Studio sincronice Gradle 8.9 y descargue las dependencias.
3. Activa **Depuración USB** en *Ajustes → Opciones de desarrollador* de tu teléfono y conéctalo por USB.
4. Pulsa **Run ▶** (o genera el APK desde *Build → Build Bundle(s) / APK(s) → Build APK(s)*).

#### Desde terminal:
```bash
# 1. En android-ia-central/ (la primera vez genera gradlew si no existe aún):
gradle wrapper --gradle-version 8.9

# 2. Ejecutar pruebas unitarias y compilar APK de prueba firmado:
./gradlew test assembleDebug

# O APK release firmado (usa keystore.properties si existe, o firma debug para pruebas):
./gradlew assembleRelease

# 3. Instalar en el teléfono conectado por USB:
adb install -r app/build/outputs/apk/debug/app-debug.apk
# (o app/build/outputs/apk/release/app-release.apk)
```
También puedes copiar `app-debug.apk` o `app-release.apk` al teléfono y abrirlo desde el gestor de archivos habilitando *Instalar aplicaciones desconocidas*.

### 3. Preparar publicación privada / prueba interna en Google Play
1. Crea tu clave de subida (una sola vez):
   ```bash
   keytool -genkey -v -keystore ia-central-upload.jks -keyalg RSA -keysize 2048 -validity 10000 -alias iacentral
   ```
2. Copia `keystore.properties.example` como `keystore.properties` y rellena `storeFile`, `storePassword`, `keyAlias` y `keyPassword`.
3. Genera el App Bundle firmado (`.aab`):
   ```bash
   ./gradlew bundleRelease
   ```
4. Sube `app/build/outputs/bundle/release/app-release.aab` a **Google Play Console → Pruebas → Prueba interna** y añade tu cuenta de Gmail en la lista de testers para descargarlo desde Google Play en tu teléfono.

## Permisos y verificación en el teléfono
1. Al abrir **IA Central**, concede **Micrófono** y **Notificaciones**.
2. En **Centro Nativo** o **Permisos**, autoriza **Modificar ajustes del sistema (`WRITE_SETTINGS`)** para cambiar el brillo.
3. Activa **IA Central — Control por Voz** en *Ajustes → Accesibilidad → Aplicaciones instaladas* y activa el interruptor local de autorización en la app.
4. Prueba los botones reales de **Centro Nativo** (*Abrir WhatsApp*, *Subir/Bajar volumen*, *Brillo al 35%*, *Comprobar accesibilidad*) y verifica los resultados reportados por `NativeCommandExecutor`.

## Compilación automática en GitHub Actions (APK descargable)
El flujo `/.github/workflows/android-apk.yml` compila automáticamente `:app:assembleDebug` en GitHub Actions con **JDK 17**, **Android SDK 35** y **Gradle 8.9** (generando el wrapper si solo existe `gradle-wrapper.properties`), sin claves API ni secretos en el repositorio.

- **Ruta del APK generado en el runner**: `android-ia-central/app/build/outputs/apk/debug/app-debug.apk`
- **Nombre del artefacto publicado**: `ia-central-debug-apk`
- **Cómo descargarlo**:
  1. Sube el proyecto a tu repositorio en GitHub (`main` o `master`) o ejecuta manualmente **Actions → Build Android Debug APK → Run workflow**.
  2. Entra en la ejecución completada, baja a la sección **Artifacts** y descarga `ia-central-debug-apk`.
  3. Descomprime el `.zip` obtenido para extraer `app-debug.apk` e instálalo en tu teléfono Android.

