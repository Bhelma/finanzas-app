# Mis recibos

Controla recibos fijos y periódicos, nómina y ahorro mensual/anual.

## Dos repositorios

| Repo | Visibilidad | Contenido |
|---|---|---|
| `finanzas-app` | Público | Solo `index.html` y este `README.md` (sin datos) |
| `finanzas-datos` | **Privado** | `data/data.json` (tus recibos, nómina y pagos) |

## Puesta en marcha

1. Crea `finanzas-app` (público) y sube `index.html` y `README.md`. Activa GitHub Pages (Settings → Pages → rama `main`, carpeta `/root`).
2. Crea `finanzas-datos` (privado) y sube la carpeta `datos/data/data.json` de este paquete, de modo que quede en `data/data.json`. Ya lleva tus recibos cargados.
3. Crea un token en GitHub: Settings → Developer settings → Fine-grained tokens, **solo para `finanzas-datos`**, permiso **Contents: Read and write**.
4. Abre la web → Ajustes → repositorio `tuusuario/finanzas-datos`, el token y `data/data.json` → Guardar.

## Dónde viven los datos

- La fuente de verdad es el repo privado: cada cambio se guarda allí al momento.
- El navegador solo conserva una copia temporal. Si borras la caché, vuelves a poner el repo y el token en Ajustes y recuperas todo.
- Si un guardado falla (sin conexión, token caducado), la app lo indica y reintenta en la siguiente apertura; el navegador avisa si cierras con cambios sin subir.
- El token solo está en tu navegador; nunca se sube a ningún repo.
