# BASE de preparación · Módulo 9

- Fecha de preparación: 2026-12-21 (local)
- Ruta absoluta de trabajo: `/home/mageceline/Escritorio/Modulo9`
- Sistema: Linux mageceline-IdeaPad-3-15IML05 6.14.0-37-generic #37~24.04.1-Ubuntu SMP PREEMPT_DYNAMIC Thu Nov 20 10:25:38 UTC 2 x86_64 GNU/Linux
- Terminal/shell: bash (`SHELL=/bin/bash`, `TERM=xterm-256color`)

## Origen y Git

- Repositorio clonado: `https://github.com/MrsWiver/Modulo9.git` (clonado en carpeta nueva `Modulo9`; no se clonó módulo 8 ni se reemplazaron sus archivos).
- Commit actual de Modulo9 (HEAD): `be3f5ce` (`clase actualizada`, rama `taller-modulo-9` creada desde `main`; sin cambios previos locales).
- Procedencia heredada (BASE.json, no checkout): `096d8fe37259a4c5d363c6eb666dc2976e6d0bc9` (comercial-la-esquina-modulo-8).
- Estado Git al preparar: árbol limpio antes de crear `docs/modulo-9/BASE.md`.

## Versiones / herramientas

- Git: `git version 2.43.0`
- uv: `uv 0.14.0` (ya instalado; no se requirió intervención de sistema)
- Python (instalado por uv): `cpython-3.11.18-linux-x86_64-gnu` (`uv python install 3.11`)
- Entorno: `uv sync --locked --python 3.11` (dependencias instaladas desde lock, sin cambios manuales)

## Preparación de datos / verificación (sin API real)

Comandos ejecutados (desde `/home/mageceline/Escritorio/Modulo9`):
- `uv python install 3.11`
- `uv sync --locked --python 3.11`
- `uv run python -m scripts.iniciar_datos` (conserva práctica existente)
- `uv run python -m scripts.verificar_base`
- `uv run pytest -q`

Resultados reales:
- `scripts.iniciar_datos`: `Lista: datos/practica/negocio.sqlite3` (conservó estado existente).
- `scripts.verificar_base`: `Módulo 9: integridad correcta, datos conservados y rutas disponibles.` Conteos: `{"productos": 1250, "proveedores": 75, "inventario": 827, "ventas": 8}`. `Doce soportes autorizados verificados. Sin llamadas a IA.`
- `uv run pytest -q`: `65 passed in 11.75s` (sin API real).

## Arranque (servidor local)

- Puerto 8009 verificado libre antes de arrancar (`ss -ltnp | grep ':8009'` sin ocupación).
- Comando usado (proceso persistente, solo localhost): `cd /home/mageceline/Escritorio/Modulo9 && setsid uv run python -m src.app > /tmp/modulo9-8009.log 2>&1 < /dev/null &`
- URL activa: `http://127.0.0.1:8009`
- PID observado al arrancar: `22336` (python -m src.app). Log: `/tmp/modulo9-8009.log`.
- Comprobación HTTP: `/`=200, `/mesa`=200, `/construccion`=200, `/api/modulo-9/estado`=200.
- Detener (esta instancia): `kill 22336` (verificar con `ss -ltnp | grep ':8009'`). Si el puerto 8009 estuviera ocupado por otro proceso, no cerrarlo: identificar causa y usar `uv run flask --app src.app:crear_app run --host 127.0.0.1 --port 8010`.
- Mantener una sola instancia por carpeta de datos.

## Estado observado (implementado / pendiente)

Implementado en esta base (según `/api/modulo-9/estado` y contratos heredados):
- Portada con catálogo real (`/`), mesa operativa heredada (`/mesa`), ruta de construcción (`/construccion`), estado módulo 9 (`/api/modulo-9/estado`), descarga de materiales desde lista fija.
- API/funciones heredadas de módulo 8 para operador local (resumen, productos, ventas, archivos, chat determinista, agente/ocr configurables por env, registros/propuestas/ejecución heredada) según `docs/CONTRATOS.md`. Sin autenticación multiusuario.
- `autenticacion_clientes=false`, `chat_cliente_con_vault=false`.

Pendiente (devuelve `501 capacidad_pendiente` en rutas nuevas de módulo 9; no escribe datos ni invoca IA):
- `/api/cliente/registro`, `/api/cliente/sesion`, `/api/cliente/salir` (etapa 1)
- `/api/cliente/chat` (etapa 2)
- `/api/cliente/disponibilidad/<codigo>` (etapa 3)
- `/api/cliente/cotizaciones` (etapa 4)
- `/api/cliente/pedidos` (etapa 5)
- `/api/cliente/pedidos/<ident>/soporte` (etapa 6)
- `/api/cliente/pedidos/<ident>/envio` (etapa 7)
- `/api/cliente/historial`, `/api/cliente/recompras` (etapa 8)
- `/api/cliente/reclamaciones`, `/api/cliente/devoluciones` (etapa 9)
- `/api/cliente/reembolsos` (etapa 10)
- `/api/cliente/escalamientos`, `/api/operador/casos` (etapa 11)
- `/api/operador/trazas/<ident>` (etapa 12)

Comprobación de stub: POST `/api/cliente/registro` sin token local => `403` (protección heredada); con `X-Practica-Token` válido + `Origin` local => `501` con `{"codigo":"capacidad_pendiente","capacidad":"registro","etapa":1,"implementado":false}`.

## Restricciones respetadas

- No se leyó ni configuró `backend/.env`; no se copiaron secretos/bases de otra clase.
- No se hicieron llamadas pagadas/IA reales; no se procesaron soportes en masa.
- No se hizo checkout al commit heredado de módulo 8; no se modificó módulo 8.
- No se publicaron/desplegaron cambios.
