<p align="center"><picture><source media="(max-width: 767px) and (prefers-color-scheme: light)" srcset="docs/banner-light-mobile.svg"><source media="(max-width: 767px)" srcset="docs/banner-dark-mobile.svg"><source media="(prefers-color-scheme: light)" srcset="docs/banner-light.svg"><img src="docs/banner-dark.svg" width="100%" alt="Mis Tareas Pwa: Lista de tareas instalable que sigue funcionando sin internet."></picture></p>

Taller sobre **service workers**: una aplicación web progresiva, sin frameworks, que guarda sus archivos en caché, avisa cuando hay una versión nueva y puede mostrar notificaciones push.

**[Abrir la demo](https://gerson896.github.io/Gerson896-pwa-sw-GMMM/)**

<p align="center"><img src="docs/captura.png" width="85%" alt="Pantalla principal de Mis Tareas PWA"></p>

## Qué hace

- **Funciona sin conexión:** la interfaz y los datos salen de la caché cuando no hay red.
- **Se instala** como una aplicación gracias a `manifest.webmanifest`.
- **Avisa de las actualizaciones:** muestra un botón para activar la versión nueva sin perder el control de la página.
- **Indica el estado de la red** en la cabecera.
- **Recibe eventos push** y los muestra como notificación.

## Estrategias de caché

El service worker decide cómo responder según lo que se pide:

```mermaid
flowchart TD
    A[Petición GET del mismo origen] --> B{¿Qué se pide?}
    B -->|Una página| C[Network first]
    B -->|data/tareas.json| D[Stale while revalidate]
    B -->|CSS, JS, iconos| E[Cache first]
    C --> C1{¿Hay red?}
    C1 -->|Sí| C2[Responde la red y actualiza la caché]
    C1 -->|No| C3[Página en caché u offline.html]
    D --> D1[Responde la caché al instante]
    D1 --> D2[Actualiza los datos en segundo plano]
    E --> E1{¿Está en caché?}
    E1 -->|Sí| E2[Responde la caché]
    E1 -->|No| E3[Pide a la red y guarda la copia]
```

| Recurso | Estrategia | Por qué |
|---|---|---|
| Páginas | Network first | Prioriza el contenido más reciente |
| `data/tareas.json` | Stale while revalidate | Carga rápido y se actualiza para la próxima visita |
| CSS, JS e iconos | Cache first | Cambian poco |

## Cómo se actualiza

```mermaid
sequenceDiagram
    actor U as Usuario
    participant P as Página
    participant N as Service worker nuevo
    P->>N: Detecta una versión nueva e instala
    N-->>P: Estado installed
    P->>U: Muestra "Nueva versión disponible"
    U->>P: Pulsa Actualizar
    P->>N: SKIP_WAITING
    N->>N: Se activa y borra las cachés anteriores
    N-->>P: controllerchange
    P->>P: Recarga la página
```

## Ejecutarlo en local

Los service workers necesitan `localhost` o HTTPS; no funcionan abriendo el archivo directamente.

```bash
git clone https://github.com/Gerson896/Gerson896-pwa-sw-GMMM.git
cd Gerson896-pwa-sw-GMMM
python -m http.server 8000
```

Abre `http://localhost:8000`. Para probar el modo sin conexión, usa **DevTools → Application → Service Workers → Offline**.

## Estructura

```text
├── index.html             Interfaz
├── app.js                 Carga de tareas, estado de red y actualizaciones
├── sw.js                  Service worker: caché, versiones y push
├── offline.html           Página de respaldo sin conexión
├── manifest.webmanifest   Datos de instalación
├── data/tareas.json       Tareas de ejemplo
├── styles.css
└── icons/
```

Las tareas son de solo lectura: se editan en `data/tareas.json`. Al publicar cambios, sube también `VERSION` en `sw.js` para renovar la caché.

---

<p align="center"><a href="https://github.com/Gerson896">Gerson Chamorro</a> · <a href="https://gerson-chamorro-portfolio.web.app/">Portafolio</a></p>
