# 🚀 Guía del equipo — Cómo levantar el proyecto

Esta guía es para que cualquier integrante del equipo pueda clonar el proyecto y
tenerlo corriendo en su máquina en pocos minutos.

---

## 1. Requisitos previos

Instalá esto antes de empezar:

| Herramienta | Versión | Para qué |
|---|---|---|
| **Node.js** | 20 o superior | Correr el proyecto |
| **Git** | cualquiera reciente | Clonar el repo |
| **Chrome o Edge** | actual | El diario por voz solo anda en navegadores Chromium |

Verificá que tenés Node y Git:

```bash
node --version
git --version
```

---

## 2. Clonar e instalar

```bash
git clone https://github.com/martine0161/terrario.git
cd terrario
npm install
```

> `npm install` también genera automáticamente el cliente de Prisma (gracias al
> script `postinstall`). No tenés que hacer nada extra.

---

## 3. Preparar la base de datos

El proyecto usa **SQLite** (un archivo local, no hay que instalar ninguna base).

```bash
npm run db:migrate   # crea la base y aplica el esquema
npm run db:seed      # carga datos de demostración (hábitos, ánimo, bioma)
```

---

## 4. (Opcional) Configurar la IA — Gemini

Los dos agentes (Coach y Terapeuta) usan **Google Gemini**.

- **Sin clave:** la app funciona igual, con respuestas predefinidas (un *stub*).
- **Con clave:** las respuestas pasan a ser IA real.

Para activarla:

1. Generá una clave gratis en **https://aistudio.google.com/apikey**
2. Creá un archivo **`.env.local`** en la raíz del proyecto con:

   ```
   GEMINI_API_KEY=tu_clave_aca
   ```

3. Reiniciá el servidor si ya estaba corriendo.

> El archivo `.env.local` está en `.gitignore`: tu clave **nunca** se sube a GitHub.

---

## 5. Levantar la app

```bash
npm run dev
```

Abrí **http://localhost:3000** en Chrome o Edge. ¡Listo!

---

## 6. Scripts disponibles

| Comando | Qué hace |
|---|---|
| `npm run dev` | Levanta el servidor de desarrollo |
| `npm run build` | Compila la versión de producción |
| `npm run start` | Corre la versión de producción (después de `build`) |
| `npm run lint` | Revisa el código con ESLint |
| `npm run db:migrate` | Crea / actualiza la base de datos |
| `npm run db:seed` | Carga datos de demostración |

---

## 7. Probarla en el celular (como PWA instalable)

La app es una **PWA**: se puede instalar en el teléfono como si fuera una app
nativa. Como instalar requiere **HTTPS**, usamos un túnel:

1. Dejá el servidor corriendo (`npm run dev`).
2. En **otra terminal**, levantá el túnel:

   ```bash
   npx cloudflared tunnel --url http://localhost:3000
   ```

3. Te imprime una URL `https://...trycloudflare.com`. Abrila en el navegador del
   celular (mismo WiFi no hace falta, es pública).
4. En el menú del navegador → **"Instalar aplicación"** / "Agregar a inicio".

> La URL del túnel cambia cada vez que lo reinicias. El túnel y el servidor
> deben quedar corriendo en la laptop mientras usás la app en el celular.

---

## 8. Solución de problemas

| Síntoma | Causa / solución |
|---|---|
| `Port 3000 is in use` | Ya hay un server corriendo. Cerralo, o usá `scripts/free-port.ps1` (Windows). |
| El Coach responde siempre lo mismo | No hay clave de Gemini → está usando el stub. Configurá `.env.local` (paso 4) y reiniciá. |
| El micrófono del diario no anda | Usá Chrome/Edge. En el celular, el mic solo anda por HTTPS (túnel), no por `http://IP`. |
| La pantalla está vacía / sin hábitos | Faltó cargar datos: corré `npm run db:seed`. |
| Error de Prisma / cliente no encontrado | Corré `npm install` de nuevo (regenera el cliente), o `npx prisma generate`. |
| Botones no responden detrás del túnel | Ya está resuelto en `next.config.ts` (`allowedDevOrigins`). Asegurate de tener la última versión del repo. |

---

## 9. Estructura rápida

```
src/
├── app/          → rutas y páginas (Next.js App Router)
├── features/     → módulos por dominio (biome, habits, voice, agents, …)
├── lib/db.ts     → cliente de la base de datos
prisma/           → esquema y datos de la base
docs/             → documentación y reporte
scripts/          → utilidades (generar iconos, liberar puerto, probar Gemini)
```

¿Dudas? Mirá el `README.md` para el detalle técnico y la arquitectura.
