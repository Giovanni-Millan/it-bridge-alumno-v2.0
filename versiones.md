# Versiones — Bridge Alumno

Convención de numeración: `MAYOR.FUNCIÓN.CAMBIO`

- **MAYOR** (1er número): se incrementa solo en hitos grandes, a criterio manual.
- **FUNCIÓN** (2do número): se incrementa al implementar una función nueva. Al subir este número, **CAMBIO se reinicia a 0**.
- **CAMBIO** (3er número): se incrementa con cada corrección/ajuste dentro de la función actual (bugs, retoques, mejoras menores).

Cada versión se documenta aquí con lo que trae, de la más reciente a la más antigua.

**Nota:** el número de versión se sincroniza entre los 4 portales web (admin, docente, alumno, psicólogo) cuando el cambio toca a todos por igual — cada repo mantiene su propio `versiones.md`.

---

## 2.1.0 — 2026-12-10

Decoración de Navidad (temporal) en los 4 portales web.

- Nieve sutil y una serie de luces en la parte superior, también en el Login. No estorba los clics, queda debajo de los modales, no sale al imprimir y respeta "reducir movimiento" del dispositivo.
- Componente nuevo `src/components/DecoracionNavidad.jsx`, idéntico en los 4 repos y montado en `src/main.jsx`.
- **Para quitarla:** `NAVIDAD_ACTIVA = false` en ese archivo, en los 4 portales, y publicar.

## 2.0.0 — 2026-12-10

**Bridge v2.0.** Por decisión de la junta, el sistema se enfoca en Universidad (incluida Virtual) y en el módulo nuevo Preparatoria Virtual.

- **Etiqueta de modalidad virtual** en el Dashboard (Universidad Virtual o Preparatoria Virtual).
- **Historial académico**: Preparatoria Virtual tiene color propio y se muestra sin carrera.

**Para regresar a la versión anterior (v1.3.0):** quedó guardada en la rama `v1-estable` y en la etiqueta `v1.3.0`.

- Lo más rápido: en Netlify → Deploys, abrir el último deploy de v1.3.0 y pulsar "Publish deploy".
- Por código, sin reescribir historial: `git checkout master`, `git revert --no-edit v1.3.0..v2.0.0` y `git push`. Si ya hay commits posteriores a v2.0.0, revisar antes si dependen de ella.
- Regresar los 3 portales (admin, docente y alumno) juntos. La base de datos no se revierte: sus cambios son aditivos y funcionan con la v1.

## 1.3.0 — 2026-09-30

Pie de página del sistema, con la autoría, en los 4 portales web (admin, docente, alumno, psicólogo).

- Texto: "Sistema Bridge · Creado por Ing. Giovanni Millán Guevara · Todos los derechos reservados © {año}".
- Fondo morado de marca (`bg-purple-950`, el mismo tono del Navbar), aparece al final del contenido de cada página (no fijo/flotante).
- Se monta en `RutaProtegida.jsx`, justo después del `<Outlet/>` — por diseño **nunca aparece en el Login**, solo una vez que hay sesión válida y se renderizan las rutas protegidas.
- Componente nuevo `components/Footer.jsx`, igual en los 4 repos.
