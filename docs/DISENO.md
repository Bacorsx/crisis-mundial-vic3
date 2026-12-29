# Mod de crisis para Victoria 3 1.15 — diseño corregido

Un solo mod, **todo el código propio**, sin requisitos que puedan bloquearse.
Mecánicas *inspiradas* en el género de Plague Inc. / Rebel Inc. / After Inc. / Frostpunk (pandemia, insurgencia, reconstrucción, supervivencia en el frío), sin usar nombres, textos, personajes ni arte de esos juegos.

---

## 0. Correcciones a la conversación pegada

| Lo que dijo la otra IA | Lo que es verdad (comprobado) |
|---|---|
| Victoria Undead y nuestros dos mods están «eliminados por violar las normas» | **Falso.** Ese texto está en *todas* las páginas del Workshop como plantilla oculta (`display:none`); también aparece en la de Tech & Res. Las tres páginas cargan normalmente: Victoria Undead tiene 6714 suscriptores. Si en alguna región no se ve, es un bloqueo regional de Steam, no una eliminación. |
| Existe `common/diseases/` y `mortality_rate` | **No existen en Victoria 3.** (Son de otro juego.) |
| `local_autonomy`, `local_tax_modifier` | **No existen en Victoria 3.** Se usan modificadores de estado reales (p. ej. `state_tax_collection_mult`, `state_mortality_mult`, rendimiento de edificios). |
| Cambiar *defines* de guerra civil desde `scripted_effects` | **No se puede**: los defines son fijos. Se usan movimientos políticos, radicales y eventos. |
| Usar `any_neighbor_state` | El nombre real es `any_neighbouring_state` / `every_neighbouring_state` (británico). |
| Hacer bienes «no comerciables» | No hay un interruptor por estado/país. Se simula con modificadores de comercio, bloqueos y rendimiento. |
| Bajar a mano puntos de investigación | No hay «gasto de investigación»; se usa coste en dinero, autoridad, influencia o tiempo. |
| Usar mirrors (Skymods, DLCfun, top-mods) | **No.** Copiar o redistribuir el mod de otro autor no cumple las normas. Referencia permitida: el **juego base** (que ya trae epidemias) y lo aprendido arreglando Victoria Undead. |

Ganchos que **sí** existen en 1.15 (verificados en los archivos del juego):
`on_monthly_pulse_state`, `every_neighbouring_state`, `is_coastal`, `kill_population`, `set_state_type`, `add_modifier` con duración, `add_radicals`, `turmoil`, `devastation`, condiciones de cosecha (`harvest_condition_types`), *journal entries* con `outcomes`, `scripted_buttons`, `scripted_progress_bars`.

**Referencias legítimas del propio juego** (sin dependencias de terceros):
- `events/cholera*` + `on_actions/00_on_actions_yearly.txt` → brotes anuales.
- `common/decisions/spanish_flu_decisions.txt` → respuesta a pandemia.
- `common/journal_entries/01_silkworm_diseases.txt` → epidemia que se propaga por el mapa.
- `common/journal_entries/04_indian_famines.txt` + sus `scripted_buttons` → hambruna con «control de epidemias».

---

## 1. Principios

1. **Núcleo sin requisitos** (ver 2f). El mod funciona solo con el juego base. Tech & Res, E&F, Morgenröte, CMF… son *compatibles opcionales*: si están, se detectan con un marcador y se activan extras; si no, no pasa nada.
2. **No sobrescribir archivos del juego.** Todo con prefijo propio (`crx_`), `on_actions` añadidos vía `on_monthly_pulse_state` propio, nunca redefinir eventos base (el error que tenía Victoria Undead con las condiciones de cosecha).
3. **Partida normal.** La crisis es un evento más del mundo: el mercado y los países se ven afectados, no es un modo aparte.
4. **Configurable** con *game rules*: activar/desactivar cada capa, intensidad, año de inicio.
5. **Normas de Steam**: contenido propio, sin gore explícito en imágenes, sin marcas registradas de otros juegos en título ni textos.

---

## 2. Las cuatro capas

### A · Pandemia (Plague Inc.)
- **Patógeno global**: variables globales `crx_path_infectividad`, `crx_path_letalidad`, `crx_path_resistencia`. Mutan cada cierto tiempo por evento (el jugador no controla el patógeno: es una amenaza del mundo).
- **Estado infectado**: modificador `crx_infectado` + variable `crx_carga` (0–100).
- **Propagación** (`on_monthly_pulse_state`): a vecinos por tierra (`every_neighbouring_state`), a estados costeros del mismo mercado por puertos, y a capitales por rutas comerciales. Probabilidad = infectividad × urbanización × (1 − contención).
- **Daño**: `kill_population` escalado por letalidad y carga; bajada de rendimiento laboral; subida de mortalidad.
- **Contención** (por país): instituciones de salud y policía, leyes, cuarentenas (botones), cerrar puertos (penaliza comercio).
- **Cura**: *journal entry* «Investigación de la vacuna» con progreso por tecnología + inversión.

### B · Insurgencia (Rebel Inc.)
- **Control por estado** (0–100, variable `crx_control`): baja con carga de infección, escasez, radicales y *turmoil*; sube con guarniciones, policía y ayuda.
- **Efectos**: menos impuestos y rendimiento en estados de bajo control; con control < 25 aparece un **movimiento de insurgencia** que puede escalar a guerra civil / secesión (mecánicas base).
- **Contrainsurgencia**: dos vías con coste distinto — *mano dura* (sube control rápido, más radicales) o *corazones y mentes* (ayuda, obras públicas; lento pero duradero). Equilibrio entre ambas como en el género.

### C · Colapso y reconstrucción (After Inc.)
- **Estados devastados**: si la población cae bajo un umbral → `set_state_type` a no incorporado; edificios dañados por `devastation`.
- **Escasez**: modificadores de rendimiento y comercio en estados afectados → los precios suben en todo el mercado.
- **Reconstrucción**: *journal entry* por país con decisiones para repoblar (migración atraída), reconstruir edificios y reincorporar estados. Cuesta dinero y tiempo, no puntos de investigación.

### D · Frío, esperanza y leyes de emergencia (inspirado en Frostpunk)
Lo que se toma del género es la **idea**, no nombres ni textos: supervivencia en un clima extremo, una sociedad que se mide por su ánimo y leyes duras que salvan vidas a un precio moral.

| Mecánica del género | Cómo se hace en Victoria 3 (ganchos que existen en 1.15) |
|---|---|
| **Ola de frío** que empeora por etapas | Crisis global «Invierno volcánico» (o similar) por etapas, con eventos y condiciones de cosecha de **helada** (`frost` ya existe) en muchos estados; cosechas ↓ |
| **Calefacción** como recurso vital | La necesidad de pops `popneed_heating` ya existe (leña, carbón…): el frío sube su consumo → **el precio del carbón y la madera se dispara en el mercado**. Estados sin calefacción: mortalidad ↑ (`state_mortality_mult`) |
| **Centro de calor** que hay que mantener | Edificio/decisión de estado «Red de calefacción urbana» que consume carbón y protege al estado del frío; si le falta carbón, deja de proteger |
| **Esperanza y descontento** | Dos valores por país: esperanza ↔ `add_loyalists`, descontento ↔ `add_radicals` y *turmoil*. Esperanza muy baja → crisis de gobierno; descontento máximo → revuelta |
| **Libro de leyes** (adaptación y orden) | **Decretos de estado** (`common/decrees`, sistema base) y leyes de emergencia en un JE: turnos de 24 h, racionamiento, trabajo infantil de emergencia, fosas comunes / cementerios, comida sustitutiva, vigilancia… Cada una tiene beneficio inmediato y coste en esperanza/descontento |
| **Camino final** (orden o fe) | Al pasar cierto punto, el país elige una vía: **Orden** (autoritarismo, control ↑, radicales ↑) o **Comunidad/Fe** (instituciones religiosas o cívicas, esperanza ↑, eficiencia ↓). Se engancha con grupos de interés y leyes base |
| **Promesas** a la población | Eventos con promesas con plazo («calentar 3 estados en 6 meses»): cumplir → esperanza ↑; fallar → descontento ↑ |
| **Expediciones** de exploración | JE para enviar expediciones a estados devastados o despoblados: recuperan supervivientes (migración), recursos o tecnología perdida |
| **Refugiados** | Oleadas de migración hacia estados calientes (`state_migration_pull_mult`); acogerlos cuesta comida y calefacción, rechazarlos cuesta esperanza |
| **Tormenta final** | Etapa final de la crisis con prueba de resistencia: el estado de cada país depende de cuánto preparó |

**Por qué encaja:** es la capa que conecta la crisis con el **mercado** (carbón, madera, comida) y con la **política** (radicales, leales, grupos de interés), que es justo lo que pediste: que la partida normal se altere.

### Cómo se conectan
Pandemia ↑ → control ↓ y escasez ↑ → precios y radicales ↑ → contención ↓ → pandemia ↑.
El frío multiplica todo: menos cosechas y más consumo de calefacción → precios ↑ → esperanza ↓ → descontento ↑ → control ↓.
Las leyes de emergencia son la palanca del jugador: frenan el bucle ahora a cambio de pagarlo después.
El jugador corta el bucle por donde le cuesta menos.

---

## 2b. Historia viva: decisiones que cambian con la partida

Nada de una cadena fija «evento 1 → 2 → 3». La historia se **arma con lo que pasa en el mapa** y **recuerda lo que hiciste**.

### Memoria de la partida
Cada elección importante deja una marca (variables de país y globales, que existen en 1.15: `set_variable`, `set_global_variable`, listas):
- *cómo trataste a los refugiados*, *si mentiste sobre la epidemia*, *si usaste mano dura*, *a quién culpaste del brote*, *qué promesas rompiste*…
Más adelante los eventos **leen esa memoria**: los mismos refugiados vuelven como votantes agradecidos o como insurgentes; la mentira sale a la luz y hunde la esperanza; el país al que culpaste te recuerda en una guerra.

### Arcos con ramas y varios finales
Cada capa tiene un **arco narrativo por actos** (inicio, escalada, punto de no retorno, desenlace), pero:
- el **siguiente acto depende del estado real** (carga de infección, control, frío, esperanza), no de una fecha;
- cada acto tiene **3–4 desenlaces** según tus decisiones y la situación (p. ej. la vacuna: la descubres tú, la compras a otra potencia, la roba un espía, o nunca llega);
- los finales cambian el mundo: tratados, nuevas instituciones, gobiernos caídos, países nuevos.

### Eventos que dependen del contexto (*storylets*)
Un **banco grande de eventos cortos** que solo aparecen si encajan: el estado tiene puerto, hay hambre, el gobierno es autoritario, existe un movimiento religioso fuerte, hace frío, el estado está infectado… Así dos partidas nunca cuentan la misma historia. (Mecánica base: `random_events` en *journal entries* y `on_actions` con pesos condicionados.)

### Decisiones con consecuencias diferidas
Las decisiones duras dan algo **ahora** y cobran **después**: el racionamiento evita muertes hoy y crea un movimiento de protesta en dos años; cerrar fronteras frena el brote y rompe una alianza comercial; el trabajo forzoso reconstruye rápido y deja un estado que vota contra ti para siempre.

### Personajes que importan
Médicos, gobernadores, líderes insurgentes y profetas (personajes reales del juego, `create_character`) que **sobreviven, mueren, cambian de bando** y protagonizan los eventos siguientes según lo que hiciste con ellos.

### La IA también vive la historia
Los otros países toman las mismas decisiones con pesos según su ideología y situación, para que el mundo cambie aunque no lo toques: una potencia elige el camino del orden, otra se hunde en la guerra civil, una tercera acoge a todos los refugiados.

---

## 2c. Un mapa que cambia

El jugador debe **ver** la crisis en el mapa y el mapa debe quedar distinto al final.

| Cambio | Cómo (gancho de 1.15) |
|---|---|
| **Colorear la crisis** (infectado, helado, sin control) | `map_color` de los *journal entries* (lo usa la epidemia del gusano de seda) y condiciones de cosecha que ya se ven en el mapa |
| **Estados devastados** | `devastation` y `set_state_type` (no incorporado) |
| **Rasgos de estado nuevos** que quedan: «Zona de cuarentena», «Tierra helada», «Ciudad refugio», «Ruinas» | `add_state_trait` / `remove_state_trait` |
| **Países que nacen y mueren**: secesiones, ciudades-estado refugio, territorios insurgentes, protectorados de reconstrucción | `create_country`, `make_independent`, `set_state_owner`, guerras civiles base |
| **Fronteras que se mueven** tras los desenlaces (tratados de ayuda, anexiones de estados abandonados, recolonización) | `set_state_owner`, `annex`, recolonización de estados descentralizados |
| **Población que se desplaza** (refugiados, éxodo del frío) | `state_migration_pull_mult`, migración base |
| **Paisaje** (nieve, ceniza, campos abandonados) | Manipuladores de terreno (`common/terrain_manipulators`): hoy los mueven los edificios; **a investigar** si se pueden forzar por script. Si no, se usa el color del mapa y los rasgos de estado |

Al final de una partida con la crisis activa, el mapa político debe ser **distinto del histórico**: es la prueba de que el mod funciona.

---

## 2d. Transporte: rutas marítimas y terrestres

La crisis tiene que notarse en **cómo se mueven las cosas**, no solo en los estados. Ganchos comprobados en 1.15:

| Efecto | Gancho |
|---|---|
| Puertos que rinden menos (cuarentena, hielo, tripulaciones enfermas) | `building_port_throughput_add` en el estado |
| Menos capacidad de comercio entre mercados | `state_trade_capacity_mult`, `state_trade_advantage_mult` |
| Peor logística de tierra (nieve, carreteras cortadas, insurgentes) | `state_infrastructure_mult` / `_add`, `building_railway_throughput_add` |
| Bloqueos y estrechos (puertos helados, rutas cerradas por cuarentena) | `ship_blockade_strength_*`, `state_control_strait_bool`, red naval (`common/travel_network/naval_network.txt`) |
| Flotas que gastan más lejos de puerto | `ship_supply_capacity_mult`, `ship_supply_efficiency_mult`, `ship_max_distance_to_port_mult` |
| **Más consumo** de carbón y combustible en barcos y trenes con frío | **Por confirmar** el gancho exacto. Opciones: métodos de producción «de invierno» en puertos y ferrocarriles que la crisis activa, o modificador de insumos si existe a nivel de estado. Resultado buscado: el carbón y el petróleo suben de precio en el mercado |

**Rutas marítimas por fases de la crisis:**
- *Brote:* los puertos de estados infectados pierden rendimiento; otros países pueden **cerrarte sus puertos** (evento diplomático) → menos comercio y más precio de importación.
- *Frío:* puertos de latitudes altas **helados** durante meses (Báltico, Mar Blanco, Hokkaido, Canadá…); las rutas que pasan por ellos se encarecen o se cortan.
- *Insurgencia:* piratería y saqueo de convoyes en costas sin control.

**Transporte terrestre:** infraestructura y ferrocarril bajan en estados helados, infectados o sin control. Mantener la línea abierta cuesta más carbón y mano de obra; cerrarla aísla el estado (frena el contagio pero lo deja sin suministros). Otra decisión con dos caras.

---

## 2e. Tecnología y mods de continuidad tecnológica

La crisis también frena (o redirige) el progreso, y eso debe valer **para cualquier árbol tecnológico**, incluido el de Tech & Res u otros que alarguen la partida.

- **Efectos genéricos que afectan a cualquier mod de tecnología** (se aplican al país, no a tecnologías concretas): `country_tech_research_speed_mult`, por rama (`country_production_/military_/society_tech_research_speed_mult`), `country_tech_spread_mult` y `country_weekly_innovation_mult`. Un país colapsado investiga menos; uno aislado deja de recibir difusión tecnológica.
- **Ramas de crisis:** la vacuna, la calefacción urbana o la contrainsurgencia aceleran tecnologías concretas (eventos que dan progreso) — sin depender del árbol que haya.
- **Retroceso:** países devastados pueden **perder capacidad** (métodos de producción avanzados que no pueden mantener por falta de insumos), sin borrar tecnologías ya investigadas.
- **Extras con Tech & Res:** con su árbol hasta 1999, la crisis puede ocurrir también en eras modernas (pandemia con aviones, invierno nuclear…). Se activa solo si está cargado.

---

## 2f. Compatibilidad o requisitos

Objetivo: **lo más fácil de mantener**, sin depender de mods que puedan bloquearse por región.

| Opción | Cuándo usarla |
|---|---|
| **Núcleo sin requisitos** | Siempre. Todo lo esencial (4 capas, historia, mapa, transporte) funciona solo con el juego base |
| **Requisito de un marco común** (p. ej. Community Mod Framework) | Solo si ahorra trabajo de verdad (botones, interfaz, funciones compartidas). CMF no tiene contenido polémico, es muy usado y lo requieren otros mods grandes |
| **Parches de compatibilidad aparte** | Para Tech & Res, E&F, Morgenröte u otros: mods pequeños que **requieren** el núcleo + el mod en cuestión. Así el núcleo nunca se rompe si un mod cambia o desaparece |
| **Regla de partida** | Alternativa a los parches para extras pequeños: el jugador marca «Tengo Tech & Res» |

Lo que **no** se hace: requerir Victoria Undead ni ningún mod de contenido que pueda bloquearse por región, ni copiar archivos de otros mods.

---

## 2g. Ampliación (pedido del 14-12-2026): rutas aéreas, variedad de crisis, la gran tormenta

### Rutas aéreas (hecho en 0.1.x)
- Con la tecnología del juego base **Zepelines** (era 4) las ciudades de más de 1 millón quedan unidas por aire con
  cualquier país que también la tenga, a cualquier distancia. **Aviación militar** duplica el tráfico.
- Las tecnologías aéreas de Tech & Res (`jet_aviation`, `supersonic_aviation`) y de Field Warfare tienen como requisito
  las del juego base, así que el mod funciona con ellos sin depender de ellos. Más adelante: parche opcional que
  sume un tercer nivel con `jet_aviation`.
- «Cerrar puertos» pasa a cerrar también las rutas aéreas.

### El modelo del género (sin copiar nombres ni textos)
Cada crisis tiene un **agente** con tres familias de rasgos que evolucionan durante la partida:
- **Transmisión:** tierra, mar, aire, agua, ganado, insectos, frío/calor (según el clima del estado).
- **Síntomas:** cambian mortalidad, productividad, migración y radicales.
- **Resistencias:** a la sanidad, al clima, a la vacuna.
La **mutación** ya existe (contagio / letalidad / resistencia). Fase 2: elegir la mutación por rasgos y mostrar el
árbol en el diario. Los países responden con la misma lógica de «cura» mundial: financiación, universidades, cooperación.

### Variedad de crisis mundiales (una por partida o encadenadas, con regla de partida)
| Crisis | Inspiración | Mecánica principal |
|---|---|---|
| Fiebre nueva | cólera, gripe de 1918 | la pandemia actual |
| Plaga del cereal | tizón de la patata 1845, filoxera 1863 | condiciones de cosecha, hambre, migración |
| Año sin verano | Tambora 1815, Krakatoa 1883 | frío global, cosechas, carbón caro |
| La gran tormenta | invierno volcánico, «estilo Frostpunk» | ver abajo |
| Pánico financiero | 1873, 1929 | mercados, deuda, desempleo, revueltas |
| Insurgencia mundial | 1848, Comuna de París | contagio de revueltas entre estados |
| Fantasía (regla opcional) | ficción gótica y pulp del siglo XIX | «mal del sueño», niebla roja, objeto caído del cielo — todo de creación propia |
Todas usan la misma base: carga por estado, contagio, decisiones con memoria y diario con lente de mapa.

### La gran tormenta — HECHO (0.2.0)
Archivos: `crx_storm_*` (regla, zonas, valores, modificadores, efectos, pulsos, diario, 6 leyes, 9 eventos `crxs.*`).
- Regla «Crisis Mundial: la gran tormenta»: desactivada / normal (2 % al año desde 1850, +4 % por cada grado de
  anomalía de Tech & Res, máx. 20 %) / prueba (empieza el primer mes).
- Frío planetario: empieza en 3 estados fríos del norte y 2 del sur (Andes, La Plata, África austral, Oceanía) y avanza
  hacia el ecuador; las tierras cálidas también se hielan, pero más tarde y menos. Hielo también en los mares del sur.
- Ciclo de unos 5 años: fuerza 1 → 2 → 3 (4 con clima de Tech & Res) → 2 → 1 → deshielo.
- Estado helado: mortalidad, nivel de vida, granjas, puertos, ferrocarril, infraestructura y migración.
  Carbón, ferrocarril y la requisa de carbón frenan la helada. El frío también ayuda a la fiebre (+1 de carga).
- Esperanza y descontento por país; leyes sin vuelta atrás hasta el deshielo; la IA usa las mismas leyes.
- Memoria: evacuar, compartir carbón, cerrar fábricas, promesas, represión → efectos al llegar el deshielo.

### Mapa visual — HECHO (0.2.1)
Condiciones de cosecha propias (`crx_hc_*`, `crx_sc_storm_ice`) que reutilizan los gráficos del juego base:
- estados helados → **nieve y escarcha** (`graphics = frost`) y, en el pico, **viento sin fin** (`extreme_winds`);
- estados con brote fuerte → **barrios de la fiebre** (`graphics = disease_outbreak`);
- mares del norte durante la tormenta → **hielo** (gráfico y combate naval de hielo, barcos −30 % de velocidad).
El motor las tira cada 3 meses por región (máx. 0,19), así que el paisaje cambia poco a poco, como un frente.

### La gran tormenta (inspirada en el género, nombres propios)
- **Disparo normal:** erupción volcánica aleatoria o evento raro tras 1880.
- **Disparo por clima:** si Tech & Res está activo y existe `global_var:ztr_global_warming_temperature_anomaly`,
  la probabilidad sube con la anomalía (lectura sin dependencia: si la variable no existe, no pasa nada).
- **Efectos:** frente frío que avanza por regiones; más consumo de carbón y calefacción (`popneed_heating`),
  cosechas fallidas, puertos helados, ferrocarriles más lentos.
- **Respuesta tipo «leyes de emergencia»:** decretos de racionamiento, trabajo infantil, turnos de 24 h, iglesia o
  ciencia como fuente de esperanza; cada ley deja memoria y descontento.
- **Esperanza y descontento** por país como barras del diario.

### Complementos encontrados en el Workshop (sin dependencias)
- **Tech & Res** (en tu lista): calentamiento global con fases y desastres → disparador de la tormenta.
- **Morgenröte** (en tu lista): científicos de epidemiología y vacunas → en un parche: acelerar la vacuna si los tienes.
- **Victoria Undead** (en tu lista): no mezclar; si está activo, la regla recomienda desactivar la pandemia.
- **More Harvest Condition**, **More Natural Disasters**, **Victorian Flavor Mod**: solo condiciones de cosecha; compatibles
  porque Crisis Mundial no sobrescribe archivos.
- No se encontró ningún mod de pandemia realista vigente para 1.15: el hueco es real.

### Tus mods (análisis)
- **Consejero de Estado** (`vadv_`): asesor con informes. Integración propuesta: un informe «Crisis» que lea
  `crx_own_infected` y recomiende cuarentena o vacuna.
- **Consejero – Rendimiento**: solo defines; sin conflicto.
- **Victoria Undead fix** y **traducción Tech & Res + E&F + Morgenröte**: sin conflicto (prefijos distintos).

## 3. Estructura de archivos

```
crisis_mod/
  .metadata/metadata.json          (sin relationships obligatorias)
  common/game_rules/crx_rules.txt
  common/journal_entries/crx_*.txt  (pandemia global, contención del país, reconstrucción)
  common/on_actions/crx_on_actions.txt  (on_monthly_pulse_state / country → crx_pulse_*)
  common/scripted_effects/crx_*.txt
  common/scripted_triggers/crx_*.txt
  common/script_values/crx_*.txt
  common/static_modifiers/crx_*.txt
  common/scripted_buttons/crx_*.txt
  common/scripted_progress_bars/crx_*.txt
  events/crx_*.txt
  localization/english|spanish/crx_*_l_*.yml
  gfx/interface/icons/... (arte propio)
```

---

## 4. Plan por fases

| Fase | Contenido | Se puede probar cuando… |
|---|---|---|
| **1 · MVP pandemia** | game rule, inicio aleatorio, propagación por vecinos, `kill_population`, contención por instituciones, JE de vacuna, textos ES/EN | el brote salta de estado en estado y se puede contener |
| 2 · Insurgencia | `crx_control`, efectos por estado, movimiento, botones mano dura / ayuda | un país con brote pierde control y puede caer en guerra civil |
| 3 · Colapso y reconstrucción | estados devastados, escasez, JE de reconstrucción | un estado vaciado se puede recuperar |
| 3b · Frío y leyes de emergencia | crisis climática por etapas, calefacción y precios, esperanza/descontento, decretos, camino final, promesas, refugiados | una ola de frío sube el precio del carbón y obliga a elegir leyes duras |
| 3c · Transporte y tecnología | puertos, rutas, infraestructura y ferrocarril afectados; consumo de combustible; investigación y difusión | el precio del carbón y de las importaciones sube con la crisis |
| 3d · Historia y mapa | memoria de decisiones, arcos con ramas y finales, banco de *storylets*, personajes, rasgos de estado, países nuevos | dos partidas de prueba cuentan historias distintas y acaban con mapas distintos |
| 4 · Mutaciones y equilibrio | eventos del patógeno, IA que usa los botones, balance | partidas de prueba completas sin errores en error.log |
| 5 · Compatibilidad opcional | detección de T&R / E&F / Morgenröte y extras | carga con y sin esos mods |

Cada fase se prueba con una partida nueva y revisando `logs/error.log` antes de pasar a la siguiente.

### Mercado, población y radicales — 0.2.3
- Estados helados: menos comida, pescado, madera, fruta y azúcar en el mercado; los talleres gastan +1 % de insumos por nivel de hielo (calefacción); los campesinos guardan su cosecha. Muertes mensuales por frío según severidad (0,06–0,3 %/mes) y radicales en el estrato bajo (15 %/mes si severidad ≥ 5).
- Estados infectados: menos servicios y cosechas, nivel de vida −0,1 por nivel; radicales en el estrato bajo con brotes graves.
- Cada opción de evento hace lo que dice su texto (evacuación, fábricas cerradas, depósitos saqueados, compras de pánico, muertos en el pueblo aislado, leales/radicales por grupo).
- Límite: el juego no deja que un mod suba la demanda de un bien concreto de los pops sin sobrescribir archivos base; se actúa por oferta, insumos de edificios y nivel de vida.

### Abrigo, tipos de pop y colapso — 0.2.4
- Abrigo: cada mes, en cada estado helado, se mira el precio local de ropa, ropa de lujo, carbón, leña, grano y comestibles, la escasez local y el nivel de vida. Falta de abrigo → «Sin abrigo ni carbón» (más mortalidad, menos nivel de vida) y más muertes; abrigo barato → «Casas calientes». Las muertes usan severidad del hielo + falta de abrigo.
- Tipos de pop:
  - Fiebre: obreros, maquinistas, esclavos, tenderos y clero la propagan; académicos, burócratas y campesinos dispersos la frenan; soldados la frenan con cuarentena y la propagan sin ella. Académicos aceleran la vacuna.
  - Tormenta: maquinistas e ingenieros dan calor; aristócratas acaparan leña. El clero y los académicos dan esperanza; obreros con turnos de emergencia, ricos y tenderos con racionamiento, y esclavos dan descontento.
  - Mortalidad por tipo: campesinos, obreros, esclavos y soldados mueren más; aristócratas menos; en la fiebre también los académicos (médicos).
- Despoblación: al empezar la primera crisis se guarda la población de cada país y estado. Estado con < 40 %: tierras abandonadas (pasa a no incorporado). País con < 67 %: nación vaciada (salarios suben). < 45 %: estado en derrumbe (jugador puede ceder fronteras). IA con < 30 %: la absorbe un vecino más fuerte (aviso a los jugadores).
- Compatibilidad: solo se nombran pops y bienes del juego base; los de otros mods no se cuentan pero no rompen nada.

### Varias crisis a lo largo de la partida — 0.3.0
- Pandemias repetidas: al terminar una, 8 años de espera; luego cada año 6–20 % de que empiece otra (más con guerras, tormenta o sequía, y desde 1880). Nunca la misma enfermedad dos veces seguidas.
- Enfermedades (contagio/letalidad): fiebre desconocida 3/2, cólera 3/3, tifus 3/2, fiebre amarilla 2/4, gripe 6/1, peste 2/5 (+2/+2 en grave).
  - Se elige según la situación: cólera con sequía; tifus con ≥3 países en guerra o con la tormenta; fiebre amarilla antes de 1910 o con calentamiento (Tech & Res); gripe desde 1870/1890 o con la tormenta; peste desde 1885.
  - Origen: cólera en la India; tifus en un país en guerra o helado; fiebre amarilla en un puerto cálido; peste en puertos de China, India u Oriente Próximo.
  - En cada estado: cólera con sequía, costa y pobreza; tifus con guerra y frío; fiebre amarilla solo prospera en tierras cálidas y muere con el hielo; gripe se contagia 1,6× más rápido; peste 0,8× pero mata más.
- La gran sequía (nueva crisis climática): empieza en tierras secas (norte de África, Arabia, Persia, Asia central, norte de la India, Grandes Llanuras, sur de África, Oceanía) y se extiende ~4 años. Hambre según precios de comida; muertes por hambre; incendios, langosta y tierra agrietada en el mapa; refugiados, acaparadores y disturbios en los pozos. Medidas propias: racionamiento de agua, pozos y canales, graneros públicos; comparte racionamiento, guardia, fe y ciencia con la tormenta.
- Hielo y sequía nunca a la vez: una sola crisis climática, y 10 años de calma después de cada una. Con calentamiento de Tech & Res: más sequías, menos grandes inviernos.

### Almanaque, leyendas y presagios — 0.4.0
- Almanaque de las calamidades (diario, al empezar la partida): un botón por ajuste muestra el valor actual y lo cambia al pulsarlo; se sella con un botón o solo el 1-1-1837.
  - Males: reales y de leyenda / solo reales / solo de leyenda / ninguno.
  - Clima: real e irreal / solo real / solo irreal / ninguno.
  - Cuándo: cualquier momento (desde 1845) / de inmediato / principio (1837–1865) / mitad (1860–1899) / final (desde 1895). En los últimos años de la ventana elegida, si no ha pasado nada, la crisis llega seguro.
  - Frecuencia (×0,5 / ×1 / ×2 y esperas más cortas o largas), dureza (suave/normal/dura), presagios (sí/no), colapso de naciones (sí/no).
  - Las reglas de partida «Desactivada» y «Prueba» mandan sobre el almanaque.
- Enfermedades de leyenda: el sueño de plomo (4/1; trabajo −1,5 % por nivel; ciudades grandes, frío), la fiebre de ceniza (3/3; minería; ciudades del carbón), los susurros (4/1; radicales; peor donde se lee).
- Crisis climáticas irreales: la larga noche (variante de la tormenta: cielo oscuro, cosechas −15 %, más hielo) y el sol rojo (variante de la sequía: +3 % mortalidad, calor, más sequía). Diario propio.
- Presagios: 5–6 meses antes de cada crisis, un evento con señales propias de cada enfermedad o clima. Prepararse cuesta poco y da contención o esperanza.

### Tecnología y mods — 0.5.0
- Nivel técnico (cada año): tier del país más avanzado y del mundo (≥15 países) por tecnologías investigadas: 25/50/75/100/125/150/178/200/225. Los tiers 8–9 solo existen con mods que añaden tecnologías. Se guarda el país más avanzado.
- Medicina: títulos de medicina, enfermería moderna, fármacos y antibióticos mejoran la contención. Contra cada mal: alcantarillado (cólera), quinina y prevención de la malaria (fiebre amarilla), antibióticos (tifus, peste), psiquiatría (susurros; la prensa de masas y la radio los propagan), electricidad (fiebre de ceniza).
- Transporte: el ferrocarril ×1,2 al contagio por tierra; los vapores ×1,3 por mar. La vacuna depende de la ciencia mundial (×0,6 a ×1,5) y va más rápido si el país más avanzado la financia. La gripe es más probable con el mundo en tier 4+.
- Clima: electricidad y turbinas dan calor; mecanización, hormigón armado (presas) y fijación de nitrógeno dan agua.
- Crisis del progreso (nuevo ajuste «Técnica» en el almanaque):
  - El gran crac (real; necesita 5 países con bolsa): por países, se contagia por el mercado, vecinos y bolsas. Exponen fondos, banca de inversión, finanzas modernas, laissez-faire y libre comercio; protegen banca central, patrón monetario, macroeconomía, economía planificada, aislacionismo y seguridad social. Medida: rescatar a los bancos.
  - La gran niebla (real; 3 países con Bessemer): por estados con minas de carbón, acerías o muy urbanos; peor con hielo. La disipan electricidad, alcantarillado y urbanismo.
  - Las chispas errantes (irreal; alguien con electricidad): por estados con centrales o electrificados; peor con sequía. Las domestican condensadores, soldadura eléctrica e ingenieros.
  - Empiezan en el país más avanzado. Medida: apagar chimeneas y red. Eventos: pánico bancario, niebla negra, incendio eléctrico, rompemáquinas; presagios propios.
- Presión de mods: Victoria Undead (zombie_started_var) +2 y más tifus; Tech & Res calentamiento +1; tecnologías por encima del árbol base +2 por tier. Suma a pandemias y crisis del progreso, y la mitad a las climáticas.
- Puerta para otros mods: crx_ext_pressure (valor) sube las probabilidades; crx_ext_request_pandemic / _storm / _drought / _tech piden una crisis (el almanaque sigue mandando).

### Época, pobreza y leyes — 0.6.0
- Nada empieza antes del 1 de enero de 1840 (ventanas, «inmediato», regla temprana y peticiones de otros mods). Solo las reglas «Prueba» lo ignoran.
- Curva de época (crx_era_mult) sobre pandemias, clima y crisis del progreso: ×1,3 hasta 1869, ×1,15 en 1870–1899, ×0,8 en 1900–1919, ×0,55 desde 1920. Se quitó el +2 de pandemias desde 1880.
- Fragilidad del país (crx_frailty, −1 a 5): atraso técnico frente al mundo (+1 o +2; −0,5 si va por delante), leyes duras con los pobres (+1; −1 si protegen), variable de otros mods crx_ext_frail. Suma al contagio y la mitad a las puntuaciones de muerte por fiebre, hambre y frío.
- Origen: un brote que cae en un país rico tiene 50 % de nacer en un vecino pobre o atrasado (crx_poor_country: atraso ≥2, nivel de vida de la capital <10 o crx_ext_frail).
- Muertes desiguales (crx_unequal_deaths, tras cada tirada de muerte):
  - Pobres (crx_class_harm): impuestos per cápita/consumo/tierra, sin ayudas, seguro privado, laissez-faire, servidumbre y latifundios, sin derechos obreros, trabajo infantil. Protegen: impuesto progresivo, subsidios, pensiones, sanidad pública, protección obrera. ≥2 muertes extra en el estrato bajo; ≥4 más y radicales.
  - Excluidos (crx_exclusion_harm): etnoestado, supremacía nacional, segregación, exclusión cultural, religión de Estado, castas. Una comunidad no aceptada (aceptación ≤20) por estado y mes sufre muertes extra y se radicaliza.
  - Esclavos (crx_slavery_harm): muertes extra de esclavos donde la esclavitud es legal.
  - Evento crxc.5 «Siempre mueren los mismos» (cada 5 años como mucho): abrir hospitales a todos (−15 000, −3 a ambas puntuaciones durante 3 años) o mantener el orden.
- Compatibilidad: ningún archivo coincide con uno del juego base; los on_actions se añaden por lista. Leyes, pops y tecnologías desconocidas cuentan como neutras; los nuevos tipos de pop entran por estrato. Si un mod de conversión total borra leyes, tecnologías o regiones del juego base, el log mostrará avisos en esas comprobaciones.

### Calamidades simultáneas — 0.7.0
- Técnica y enfermedades: con más nivel técnico mundial aparecen males nuevos (9 parálisis infantil desde tier 5; 10 peste blanca desde tier 3, más con herramientas mecánicas; 11 plaga de cristal, legendaria, desde tier 6 o con el país líder en tier 8+, nace en sus laboratorios). El cólera (tier 5+) y la peste (tier 6+) se vuelven más raros. Mutaciones: +0,5 % mensual por tier mundial, +1 en legendarias; nueva mutación «cepa nueva» (tier 4+) que resta 30 a la vacuna.
- Varias enfermedades a la vez: brotes locales por país (hasta 6 países), siempre distintos de la pandemia: cólera, tifus, fiebre amarilla (solo zonas cálidas sin hielo), viruela, difteria, parálisis infantil (tier 5+) y fiebre de luna (irreal). Más probables en países pobres, atrasados, en guerra o en crisis. Cuarentena local o silencio.
- Tierra y cielo (ajuste «Otras calamidades»): terremotos (zonas sísmicas; maremoto en la costa), volcanes (zonas volcánicas; 30 % gran erupción) y meteoritos (raros; 10 % impacto grande). No dependen de la época. Pueden coincidir con cualquier crisis.
- Física: la gran erupción o el gran impacto ponen un velo de ceniza 3 años: año sin verano (−10 % agricultura en todo el mundo), ninguna sequía de calor (ni sol rojo) puede empezar, la sequía activa retrocede (−3/mes), el frío se endurece (+1) y hay 50 % de invierno volcánico (la gran tormenta). La tormenta y la sequía siguen siendo incompatibles. El hielo mata a los mosquitos de la fiebre amarilla.
- Sociedades secretas (hasta 5 países a la vez): Hermandad del Compás, camarilla de palacio (monarquías/autocracias), dinamiteros (desde 1875, más con leyes duras con los pobres) y círculo de los ritos (irreal; más con crisis activas, con Victoria Undead o religión de Estado). Crecen con baja legitimidad, desorden y crisis; las frenan la policía secreta o militarizada y los infiltrados. A 100: golpe; la camarilla puede matar al soberano, los dinamiteros ponen una bomba, el rito da milagro, desastre o nada.
- Visitantes de más allá del cielo (irreal): llegan con una «estrella fugaz» (35 % de los meteoritos si se permite) o por señales cuando el país líder alcanza tier 6 u 8 (mods de tecnología). Luces que se extienden, desaparecidos, objetos que aceleran la investigación; se van a los 18–36 meses y no vuelven en 30 años.

### Textos humanizados — 0.7.1
- Revisión de estilo de los 780 textos en español e inglés, sin tocar claves ni variables.
- Fuera las muletillas repetidas («Quizá llegue hasta nosotros en unos meses», «Los ministros preguntan qué le diremos al pueblo», el párrafo idéntico de los siete brotes locales y el «Llegan noticias del extranjero» pegado a la noticia nacional). Cada enfermedad, brote y desastre tiene ahora su propia escena y su propio cierre.
- Registro de época: leguas en vez de kilómetros, jornales, confidentes, lazaretos, telegramas y cables; noticias extranjeras con voz de prensa.
- El inglés se reescribe con giros propios del idioma (no palabra por palabra): inglés británico coherente, mayúsculas de título en títulos, comillas inglesas en lugar de «», «Click to change» en los botones.
- Erratas corregidas: «atribuyen a el agua», mayúsculas irregulares en «Rumores: El…», «Fin del brote: La…».

### Sin redundancias — 0.7.2
- Revisión de los 780 textos (español e inglés) para quitar ecos que no aportan: palabras repetidas en la misma frase («viaja con el agua, y el agua llega a todas partes», «sequía ha secado», «llegan… ha llegado… llegará»), frases que repiten lo dicho en la anterior («Se ha vuelto más mortal. Los hospitales anotan más muertes»), glosas tras un nombre («La Hermandad…: una hermandad…») y estribillos entre eventos («no lo olvidará» ×6, «cuentan a sus muertos» ×3, «estados vecinos» ×3, «los sabios» ×7).
- Las noticias extranjeras de terremoto, volcán, erupción y meteorito ya no repiten la escena nacional; dan otro dato.
- Cada medida/ley de emergencia tiene su propia descripción (antes compartían «Medida de emergencia de…»).
- Etiquetas: «Frecuencia: baja/alta», «Dureza: extrema» (antes «frecuentes», «dura»).
- Se conservan las frases hechas (de boca en boca, cueste lo que cueste) y las etiquetas de los paneles.

### Versos citados — 0.7.3
- 14 frases de ambiente en español y 17 en inglés son ahora versos de poemas de dominio público, con autor y poema debajo («— Autor, «Poema»»). Cada idioma usa su propia tradición; no son traducciones entre sí.
- Español: Manrique (Coplas, ×2), Bécquer (Rimas LIII y LXXIII), Quevedo («Poderoso caballero», «Miré los muros», «Epístola satírica»), Góngora («Mientras por competir»), Garcilaso (Égloga I), Machado («Proverbios y cantares» XXIX, «A un olmo seco»), Darío («Lo fatal»), Santa Teresa («Vivo sin vivir en mí»), Calderón (La vida es sueño).
- Inglés: Shakespeare (Macbeth, Julius Caesar, Hamlet), Keats, Wordsworth, Tennyson, Donne, Gray, Blake (×2), Shelley (×2), Byron («Darkness», sobre el año sin verano), Coleridge, Arnold, Hood, Poe.
- Las demás frases de ambiente siguen siendo propias del mod.
