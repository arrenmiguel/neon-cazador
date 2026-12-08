# Neón Cazador — cómo abrir

**Forma rápida:** abre `index.html` con Chrome desde el gestor de archivos
(o toca este enlace: file:///storage/emulated/0/Documents/OpenCode/NeonCazador/index.html).

Funciona sin servidor y sin conexión. Si algo falla, el juego muestra un aviso
rojo abajo con el error exacto.

## Instalar como aplicación (opcional)

Requiere servir la carpeta por HTTP:

```bash
cd /storage/emulated/0/Documents/OpenCode/NeonCazador
python3 -m http.server 8080
```

Abre http://127.0.0.1:8080/ y usa **Chrome → ⋮ → Instalar aplicación**.
Así se abre a pantalla completa y queda disponible sin conexión.

## Controles

- Arrastra el dedo para mover la nave (disparo automático).
- Botones arriba a la derecha: sonido y pausa.
- Teclado: flechas/WASD, `P` pausa, `M` sonido.

## Contenido

- `index.html` — el juego completo (canvas, sin dependencias)
- `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-maskable.svg` — app instalable
