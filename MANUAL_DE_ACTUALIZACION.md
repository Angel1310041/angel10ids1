# 📋 Manual de Actualización y Presentación de la Aplicación

**Aplicación:** Gestión de Clientes UTTEC  
**Desarrollador:** Angel Gabriel Chávez González  
**Institución:** Universidad Tecnológica Tecámac (UTTEC)  

---

## 📌 1. Control de Versiones

* **Versión Anterior:** `1.0.0+1` (VersionName: `1.0.0`, VersionCode: `1`)
* **Nueva Versión Publicada:** `5.0.1+50` (VersionName: `5.0.1`, VersionCode: `50`)

---

## 🚀 2. Registro de Cambios (Release Notes)

En esta actualización a la versión **5.0.1 - 50** se implementaron las siguientes mejoras principales:

1. **Obtención Dinámica de Versión (`package_info_plus`)**:
   - Integración del paquete `package_info_plus`.
   - Consulta dinámica e impresión de la versión y número de compilación (`Versión 5.0.1 - 50`) en la pantalla de Inicio de Sesión (*LoginPage*).

2. **Implementación de Modo Oscuro (Dark Mode)**:
   - Alternancia entre el tema Claro y Oscuro desde la barra superior (*AppBar*) y el menú de navegación (*Drawer*).
   - Persistencia del tema elegido mediante `SharedPreferences`.

3. **Módulo CRUD de Clientes y Clasificaciones (Cloud Firestore)**:
   - Operaciones de Crear, Leer, Actualizar y Eliminar clientes en tiempo real.
   - Categorización e integración interactiva de clientes desde el módulo de Clasificaciones.

4. **Consumo de APIs REST (PokéAPI)**:
   - Listado e imágenes oficiales en HD, estadísticas base, habilidades, tipos, altura y peso.

5. **Contactos del Dispositivo & WhatsApp**:
   - Permiso en tiempo de ejecución (`flutter_contacts`).
   - Envío directo del mensaje de bienvenida de la UTTEC vía WhatsApp.

6. **Escáner QR y Código de Barras (`mobile_scanner`)**:
   - Apertura automática de URLs universitarias y lectura de códigos de barra (EAN-13, CODE-128, etc.).

---

## 🏬 3. Procedimiento de Actualización en la Tienda (Amazon Appstore & F-Droid)

### A. Preparación del Código y Certificado de Firma (Keystore):
1. **Generación del Keystore de Producción**:
   ```bash
   keytool -genkey -v -keystore android/app/upload-keystore.jks -storepass 123456 -keypass 123456 -alias upload -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Angel Chavez, OU=UTTEC, O=UTTEC, L=Tecamac, ST=Edomex, C=MX"
   ```
2. **Configuración en Gradle (`android/app/build.gradle.kts`)**:
   Vincular `key.properties` para aplicar la firma digital de producción.
3. **Actualización de Versión en `pubspec.yaml`**:
   `version: 5.0.1+50`
4. **Compilación del APK de producción**:
   ```bash
   flutter build apk --release
   ```
   *Ubicación:* `build/app/outputs/flutter-apk/app-release.apk`

---

### B. Proceso en Amazon Appstore:
1. Acceder a **Amazon Developer Console**.
2. Seleccionar la aplicación **Gestión de Clientes UTTEC**.
3. Ir a **Release Tracks** y seleccionar **Replace** para cargar el nuevo archivo `app-release.apk` firmado con la versión 5.0.1.
4. Actualizar la URL de Política de Privacidad (`PRIVACY.md`) y capturas de pantalla reales.
5. Hacer clic en **Submit for Review** ➔ **Release to All Users**.

---

### C. Proceso en F-Droid:
1. Actualización del ID del paquete a `mx.edu.uttec.angel10ids1`.
2. Actualización del archivo de metadatos `fdroid/mx.edu.uttec.angel10ids1.yml`.
3. Publicación del repositorio público en GitHub con la etiqueta (tag) `v1.0.0` / `v5.0.1`.
4. Creación del *Merge Request* en el repositorio de GitLab de F-Droid (`fdroiddata`).

---

## 🔑 4. Aspectos Fundamentales a Considerar al Publicar una Actualización

1. **Incremento Estricto de `versionCode`**: El número entero del build (`buildNumber` o `versionCode`) siempre debe ser mayor que el de la versión anterior (de 1 a 50).
2. **Firma con la Misma Clave (*Release Keystore*)**: Se debe utilizar exactamente el mismo certificado `.jks` que en las publicaciones previas.
3. **Cumplimiento de Políticas de Privacidad**: Enlace público visible a la Política de Privacidad (`PRIVACY.md`).
4. **Compatibilidad y Permisos**: Declarar correctamente permisos sensibles en `AndroidManifest.xml` (`READ_CONTACTS`, `CAMERA`).
