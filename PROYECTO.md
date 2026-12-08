# PROYECTO · Neón Cazador

> Ficha de memoria del proyecto. **Léela antes de tocar nada** y actualízala tras cada cambio.

- **Fecha de inicio:** 06/12/2026
- **Tipo:** juego web (shooter espacial vertical)
- **Tecnología:** HTML + CSS + JS puro, canvas 2D, sin dependencias
- **Estado:** jugable y empaquetado · **pendiente de verificación en navegador real**

---

## 1. Objetivo

Juego arcade de naves para móvil: oleadas de enemigos, jefes cada 5 oleadas,
power-ups, puntuación y récord local. Debe funcionar sin conexión y en un solo archivo.

## 2. Rutas

| Uso | Ruta |
| --- | --- |
| Desarrollo (privada de la app) | `/data/user/0/com.oc.ide/files/juego/` |
| Distribución visible en Android | `/storage/emulated/0/Documents/OpenCode/NeonCazador/` |
| Equivalente en el gestor de archivos | `/sdcard/Documents/OpenCode/NeonCazador/` |
| URL de ejecución | `http://127.0.0.1:8080/` (requiere servidor local) |

> La carpeta privada **no** es accesible desde Chrome ni desde el gestor de archivos.

## 3. Archivos

| Archivo | Función |
| --- | --- |
| `index.html` | Juego completo (≈1342 líneas, todo embebido) |
| `prueba.html` | Diagnóstico mínimo: tarjeta verde + canvas |
| `manifest.webmanifest` | Metadatos PWA (`display: fullscreen`) |
| `sw.js` | Service Worker, caché offline `neon-cazador-v1` |
| `icon.svg` / `icon-maskable.svg` | Iconos normal y adaptativo |
| `README.md` | Instrucciones de uso e instalación |
| `PROYECTO.md` | Este archivo |
| `start.sh` | Lanzador (solo en el workspace) |
| `_escritura_ok.txt` | Prueba de permisos (borrable) |

## 4. Cómo ejecutar (Android)

**Nunca** abrir `index.html` tocándolo: Chrome recibe un `content://`/`file://` sin
permiso de lectura (scoped storage) y muestra una **pantalla en blanco sin barra**.

```bash
cd /storage/emulated/0/Documents/OpenCode/NeonCazador
nohup python3 -m http.server 8080 --bind 127.0.0.1 >/dev/null 2>&1 &
am start -a android.intent.action.VIEW -d "http://127.0.0.1:8080/"
```

- `xdg-open http://127.0.0.1:8080/` también funciona en este entorno.
- Instalación PWA: Chrome → ⋮ → **Instalar aplicación** (solo con http/https).

## 5. Mecánicas

- Disparo automático; arrastre táctil para mover; teclado opcional (flechas/WASD).
- 3 vidas (máx. 4), escudo (máx. 2), disparo triple temporal (máx. 16 s).
- Enemigos: `grunt` (zigzag), `diver` (kamikaze), `tank` (hexágono, abanico), `boss` (3 patrones).
- Jefe cada 5 oleadas; vida `55 + 10·oleada`.
- Power-ups: `gun` (×3), `shield` (◇), `life` (+1). Sueltan tanques y jefes.
- Puntuación: 100 / 150 / 320 / 2500 + 50 por power-up. Récord en `localStorage`.
- Al recibir daño: 2 s de invulnerabilidad y se limpian las balas enemigas.

## 6. Decisiones técnicas

- Canvas 2D con `devicePixelRatio` limitado a 2 y delta de tiempo máximo 50 ms.
- Partículas con `globalCompositeOperation = 'lighter'` y sprites de brillo pre-renderizados.
- Audio 100 % sintetizado con Web Audio (osciladores + ruido); silencio persistente.
- `store` envuelve `localStorage` en try/catch (modo privado, `file://`).
- Banner `#fatal` captura `error` y `unhandledrejection` y lo muestra en pantalla.
- PWA activa el Service Worker solo si el protocolo es HTTP(S).
- Vibración opcional con `navigator.vibrate` (daño, escudo, jefe).

## 7. Problemas conocidos

1. **Shell caído en toda la app**: toda llamada devuelve `read ECONNRESET`
   (confirmado en la sesión principal, en un subagente y en una automatización
   con acción `shell`). Sin terminal no se puede lanzar el servidor local.
   Solución: forzar detención de OpenCode y reabrir la app.
2. `file://` en Chrome Android = pantalla blanca (limitación de Android, no del código).
3. PWA no instalable desde `file://`.
4. Iconos solo en SVG; conviene añadir PNG 192 y 512 para máxima compatibilidad.
5. Sin verificación en navegador: no se ha podido comprobar consola, FPS ni táctil.

## 8. Pendientes / próximos pasos

1. Abrir en Chrome vía `http://127.0.0.1:8080/` y revisar consola y rendimiento.
2. Verificar la captura de errores (`#fatal`): si aparece, corregir con el mensaje y línea.
3. Ajustar dificultad (cadencia, vida de jefes, velocidad de balas) tras probar.
4. Añadir iconos PNG 192/512 en el manifest.
5. Mejoras opcionales: fondos por oleada, ranking local, logros, modo landscape pulido.

## 9. Bitácora

| Fecha | Cambio |
| --- | --- |
| 06/12/2026 | Creación del juego single-file: oleadas, 4 enemigos, jefes, power-ups, audio, HUD, partículas. |
| 06/12/2026 | Empaquetado PWA: `manifest.webmanifest`, `sw.js`, iconos SVG, `README.md`, `start.sh`. |
| 06/12/2026 | Copia a almacenamiento compartido y `prueba.html` de diagnóstico. |
| 06/12/2026 | Banner `#fatal`, vibración, primer fotograma inmediato; workspace y copia sincronizados. |
| 06/12/2026 | Norma de memoria de proyectos en `AGENTS.md` y creación de esta ficha. |
