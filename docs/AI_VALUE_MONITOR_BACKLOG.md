# AI Value Monitor — backlog de implementación

Fecha: 28/12/2026. Fuente: [dirección de producto](AI_VALUE_MONITOR.md). Estado inicial: 30 planes/11 proveedores, filtros y calculadora en la landing, diff local en Labs; sin ingesta recurrente, benchmark propio ni nuevos módulos verificados.

**Objetivo:** una herramienta pública que permita decidir qué IA usar, qué suscribir, qué API integrar y qué infraestructura evitar, y que genere análisis semanales sustentados por evidencia.

**Repositorios:** `L` = anderdata_labs (ingesta, datos, evaluación y editorial); `W` = landing_personal (experiencia pública y analítica); `N` = n8n (orquestación; definiciones versionadas en Labs). PostgreSQL es fuente de verdad histórica, export revisado es contrato de consumo de la web. Las tareas son pendientes salvo indicación expresa. P0 = primer piloto usable, P1 = producto público recurrente, P2 = medición propia y crecimiento. No son fechas comprometidas. Dependencias indican requisitos de finalización, no impiden diseño paralelo.

## Hito M0 — fundamentos y piloto de datos (P0)

| ID | Tarea | Repo | Depende de | Aceptación |
|---|---|---|---|---|
| AVM-01 | Auditar catálogo, scripts refresh, CI y workflows existentes; inventariar fuentes, contratos y estado real | L/N/W | — | Inventario con rutas/IDs y estado verificado; brechas y plan de migración, sin duplicar flujos |
| AVM-02 | Definir schema v2 compartido: proveedor, producto, plan, modelo/version, endpoint, canal, entitlement, capacidad, cuota, tarifa, evidencia, observación y snapshot | L | 01 | JSON Schema versionado, IDs estables, ejemplos válidos de chat, API y multimedia; null explícito |
| AVM-03 | Diseñar y migrar esquema PostgreSQL histórico, índices, claves y restricciones | L | 02 | Migración reversible o restaurable probada sobre BD de prueba; vigencia, fuentes y snapshots; no sobrescribe históricos |
| AVM-04 | Normalizar cuotas, gratuidad y costes | L | 02 | Distingue recurrente/ensayo/incluido/pago/desconocido, ventanas RPM/RPD/TPM, scope y saldos compartidos, unidades y monedas; no confunde contexto con cuota |
| AVM-05 | Taxonomía de capacidades y modos de gestión | L | 02 | Incluye RAG, agentes, MCP, conectores, ejecución, research, automatización, batch y modalidades; superficie, plan/region, requisitos, restricciones y estado |
| AVM-06 | Registro de fuentes y licencia por campo | L | 02 | URL, tipo, frecuencia, parser, fecha, vigencia, permisos de redistribución, prioridad; evidencia oficial o desconocido |
| AVM-07 | Migrar el catálogo inicial a v2 y reconciliar Labs/landing | L/W | 02,04,05,06 | Mantener 30 planes/11 proveedores sin inventar campos; discrepancias documentadas; export determinista validado |
| AVM-08 | Implementar persistencia e importación inicial idempotente | L | 03,07 | Dos cargas idénticas no duplican registros; historial no se pierde; fixture reproducible |
| AVM-09 | Normalizar precio ES/EUR, impuestos y facturación | L | 04,06 | Precio local verificado o referencia explícita; separa equivalente anual, mensual cancelable, promociones e IVA; conversión fechada si procede |

## Hito M1 — ingesta inicial API, Free Tier y capacidades (P0)

| ID | Tarea | Repo | Depende de | Aceptación |
|---|---|---|---|---|
| AVM-10 | Adaptador OpenAI (planes, Codex, API, herramientas y capacidades) | L | 04,05,06,08 | Cuotas/rangos, herramientas y tarifas con evidencia por superficie; no confundir suscripción/API |
| AVM-11 | Adaptador Google Gemini | L | 04,05,06,08 | Planes, API, free tiers, límites, capacidades RAG y herramientas; distingue AI Studio y producto de consumo |
| AVM-12 | Adaptador Anthropic | L | 04,05,06,08 | Planes, ventanas de cuota, modelos, API y herramientas con costes/verificación |
| AVM-13 | Adaptador OpenRouter | L | 04,06,08 | Ingesta catálogo documentado, modelo/distribuidor, precios y límites free; pruebas paginación/duplicados/retirada |
| AVM-14 | Adaptador Groq | L | 04,06,08 | Modelos y cuota por tier/ventana; distingue límite público de cuenta |
| AVM-15 | Revisar y consolidar las fichas de 11 proveedores actuales | L | 07,09,10–14 | Revisar cuotas, API, capabilities y fuentes; datos antiguos marcados; no sumar créditos incompatibles |
| AVM-16 | Motor de diff v2 y alertas de cambios de campo | L | 08,10–14 | Detecta altas/bajas candidatas, precios/cuotas/capacidades y versiones; ruido de formato/fecha no genera alerta |
| AVM-17 | Flujo n8n de ingesta incremental y control de errores | N/L | 06,10–16 | Workflows exportados en repo, ejecución manual de prueba, recuento y trazabilidad; reintentos acotados, sin activar producción |
| AVM-18 | Flujo n8n de revisión y publicación de snapshot | N/L | 16,17 | Lote de cambios con evidencia, aprobación de revisión exacta, export versionado y PR de landing; rechazo no publica |
| AVM-19 | Validación de integridad, frescura y métricas de cobertura | L | 08,16 | Informe por fuente/proveedor/campo; fallo conserva último dato y fecha; bloquea inválidos y permite rollback |

## Hito M2 — piloto web interactivo (P0)

| ID | Tarea | Repo | Depende de | Aceptación |
|---|---|---|---|---|
| AVM-20 | Corregir filtros y contador de la vista actual | W | 01 | Filtros solo afectan a planes; tarifas API/consumo no desaparecen; contador exacto y test funcional |
| AVM-21 | Dividir UI en componentes reutilizables y consumir export v2 | W | 07,20 | Build funciona sin backend online; un único origen de datos, estados vacío/error/desconocido |
| AVM-22 | AI Explorer: buscador multifiltro y tarjetas/fichas | W | 21 | Buscar proveedor/producto/capacidad/modalidad/superficie; resultados ordenables; fuentes y fecha visibles; móvil usable |
| AVM-23 | Comparador lateral de 2–4 opciones | W | 21,22 | Selección y eliminación, equivalencias solo por unidad/periodo, precio y API separados; diferencias resaltadas |
| AVM-24 | API & Free Tier Explorer | W | 13,14,21 | Filtros gratuidad, tipo, modelo, modalidad, cuota y tarjeta si consta; condiciones, tarifa, endpoint y documentación; desconocido nunca pasa como gratis |
| AVM-25 | Capability Map interactivo | W | 05,10–12,21 | Matriz por proveedor/plan/superficie: disponible/restringida/preview/desconocida/retirada; detalle de gestión, coste y componentes que sustituye |
| AVM-26 | Estado de cobertura y evidencia en todas las vistas | W | 19,21 | Recuentos de cobertura transparentes, fecha/URL por dato, distinción documentado/estimado/medido; sin puntuación vacía interpretada como cero |
| AVM-27 | Pruebas y revisión piloto responsive | W/L | 18–26 | CI, tests schema/import/export, filtros, selección, accesibilidad y móvil; snapshot prueba reproduce contenido; noindex mientras draft |

**Salida M2:** catálogo v2 + cinco primeras fichas API/free/capacidades (OpenAI, Google, Anthropic, OpenRouter, Groq), Explorer, comparador, API y Capability Map utilizables en entorno de prueba, flujo reproducible y evidencia. No exige resultados de calidad aún.

## Hito M3 — producto público recurrente (P1)

| ID | Tarea | Repo | Depende de | Aceptación |
|---|---|---|---|---|
| AVM-28 | Ampliar catálogo developer y APIs | L | 17,19 | Evaluar Hugging Face, Together, Fireworks, Mistral, DeepSeek, MiniMax, Cloudflare Workers AI, Replicate, Jina, Cohere y Voyage; registro por proveedor, fuente y estado |
| AVM-29 | Ampliar catálogo creativo y herramientas especializadas | L | 17,19 | Evaluar ElevenLabs, Dreamina, Runway, fal, Recraft, Roboflow, Cursor, Perplexity, Proton y watchlist; objetivo conjunto 30–40 proveedores/100 planes con evidencia, no relleno |
| AVM-30 | Incorporar benchmarks externos autorizados | L | 06,19 | Revisar licencia/API de Artificial Analysis, Terminal-Bench y Arena; respetar versiones, modelo/endpoint/agent y atribución; no convertirlos en medición de suscripción |
| AVM-31 | Usage Benchmark por categoría | W/L | 26,30 | Gráficos calidad/coste/latencia con muestra y versión; rankings solo por cohortes compatibles; valores desconocidos no imputados |
| AVM-32 | Calculadora de workloads y coste efectivo | L/W | 04,09,24 | Escenarios texto/audio/imagen/RAG/agentes, desglose de tokens, llamadas, herramientas y almacenamiento; capacidad restringida por límites simultáneos; hipótesis visibles |
| AVM-33 | Stack Builder con restricciones | L/W | 23,25,32 | Presupuesto, tareas, volumen, región, privacidad y nivel técnico; combinación explicada, cobertura, huecos, alternativas y cuotas compartidas |
| AVM-34 | Market Tracker e histórico visual | W/L | 16,18,26 | Series de precios/límites, altas/bajas confirmadas, modelos/capacidades; fecha efectiva vs fecha de detección; filtros y enlace compartible |
| AVM-35 | Fichas públicas y SEO | W | 22,26,34 | URLs estables, metadatos OG, canonical y sitemap solo para fichas completas; noindex en borradores; enlaces internos |
| AVM-36 | Analítica Umami y objetivos de audiencia | W | 22–25,33,35 | Eventos comparación, uso de calculadora/stack, clic fuentes, entradas LinkedIn y retornos; no enviar inputs privados |
| AVM-37 | Motor editorial semanal de cambios y análisis de herramienta | L/N | 18,19,26 | Genera borrador de informe semanal y al menos una ficha de análisis basada en snapshot/artefactos; fuente/fecha/limitaciones; sin publicación automática |
| AVM-38 | Aprobación editorial y enlace a recurso público | L/N/W | 35,37 | Reusa revisión por Telegram si encaja, decisión por versión exacta, enlace trazado y borrador LinkedIn; deduplicación, ningún envío sin aprobación |
| AVM-39 | Publicación piloto y operación recurrente | L/N/W | 27,31–38 | Revisión de fuentes/licencias, seguridad, coste, monitoreo y restauración; aprobar merge, deploy e ingestas; alertas solo por incidencia/cambio relevante |

**Salida M3:** producto interactivo público con catálogo, precios y API, cambios, comparación de capacidades y análisis semanal, con supervisión. Si una licencia externa bloquea AVM-30, mantener esa fuente enlazada sin redistribución y no publicar ranking sin evidencia.

## Hito M4 — medición propia y diferenciación (P2)

| ID | Tarea | Repo | Depende de | Aceptación |
|---|---|---|---|---|
| AVM-40 | Protocolo benchmark reproducible y runner con presupuesto | L | 03,19 | Suites versionadas, datos públicos/sintéticos, medición de coste/latencia/retrabajo/éxito, reserva previa, sin llamada de pago sin presupuesto |
| AVM-41 | Piloto programación y datos | L | 40 | Tareas Python/SQL/CSV verificables, repeticiones y muestra; resultados por modelo/agente/superficie sin mezclar canales |
| AVM-42 | Piloto RAG gestionado vs pgvector | L | 40 | Corpus idéntico, 100/1.000 documentos de tamaño definido, citas, recuperación, índice/almacenamiento/consultas, tiempo de montaje y coste |
| AVM-43 | Piloto agente gestionado vs desarrollo propio | L | 40 | Flujo controlado CSV/SQL/informe, acciones verificables, permisos y coste extremo a extremo, tiempo de implementación y mantenimiento |
| AVM-44 | Pilotos multimedia y modelos locales | L | 40 | STT WER, TTS, imagen/vídeo bajo parámetros fijos; local con hardware/energía; activos reutilizables autorizados |
| AVM-45 | Observación de capacidad real de suscripciones | L | 40 | Registro voluntario/manual de cuotas y tareas durante uso normal, ventanas y modelo; no automatizar interfaces privadas ni eludir límites; rangos y muestra visibles |
| AVM-46 | Integrar resultados propios en web y editorial | L/W/N | 31,37,41–45 | Etiqueta origen y metodología, artefactos reproducibles; comparaciones por categoría con muestra suficiente, transparencia y difusión revisada |
| AVM-47 | Aportaciones comunitarias y colaboración con proveedores | L/W | 39,45 | Formulario voluntario, consentimiento, mínimos datos agregados, validación y moderación, sin prompts ni claves; definir política de independencia |
| AVM-48 | Evaluar impacto y oportunidades | L/W | 36,38,39 | Revisar visitas recurrentes, interacciones, referidos y coste de operación; proponer experimentos de audiencia y colaboraciones con criterios medibles |

## Ejecución y gestión

- Avanzar por hitos, con PRs pequeños relacionados por IDs; Labs lidera contratos/ingesta y landing lidera UX. AVM-20 se puede ejecutar inmediatamente en paralelo con AVM-02. Verificar workflows antes de crear duplicados.
- Secuencia crítica inicial: AVM-01 → 02 → 04/05/06 → 07/08 → 10–14 → 16/17/18 → 27. En paralelo, AVM-20 → 21 → 22–26.
- Revisar cobertura a cada entrega: proveedor, plan, API, cuota, capacidad, evidencia, frescura, benchmark. Priorizar datos útiles sobre número de entradas.
- Cada tarea termina con evidencia (PR/commit, test, snapshot o captura de prueba) y estado: pendiente / en curso / bloqueada / en revisión / completada. Cambios de alcance y permisos explícitos quedan documentados.
- GitHub PR #11 sigue borrador: este backlog organiza trabajo, no afirma que se haya implementado ni autoriza gastos, despliegues o publicaciones.
