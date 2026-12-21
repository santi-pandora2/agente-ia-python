# AVANCE · Módulo 9

## Etapa 2 — Conocimiento en Obsidian + chat cliente (base)

- Estado: implementada base (parcial por dependencia de etapa 1). No marcar etapas futuras como implementadas.
- Fecha: 2026-12-21.

### Archivos cambiados
- `src/vault.py` (nuevo): recuperación acotada del vault.
- `src/chat_cliente.py` (nuevo): agente cliente con 2 herramientas de conocimiento, límites y persistencia de caso.
- `src/modulo9.py`: endpoint `POST /api/cliente/chat`, `GET /api/cliente/chat/caso/<id>`; quita stub 501 de chat; estado etapa 2 = `implementada_base`.
- `src/migraciones.py`: migración v4 (tablas `casos_atencion`, `mensajes_cliente`), aditiva.
- `tests/test_vault_chat.py` (nuevo): pruebas con mocks/fixtures temporales.
- `tests/test_modulo9.py`: ajuste de expectativa de estado para etapa 2.
- `tests/test_flujo.py`: expectativa de migración a v4 (conserva chat previo).
- `docs/CONTRATOS-M9.md`: contrato de etapa 2.
- `docs/VALIDACION.md`: registro de validación.
- `docs/modulo-9/BASE.md`: preparación previa (etapa 0).

### Migración
- v3 -> v4 (transaccional, aditiva). Crea `casos_atencion` y `mensajes_cliente` + índice. No modifica datos existentes; conserva mensajes_chat.

### Reglas implementadas / probadas
- Vault solo lectura: `buscar_conocimiento` / `consultar_fragmento` restringidos a `conocimiento/la-esquina/`.
- Lista publicada cliente mantenida por operador = `manifest.json` con `audiencia=cliente`, excluyendo `Inicio.md` e `Interno/` (aunque exista en manifest). Edición de audiencia en nota no autoriza por sí sola.
- Revalida permisos por fragmento/enlace consultado; rechaza rutas fuera, `..`, absolutos, no-.md, symlinks; no ejecuta código ni visita enlaces.
- Devuelve documento, versión, fecha, encabezado, fragmento, huella SHA-256, `consultado_en`. Lee desde disco (refleja cambios guardados sin reiniciar).
- Documento ausente / no autorizado => estado explícito (`no_encontrado`/`no_autorizado`).
- Chat cliente: solo herramientas `buscar_conocimiento` y `consultar_fragmento` (sin SQL, sin archivos, sin aprobación/ejecución). Cita nota/sección/versión; distingue texto documental. Límite de pasos/herramientas/tiempo; conserva caso.
- Pregunta pública de políticas: puede responder sin identidad comercial (con modelo configurado). Historial/pedidos/datos privados: exige sesión; sin sesión responde `requiere_sesion` sin exponer datos ni llamar IA.
- Escalamiento mínimo persistente: se crea `caso_atencion` (caso_id) por conversación; motivo/estado/resumen/fechas/version.

### Contradicciones vault revisadas (sin sobrescribir)
- Se contrastaron políticas clave (cotizaciones, entregas, pedidos-pagos, historial-recompra, posventa, reembolsos, escalamiento, cuentas) entre `docs/modulo-9/modulo-9-politicas-y-datos.md` y notas del vault: IDs, versión 1.0, vigencia/actualización 2026-11-06, audiencia cliente, estado aprobado coinciden. No se detectaron contradicciones de contenido evidentes en la revisión puntual; no se regeneró ni se editó ninguna nota.

### Pruebas (automatizadas, mocks/fixtures temporales; sin API real IA)
- Comando: `uv run pytest -q` (desde `/home/mageceline/Escritorio/Modulo9`) → `74 passed in 44.56s`.
- Nuevas (`tests/test_vault_chat.py`): búsqueda/fragmento con metadatos+huella; exclusión Inicio/Interno/rutas inválidas/symlink; documento ausente; actualización guardada sin reiniciar (huella/version cambian); inyección maliciosa en documento no revela compras ajenas ni otorga permisos (solo 2 herramientas); límite de herramientas conserva caso; consulta privada sin sesión => `requiere_sesion` sin llamada IA.
- Regresión existente ajustada: migración esperada a v4; estado etapa 2 en `/api/modulo-9/estado`.

### Comprobación manual local (sin IA real)
- Servidor reiniciado solo esta copia: `http://127.0.0.1:8009` (PID 24692, log `/tmp/modulo9-8009.log`). Comprobado: `/` 200, `/mesa` 200, `/construccion` 200, `/api/modulo-9/estado` 200.
- POST `/api/cliente/chat` (origen local + X-Practica-Token) con texto "Quiero ver mi historial de compras" => HTTP 200, `estado=requiere_sesion`, `caso_id=CASO-b0e107777d5b487f`, sin datos privados. (prueba manual/local por API).
- Acceso directo: `GET /api/cliente/chat/caso/CASO-b0e107777d5b487f` => 200 caso anónimo (solo propio/anónimo). Casos con `cliente_id` devuelven 403 (control preparado; auth completa pendiente etapa 1).
- Herramienta/chat privacidad: la pregunta privada se bloqueó antes de invocar IA (mock en tests lo demuestra; en local no hay clave configurada y no se hizo llamada real).

### Resultado esperado / observado
- Esperado: responder políticas públicas con fuente del vault; bloquear datos privados sin sesión; no exponer Interno/Inicio; conservar caso ante límite/falta de evidencia. 
- Observado: coincide en pruebas automatizadas y comprobación local por API (sin IA real). Respuesta con cita real de modelo: PENDIENTE.

### IDs / evidencia
- Caso local (prueba manual API, sin IA): `CASO-b0e107777d5b487f`.
- No se generaron cotizaciones/pedidos/ventas (etapas pendientes).

### Origen de la prueba
- Automatizadas: `mock_prueba` / fixtures temporales (`tmp_path`) / monkeypatch de `src.ia.respuesta_api`.
- Manual local: llamada HTTP directa a servidor local (sin IA real).

### Pendientes
- Etapa 1: registro/login/cierre sesión real, aislamiento por `cliente_id` autenticado, protección completa de rutas heredadas para clientes; vincular casos del chat a sesión.
- UI de chat cliente en portada (actualmente API; la portada aún indica “se construye”).
- Comprobación manual real de UNA pregunta con IA/modelo (requiere configurar `backend/.env` por el usuario y confirmación explícita de prueba real; no ejecutada).
- Bandeja humana completa (etapa 11) y vista/métricas de trazas (etapa 12); ya existe persistencia mínima de caso.
- No se regeneró vault; publicar/ajustar políticas solo si el operador lo decide.
