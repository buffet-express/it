# ITControl Pro — Guía de instalación para un cliente nuevo

Esta carpeta es una base **limpia**: sin datos, claves ni marcas de otro cliente. Cada cliente = un repo GitHub + un proyecto Supabase propios.

Contenido:
- `index.html`, `sw.js`, `manifest.json`, `version.json`, logos/íconos → la app (frontend estático).
- `supabase/01_instalacion.sql` → tablas, permisos (RLS), portal de soporte, ficha QR, adjuntos.
- `supabase/02_notificaciones.sql` + `supabase/functions/notificar/` → avisos push/correo (opcional).
- `supabase/03_primer_superadmin.sql` → primer usuario.
- `supabase/04_endurecimiento.sql` → seguridad (ejecutar después del 03): solo entran correos registrados en Usuarios, protege la clave del portal y las notificaciones.
- `supabase/05_tareas_solicitante.sql` → campo "Solicitado por" en tareas.
- `supabase/07_panel_gerencial.sql` → panel gerencial: impacto en la venta, aprobación de compras y rol Gerencia.
- `supabase/08_gerencia_crear.sql` → Gerencia puede crear tareas, tickets y registrar mantenciones (sin editar equipos ni eliminar).
- `supabase/functions/calendario/` → calendario iCal opcional para Google Calendar (requiere el token `calendario_token` en `app_config`).
- `.github/workflows/deploy.yml` → publica en GitHub Pages y genera `version.json` solo.

> El SQL se reconstruyó desde el código de la app (no desde una base existente) y se probó en un Postgres de simulación. **Pruébalo primero en un proyecto Supabase de prueba** antes de usarlo en el del cliente.

---

## Paso 1 — Supabase (proyecto nuevo del cliente)
1. supabase.com → New project (región cercana). Guarda la contraseña de la BD.
2. **SQL Editor** → pega y ejecuta `01_instalacion.sql`. Debe terminar en *Success*.
3. **Settings → API**: copia **Project URL** y la llave **anon public**.
4. Edita `03_primer_superadmin.sql`: cambia `CAMBIAR@cliente.cl` por el correo exacto del administrador (el de su cuenta Google/Microsoft). Ejecútalo. Luego ejecuta `04_endurecimiento.sql`. A partir de ahí, para dar acceso a alguien hay que crearlo primero en el módulo Usuarios.

## Paso 2 — Login (Authentication)
1. **Authentication → URL Configuration**: *Site URL* = URL final de la app (ej. `https://app.cliente.cl/`). Agrega la misma en *Redirect URLs*.
2. **Authentication → Providers**: activa **Google** y/o **Azure (Microsoft)** con credenciales propias del cliente (ver `login-microsoft-azure.md` del proyecto: permisos `email, openid, profile, User.Read`, consentimiento de administrador, claims opcionales `email` y `preferred_username`, y Azure Tenant URL).
3. Desactiva el registro por correo/contraseña si no lo usarás (Providers → Email → *Enable sign ups* off). Quien entre con Google/Microsoft sin estar en la tabla `usuarios` no verá datos.

## Paso 3 — Configurar el frontend (lo único que se edita por cliente)
En `index.html` (busca `PEGA_AQUI`):
```
const SUPABASE_URL      = 'https://XXXX.supabase.co';
const SUPABASE_ANON_KEY = 'eyJ...';            // la llave "anon public"
const VAPID_PUBLIC_KEY  = 'B...';              // solo si usarás notificaciones (Paso 4)
```
Marca del cliente (opcional pero recomendado):
- `logo.png` (login, ~330×165 px, fondo transparente) y `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` (180×180).
- `manifest.json` → `name` / `short_name`; `index.html` → `<title>` y `apple-mobile-web-app-title`.
- `CNAME` (renombra `CNAME.ejemplo`) solo si usarás dominio propio.
La **marca de cada empresa dentro de la app** (nombre, logo, RUT, locales) se carga desde la propia app (*Crear mi empresa*), no en el código.

## Paso 4 — Notificaciones (opcional)
1. Genera llaves: `npx web-push generate-vapid-keys`. La **pública** va en `index.html`; la **privada** nunca va al repo.
2. Instala Supabase CLI, `supabase login`, `supabase link --project-ref <REF>`.
3. Secrets:
   ```
   supabase secrets set NOTIFY_SECRET=<texto-largo-aleatorio> VAPID_PUBLIC_KEY=<pública> VAPID_PRIVATE_KEY=<privada> \
     VAPID_SUBJECT=admin@cliente.cl APP_URL=https://app.cliente.cl/
   # correo opcional (Resend): RESEND_API_KEY, MAIL_FROM, NOTIFY_EMAIL_TO=a@x.cl,b@x.cl
   ```
4. Despliega: `supabase functions deploy notificar --no-verify-jwt`
5. En `02_notificaciones.sql` reemplaza `PROJECT_REF` y el secreto (el mismo `NOTIFY_SECRET`) y ejecútalo.
6. En la app: *Notificaciones → Activar en este dispositivo* → *Enviar prueba*. En iPhone, instalar primero la app en pantalla de inicio (iOS 16.4+).
Si algo no llega: Edge Functions → `notificar` → Logs, y `select * from net._http_response order by id desc limit 5;`.

## Paso 5 — Publicar (GitHub)
1. Repo **nuevo y privado**; sube el contenido de esta carpeta (sin `.git` previo).
2. Settings → Pages → Source: **GitHub Actions**. Cada push a `main` publica y genera `version.json` (la app se actualiza sola en los equipos).
3. Dominio propio: DNS CNAME hacia `<usuario>.github.io`, archivo `CNAME` en el repo y *Enforce HTTPS*.

## Paso 6 — Primer uso y prueba final
1. Entra con el correo del super admin → **Crear mi empresa** (nombre, prefijo de códigos, locales, logo, **url_base** = URL de la app).
2. *Mi empresa* → define la **clave del portal de soporte** (sin clave no se pueden crear tickets).
3. *Usuarios* → agrega personas con el **correo exacto** de su cuenta y un rol:
   `super_admin`/`titular` (todo) · `admin_empresa` (administra su empresa) · `tecnico` (opera: crea/edita/elimina) · `lectura_empresa` (solo ver) · `basico` (solo ficha por QR).
4. Prueba: crear un equipo, subir un adjunto a una compra, abrir el portal `…/?s=<id-empresa>`, crear un ticket y verlo en Soporte, escanear una ficha QR.

## Qué cambia entre clientes (checklist rápido)
Proyecto Supabase · URL + anon key · VAPID · secrets · proveedores de login · logo/íconos/manifest/título · dominio/CNAME · primer super admin. Nada más en el código.

## Gestión de incidentes (incluida)
Módulos **Soporte** (kanban + ficha) e **Incidentes e indicadores**. Todo es configurable por empresa en *Soporte → Compromisos* (solo administrador).
- **Trazabilidad:** cada ticket tiene local, categoría, criticidad (la fija TI), responsable (técnico), estado, historial con autor y fecha, conversación y notas internas. Los técnicos se crean en *Usuarios* con rol `tecnico`.
- **Estados:** pendiente → en curso → resuelta → cerrada (+ reapertura, que se cuenta). "En espera" (con motivo) pausa el reloj.
- **Tiempos (3 hitos):** primera respuesta (primer mensaje público o asignación), recuperación operacional (botón *Servicio recuperado*) y solución definitiva (*Resolver*). Metas por criticidad, medidas en **horas de servicio**: horario hábil, días y feriados configurables; "Crítica" puede medirse 24x7. Metas iniciales (editables): Crítica 15 min / 2 h / 1 día · Alta 1 h / 4 h / 2 días · Media 4 h / 1 día / 5 días · Baja 1 día / — / 10 días.
- **Cierre clasificado (obligatorio):** definitiva, temporal, reemplazo de equipo o derivación a terceros + causa + qué se hizo. Las soluciones temporales quedan en una lista "por regularizar".
- **Acciones correctivas:** detector de fallas recurrentes (mismo equipo 3+ en 90 días; misma categoría y local 5+ en 30 días; reapertura dentro de 7 días; todo configurable; las causas "uso del usuario" no cuentan) → botón para crear la acción (causa raíz, medida, responsable, fecha, estado). Muestra si la falla se repitió después de implementarla.
- **Indicadores mensuales por local:** abiertos al inicio, ingresados, cerrados, pendientes al cierre, tiempos (mediana) por hito, % de cumplimiento por hito y global, reincidencias y tipos de cierre. Exporta a Excel (CSV), detalle completo de tickets y PDF (imprimir).
- **Portal público:** pide local y tipo de problema (obligatorios si la empresa tiene locales definidos); el servidor valida el local.
- Definiciones de los números: *abierto al inicio* = creado antes del mes y no resuelto antes de empezar; *pendiente al cierre* = creado antes del fin del mes y no resuelto antes de terminar; *cumplimiento* = tickets del mes cuyo hito se cumplió dentro de la meta ÷ (cumplidos + incumplidos; los que siguen en plazo no cuentan).
- Alcance: la hora se mide en la zona horaria del navegador de quien consulta (pensado para clientes en un solo huso). Un ticket "cerrado" se cierra a mano; no hay cierre automático.

## Notas técnicas
- Permisos: lectura = usuarios de la empresa; escritura = rol técnico o superior; compromisos y eliminar tickets = administrador; crear empresas y borrar todo = super admin. La ficha por QR exige login.
- Portal de soporte: clave bcrypt en el servidor, 5 intentos fallidos bloquean 15 min, máximo 30 tickets/hora por empresa. N° de ticket formato `TK-0001`.
- Se corrigió que las **metas de SLA** no se guardaban en la nube (ahora la configuración vive en `empresas.sla_config`).
- Pruebas incluidas: `supabase/pruebas/` (SQL) y `pruebas/` (interfaz de incidentes).
- Para exportar/respaldar: botón *Respaldar* de la app y copias de Supabase.
- Todo el frontend es un único `index.html`; el módulo de incidentes está en el bloque "INCIDENTES" dentro de la sección Soporte.
