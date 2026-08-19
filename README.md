
## MTC Examen Pro — entrega

Esta aplicación es un frontend React estático con 954 preguntas oficiales organizadas por licencia. El progreso se guarda localmente en el navegador mediante `localStorage`; no requiere backend ni base de datos.

### Ejecutar localmente

```bash
pnpm install
pnpm dev
```

### Verificar y compilar

```bash
pnpm check
pnpm build
```

El build genera los archivos estáticos en `dist/public`. En Cloudflare Pages configura el comando de build `pnpm run build:pages` y el directorio de salida `dist/public`. Si publicas desde la terminal, usa `pnpm run deploy:pages` o `pnpm exec wrangler pages deploy dist/public --project-name simelacromtc`. No uses `wrangler deploy` para el flujo de Pages si no quieres desplegar como Worker de assets. Antes de publicar, completa los datos legales del titular, sustituye el dominio del sitemap y configura tu Publisher ID de AdSense/CMP.

### Nota sobre el contenido

Las preguntas provienen de los balotarios oficiales proporcionados para este proyecto. Las explicaciones añadidas para preguntas que no traían explicación en el PDF muestran la alternativa oficial correcta; conviene revisarlas con el reglamento vigente antes de publicar.
