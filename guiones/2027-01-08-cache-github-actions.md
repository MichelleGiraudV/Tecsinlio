# Reel 15 · Cache en GitHub Actions (hecho: r15, voz Marta · Inworld)

Fecha: vie 8 ene 2027 19:00 · Duración objetivo: 35-45 s · Tag: CI/CD · Sigue a R09 (GitHub Actions) y C07.

## Escena 1 · Hook
- **Título en pantalla:** Otra vez npm install… 😩
- **Visual:** Barra de progreso "Descargando dependencias" que se repite en 3 pushes seguidos.
- **Voz:** "Cada vez que haces push, tu pipeline vuelve a descargar todas las dependencias desde cero. ¿No hay una forma más rápida?"

## Escena 2 · Metáfora
- **Título en pantalla:** La despensa 🥫
- **Visual:** 🛒 Súper (internet, lejos) vs 🥫 Despensa (caché, al lado).
- **Voz:** "Sí: la caché. Es como la despensa: si ya compraste los ingredientes, no vuelves al súper."

## Escena 3 · La etiqueta
- **Título en pantalla:** La etiqueta = tu lockfile
- **Visual:** package-lock.json → hash → etiqueta `npm-Linux-a3f9…`.
- **Voz:** "GitHub guarda las dependencias con una etiqueta, que sale de tu archivo package-lock punto json."

## Escena 4 · Hit o miss
- **Título en pantalla:** ¿Ha cambiado?
- **Visual:** No → ✅ cache hit (despensa) · Sí → 🔄 cache miss (súper + guarda nueva).
- **Voz:** "Si ese archivo no ha cambiado, las saca de la caché en vez de bajarlas de internet. Si cambia, crea una caché nueva."

## Escena 5 · Cómo
- **Título en pantalla:** 1 línea de YAML
- **Visual:** `uses: actions/setup-node@v6` / `with:` / `node-version: 24` / `cache: 'npm'` (resaltada).
- **Voz:** "Con Node es muy fácil: en el paso setup-node añades cache, dos puntos, npm. Y listo."

## Escena 6 · Cierre
- **Tarjetas:** 🥫 Caché = despensa · 🏷️ Etiqueta = lockfile · ✅ Hit = rápido · ⚙️ cache: 'npm'
- **Voz:** "No repitas el trabajo: guárdalo para la próxima vez. Guárdalo y sígueme para más tec sin lío."

---
Notas técnicas (verificado 3 dic 2026): setup-node con `cache: 'npm'` guarda la caché global de npm (~/.npm), con clave basada en el hash del lockfile (package-lock.json); `npm ci` sigue ejecutándose pero no descarga los paquetes de internet. Las versiones recientes de setup-node también cachean solas si package.json tiene el campo packageManager (se desactiva con package-manager-cache: false). Alternativa genérica: actions/cache con `key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}`. Las cifras de tiempo del vídeo son ilustrativas.

Caption sugerido:
Tu pipeline no tiene por qué descargarlo todo cada vez ⚡

La caché en GitHub Actions es tu despensa:
🏷️ La etiqueta sale de package-lock.json
✅ Si no cambia → usa la caché
⚙️ En Node: cache: 'npm' en setup-node

💾 Guárdalo
💬 ¿Cuánto tarda tu pipeline ahora mismo?

#tecsinlio #programacion #aprendeaprogramar #ingenieriadesoftware #tecnologia #githubactions #cicd #devops #nodejs
