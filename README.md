# Centinel

**Aplicación móvil para la comunicación y gestión institucional de situaciones de acoso escolar en el nivel secundario.**

Proyecto de Grado para optar por el título de **Ingeniero en Informática** — Facultad de Ingeniería, Universidad Católica de Salta (UCASAL), Salta, Argentina (2026).

* **Autor:** Gastón Enrique Díaz
* **Director:** Lic. José A. Peralta

---

## Descripción general

Centinel es una aplicación móvil desarrollada para dispositivos **Android** orientada a estudiantes de nivel secundario y autoridades educativas (**director** y **vicedirector**). Permite comunicar situaciones de acoso escolar, ciberacoso o conflictos de convivencia mediante reportes guiados e identificados dentro de cada institución, y brinda herramientas para organizar su seguimiento mediante casos, actuaciones institucionales, mensajería interna, indicadores estadísticos y exportación de documentos en PDF A4.

### Funcionalidades principales

* **Arquitectura multiinstitucional con control de acceso por rol:** separación de datos por establecimiento educativo mediante políticas de Seguridad a Nivel de Fila (**RLS**) en PostgreSQL y reglas de acceso propias en Supabase Storage.
* **Incorporación controlada de estudiantes:** generación de códigos QR grupales y códigos alfanuméricos temporales (10 caracteres en Base32, vigencia de 5 minutos) asociados a institución y curso, con verificación de unicidad de DNI y correo electrónico, y aprobación institucional previa.
* **Comunicación de reportes (Estudiante):** formulario guiado en 4 pasos, carga validada de evidencia multimedia (hasta 5 imágenes con máximo conjunto de 25 MB y 1 video de hasta 40 MB, con tope combinado de 65 MB), aviso diferenciado de canales de ayuda (911 para emergencias y Línea 102 para escucha y orientación), mensajería bidireccional por reporte y función de ocultamiento temporal de la bandeja (6, 8 o 12 horas).
* **Gestión de casos y actuaciones (Autoridad educativa):** diferenciación entre reporte inicial y caso institucional, asociación de múltiples reportes a un mismo caso, transiciones de estado automáticas (`Abierto` → `En seguimiento` → `Finalizado` irreversible), historial cronológico de eventos y exportación de actas y expedientes completos a PDF A4.
* **Panel de estadísticas y módulo educativo:** métricas de convivencia filtrables por turno, síntesis diagnóstica automática, visualizaciones en cuatro ejes, exportación del informe estadístico a PDF y contenidos orientativos sobre acoso escolar, ciberacoso y convivencia.
* **Seguridad de sesión:** tokens de sesión mantenidos en memoria durante la sesión activa (`persistSession: false`, sin persistencia entre reinicios), resguardo cifrado local en Android Keystore (`expo-secure-store`) para el adaptador de autenticación y los estados locales de privacidad y lectura (como la marca temporal del ocultamiento temporal de reportes), y cierre automático de sesión tras 5 minutos de inactividad.

---

## Stack tecnológico y versión evaluada

* **Versión de la aplicación:** `1.0.1` (`com.centinel.app`, compatibilidad mínima Android 7.0 / API 24)
* **Cliente móvil:** React Native `0.88.1` · React `19.3.0` · Expo SDK `58` (`~58.0.23`) · TypeScript `~6.0.3`
* **Navegación y estado:** Expo Router `~58.0.30` · Zustand `^5.0.3`
* **Módulos nativos Expo:** `expo-camera`, `expo-crypto`, `expo-file-system`, `expo-image-picker`, `expo-print`, `expo-secure-store`, `expo-sharing`
* **Backend as a Service (BaaS):** Supabase (PostgreSQL con RLS en 10 tablas, Supabase Auth con JWT, Supabase Storage con bucket privado `report-attachments`, Supabase Realtime)

---

## Requisitos previos

* **Node.js** `22.13.x` o superior (versión requerida para Expo SDK 58)
* **npm** (incluido con Node.js)
* Un proyecto de **Supabase** (PostgreSQL, Auth, Storage y Realtime)
* Un dispositivo físico **Android** (con Expo Go o compilación `preview`) o un emulador Android configurado

---

## Instalación y configuración local

1. **Clonar el repositorio e instalar dependencias:**
   ```bash
   git clone https://github.com/gastonenriquediaz-wq/Centinel.git
   cd Centinel
   npm install
   ```

2. **Configurar las variables de entorno:**
   Copiar el archivo de plantilla `.env.example` a `.env` en la raíz del proyecto y completar los valores públicos de tu instancia de Supabase:
   ```bash
   cp .env.example .env
   ```
   ```env
   EXPO_PUBLIC_SUPABASE_URL=https://tu-proyecto.supabase.co
   EXPO_PUBLIC_SUPABASE_ANON_KEY=tu-anon-key-aqui
   ```
   > **Nota de seguridad:** nunca deben incorporarse claves secretas (`service_role`) ni credenciales administrativas en el cliente ni en el archivo `.env` público.

3. **Preparar la base de datos y el almacenamiento en Supabase (entorno propio):**
   * Ejecutar en el **SQL Editor** de Supabase, en orden numérico, los scripts de `supabase/migrations/`:
     1. `00_init_extensions.sql`
     2. `01_auth_and_profiles.sql`
     3. `02_courses_and_qr.sql`
     4. `03_reports_and_storage.sql`
     5. `04_messages_and_realtime.sql`
     6. `05_cases_and_protocols.sql`
     7. `06_update_report_and_case_texts.sql`
     8. `07_security_and_registration_fixes.sql`
   * *(Opcional)* Ejecutar `supabase/seed.sql` para cargar la institución ficticia inicial de referencia.
   * Verificar que el bucket privado `report-attachments` (`public: false`) esté creado en **Supabase Storage** con sus políticas de acceso configuradas.

---

## Ejecución y verificación

* **Iniciar el servidor de desarrollo local (Expo + Metro Bundler):**
  ```bash
  npx expo start
  ```
* **Ejecutar directamente en Android (dispositivo conectado o emulador):**
  ```bash
  npm run android
  ```
* **Verificación estática de tipos (TypeScript):**
  ```bash
  npx tsc --noEmit
  ```
* **Generación de APK instalable para distribución interna (`preview`) mediante EAS Build:**
  ```bash
  npx eas-cli@latest build -p android --profile preview
  ```

---

## Estructura del repositorio

```text
.
├── app/                      # Pantallas y rutas (Expo Router)
│   ├── (auth)/               # Inicio de sesión, recuperación y registro con QR/código
│   ├── (student)/            # Panel, creación de reportes, mensajería y módulo educativo
│   └── (authority)/          # Panel directivo, cursos, solicitudes, casos, actas y estadísticas
├── src/
│   ├── components/           # Componentes reutilizables de interfaz
│   ├── data/                 # Contenidos del módulo educativo
│   ├── services/             # Servicios de acceso a Supabase (auth, reports, cases, etc.)
│   ├── store/                # Estado global de sesión con Zustand
│   ├── types/                # Definiciones TypeScript del modelo de datos
│   └── utils/                # Exportación de documentos a PDF A4 y utilidades
├── supabase/
│   ├── migrations/           # Migraciones SQL del esquema, RPCs, triggers y políticas RLS
│   └── seed.sql              # Datos ficticios iniciales de institución de prueba
├── app.json                  # Configuración de Expo y compilación Android
├── eas.json                  # Perfiles de compilación de EAS Build
└── .env.example              # Plantilla de variables de entorno de Supabase
```

---

## Entorno de evaluación académica

Los perfiles, instituciones, reportes, casos y actuaciones utilizados durante la evaluación técnica corresponden íntegramente a **datos ficticios**. El enlace de descarga del paquete instalable (APK) de evaluación y las credenciales temporales de acceso para los perfiles de prueba se encuentran documentados en el **Anexo A** de la memoria del proyecto de grado.
