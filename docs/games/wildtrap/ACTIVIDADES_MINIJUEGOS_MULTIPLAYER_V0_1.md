# Wildtrap — Actividades, patio recreativo y minijuegos multijugador v0.1
**15 de diciembre de 2026 · Registro de diseño y propuestas aprobadas para consideración. No implementado.**

## Dirección acordada
Wildtrap se organiza en tres etapas: (1) habitación y cuidado tipo mascota virtual: guardián autónomo con personalidad, salud, higiene, hambre, sueño y otras necesidades; (2) patio, huerto, amistades con criaturas del bosque, juego y personalización; (3) futuras expediciones con avatar humano jugable y guardián acompañante. La producción actual se concentra en habitación y patio. Las expediciones quedan fuera del alcance inicial. Se conserva el torneo oficial de combates entre guardianes como modalidad separada de los torneos recreativos.

Dos familias de diversión: A) jugar directamente CON el guardián, que conserva su autonomía, desde el desplegable de interacción (emparejar, jugar, patio, alimentar, bañar, combatir, etc.); B) minijuegos donde el niño controla al guardián, dirige criaturas amigas o manipula el escenario. La mayoría de actividades compartidas se pueden trasladar al patio. Los nombres, reglas, cifras de diseño y selección inicial abajo son propuestas a validar; el objetivo de seis plazas, bots, reutilización del patio y modalidad de torneo fue solicitado por el usuario.

## A. Actividades de vínculo y juguetes existentes
Base inspeccionada en el proyecto Godot de Google Drive: Wild Trap/wildtrap/godot/scripts/shop_catalog.gd (entradas 42–55), guardian_room.gd (comportamiento autónomo de pelota/aro), guardian_yard.gd (ForestSpecialPortal y ForestSpecialGamePortal etiquetados occasional_minigame). El aro tiene modelo retirado; los otros doce juguetes, aparte de pelota y aro, están marcados toy_visual_only. No afirmar que sus juegos están implementados.

| Juguete | Autónomo propuesto | Compartido propuesto |
|---|---|---|
| Pelota | Lanzar/perseguir | Lanzar y recuperar |
| Aro | Rodar/perseguir | Lanzar aros |
| Peluche de zorro | Abrazar/transportar | Buscar peluche escondido |
| Bellota silbadora | Producir sonidos | Repetir secuencias sonoras |
| Maraca | Agitar | Ritmo |
| Tableta mágica | Observar figuras | Dibujar/resolver figuras |
| Trompo | Girar | Competición de trompos |
| Espawneador | Buscar cuando desaparece | Encontrar juguete teletransportado |
| Eco mágico | Interactuar con copia | Identificar guardián verdadero |
| Carro de madera | Empujar | Circuito de carritos |
| Trampolín de madera | Saltar | Secuencias de saltos |
| Muñeca de trapo | Transportar/abrazar | Esconder y encontrar |
| Creador de burbujas | Perseguir burbujas | Explotar burbujas juntos |
| Cajita de hadas | Observar/escuchar | Secuencias de hadas luminosas |

Seis actividades sin juguete: escondite (encontrar al guardián), atrápame, imítame, búsqueda del tesoro, circuito de obstáculos, Simón dice. Total: 20 familias de actividades. Prioridad de prueba: pelota, escondite y burbujas. El niño juega CON su guardián, no lo sustituye por un personaje manual. Las actividades pueden inspirar versiones multijugador separadas; no es obligatorio insertar bots en interacciones íntimas de cuidado. El parque personalizable del patio incluirá propuestas de trampolines, túneles, toboganes, columpios, balancines, puentes, piscinas pequeñas, plataformas, laberintos de arbustos y casas de madera; cada instalación podrá tener puntos de interacción y comportamiento autónomo. No exigir adquirir juguetes con dinero real para acceder a competición.

## B. Multijugador recreativo
- Seis plazas estándar para los minijuegos competitivos: 1 humano + 5 bots, 2 + 4, 3 + 3, 4 + 2, 5 + 1, 6 + 0. Bots completan plazas, usan las mismas reglas y dificultad ajustable, nunca se presentan como humanos. Solo sin bots también es válido para práctica o puzles; no es una séptima plaza.
- Modos por juego: individual/práctica, todos contra todos, equipos 3v3 o 2v2v2, cooperativo de hasta 6. Todos los minijuegos independientes deben tener al menos una adaptación multijugador viable, aunque su modalidad principal sea individual. Los juegos no tienen que tener todas las modalidades.
- Acceso desde zona recreativa del patio: crear partida, invitar amigos a sala privada, elegir juego o sorteo uniforme de los juegos habilitados, dificultad, partida única o copa de minijuegos. Propuesta: copa de 3/5 rondas, puntuación 6/5/4/3/2/1 por puesto, empates comparten puntos de los puestos ocupados; empate final puede quedar compartido; equipos por resultado de equipo. No mezclar con torneo oficial de combate.
- Amistades: controles parentales apropiados, invitaciones autorizadas, salas privadas por defecto, comunicación mediante emotes/mensajes predefinidos, bloqueo y reporte; no chat libre infantil por defecto ni contacto con desconocidos. Sin apuestas, entrada de pago, compras aleatorias ni recompensas que presionen a conectarse. Recompensas por jugar y objetivos transparentes; sin perder guardianes ni amigos permanentemente. Guardianes se derrotan o quedan fuera de combate; no se matan.
- Para competición justa, usar parámetros estandarizados por partida (velocidad, salto, daño, etc.); diferencias cosméticas o roles equilibrados. No trasladar estadísticas persistentes ni equipamiento comprado a ventaja competitiva sin validación. Niveles, fusiones y fichas de arena son temporales. El servidor valida resultados y recompensas en online; no confiar en puntuaciones del cliente. Bots y humanos comparten interfaz de entradas; reglas, semilla y versión de escenario sincronizadas. Prever desconexiones (bot de reemplazo y retorno cuando sea seguro). No afirmar que hay red implementada.
 
## C. Diez minijuegos iniciales candidatos (normales)
| ID | Juego | Modos propuestos | Escenario y variación |
|---|---|---|---|
| MJ31 | Carrera de carritos | 6 todos contra todos; 3v3 por puntos | Circuito del patio y bosque exterior: salida, pendientes, puente del río, puente mágico y meta; cinco rutas diseñadas/validadas, obstáculos y bonificaciones variables. |
| MJ32 | Carrera del río | 6 todos contra todos; opcional tres parejas | Un bote por participante en modo individual competitivo, paladas izquierda/derecha y avance contra corriente hasta la poza; rocas, troncos, remolinos y ayudas/obstáculos mágicos no dañinos. Variante cooperativa en botes dobles o compartido por definir. |
| MJ01 | Sendero de cristales | 6 carrera, récord individual, cooperación opcional | Plataformas modulares en claro del bosque, saltos y cristales; mismo recorrido/semilla para los competidores; garantizar saltos alcanzables. |
| MJ14 | Tesoros escondidos | 6 por puntuación; cooperación | Buscar objetos en escena del bosque; lista y distribución variable; objetivos iguales con instancias de recogida por participante o reparto cooperativo. |
| MJ13 | Frutas rodantes | 6 tableros paralelos o 3v3 | Carriles de frutas, proyectiles y combinaciones antes del agujero; patrón inicial compartido, semillas controladas. |
| MJ03 | Laberinto encantado | 6 por puntuación, cooperación | Laberinto de arbustos, recoger frutas y esquivar fauna; recorridos conectados, sin eliminaciones permanentes. |
| MJ22 | Cazador de burbujas | 6 por puntuación, 3v3 | Parque; tocar burbujas por colores y secuencias, con reglas iguales. |
| MJ07 | Defensores del patio | 1–6 cooperativo; 3v3 por rendimiento en tableros equivalentes | Entrada del patio, cuadrícula por carriles; amigos con roles de ataque a distancia, defensa, ralentización, curación, energía y protección; oleadas del bosque profundo. |
| MJ08 | Arena de guardianes | 3v3, o individual con bots | Dos filas de cuadrícula por equipo, tienda de criaturas con fichas internas; combinar tres iguales en nivel superior hasta nivel 3; combate automático. En 3v3, tablero compartido con zona y cupo por jugador, decisión/tienda individual temporal; balance por validar. |
| MJ33 | Arena de plataformas | 6 todos contra todos; 3v3 | Claro del patio con plataformas y obstáculos; empujones y habilidades fantásticas, caer implica reaparición o perder puntos, no daño permanente; partidas cortas. |

Inspiración mecánica: minijuegos de fiesta tipo Pokémon Stadium/Crash, defensa por carriles, autobatalla, plataformas y clásicos arcade; crear personajes, arte, música, nombres, escenarios y reglas propios de Wildtrap. No copiar recursos ni niveles de otras franquicias.
Prototipos técnicos iniciales recomendados: MJ22 burbujas (sesión, puntuación y bots), MJ14 tesoros (selección y semilla), MJ31 carritos (control, circuito y sincronización). Sendero de cristales y Defensores del patio siguientes para validar plataformas y estrategia; la selección previa de tres (tesoros, sendero, defensores) se conserva como propuesta de alcance, reordenada para probar primero el nuevo enfoque multijugador.

## D. Resto del catálogo previsto (23 candidatos)
N = normal desbloqueable/permanente; E = especial ocasional/estacional. Clasificación propuesta, no exclusión definitiva. Cada entrada incluye adaptación para seis plazas.
| ID | Juego | Tipo | Adaptación multijugador |
|---|---|---|---|
| MJ02 | Carrera del bosque | N | Carrera de obstáculos 6 |
| MJ04 | Saltos celestiales | E | Altura/puntuación 6 |
| MJ05 | Río aventurero | N | Cruce de río 6, carrera o colaboración |
| MJ06 | Descenso de la montaña | N | Descenso 6 |
| MJ09 | Explosiones mágicas | N | 6 o 3v3, orbes que despejan obstáculos |
| MJ10 | Defensa del cristal | E | 1–6 cooperativo, oleadas |
| MJ11 | Conquista de flores | N | 3v3 control de casillas |
| MJ12 | Duelo de elementos | N | 3v3, ventajas elementales sencillas |
| MJ15 | Cristales combinados | N | 6 tableros equivalentes o 3v3 por puntos |
| MJ16 | Memoria del bosque | N | 6 tableros o turnos por parejas |
| MJ17 | Bloques mágicos | N | 6 tableros paralelos |
| MJ18 | Caminos de agua | N | 6 puzles equivalentes o riego cooperativo |
| MJ19 | Frutas gigantes | N | 6 tableros de combinación |
| MJ20 | Piedras encantadas | N | 6 puzles equivalentes o cooperación |
| MJ21 | Lluvia de frutas | N | 6 por puntuación |
| MJ23 | Tiro al cristal | N | 6 por precisión o equipos |
| MJ24 | Rebote mágico | N | 6 tableros o parejas |
| MJ25 | Pesca encantada | N | 6 en el río por puntuación |
| MJ26 | Ritmos del bosque | N | 6 por ritmo o 3v3 |
| MJ27 | Jardín perfecto | N | 6 parcelas o huerto cooperativo |
| MJ28 | Cocinero del bosque | N | 6 estaciones o equipos |
| MJ29 | Rescate de criaturas | E | 1–6 cooperativo |
| MJ30 | Construcción de nidos | E | 3v3 por objetivos o cooperación |

Total: 33 minijuegos independientes (30 previos + carritos, río y arena de plataformas), 29 normales candidatos y 4 especiales; 10 normales iniciales candidatos + 23 posteriores. Además 20 actividades de vínculo, 53 experiencias conceptuales en total. No equivale a compromiso de lanzamiento.

## E. Patio como mapa multifuncional
Usar el escenario del patio, bosque jugable exterior, río y pendientes como plantilla de terreno estable. Mantener hitos permanentes, río, puente, caminos y límites; por partida instanciar una capa temporal de configuración en una copia/instancia de juego, no modificar ni borrar el patio persistente del niño. Ocultar solo elementos decorativos que interfieran, montar barreras, pista, plataformas, cuadrículas, metas, spawns, utilería y efectos. Al salir restaurar escena y datos intactos. No alterar cultivos, amistades ni decoración guardada. Para mapas que necesiten otra escala/cámara, reutilizar assets y sectores en una escena independiente. 
- Cinco variantes de carrera como objetivo inicial, elegidas por semilla; validar continuidad, anchura, curvas, meta, checkpoints, colisiones y rutas de bots. Evitar generar trazados arbitrarios imposibles. Algunas actividades serán fijas, otras variables.
- Patio: entrada para defensa; parque para burbujas y circuitos; río para carreras/pesca; claro del bosque para plataformas y búsquedas; arena para combates tácticos; zonas de huerto para frutas. Portales especiales ya definidos en guardian_yard.gd: ForestSpecialPortal y ForestSpecialGamePortal. No afirmar activación de eventos ya implementada.
- Gestor común de sesiones, reglas, semillas/versiones, controles de bots, participantes, dificultad, UI, puntuación, recompensas y retorno. Generadores por familia: circuitos, plataformas, cuadrículas, laberintos, objetos ocultos, trayectorias y puzles. Usar rutas validadas y semillas reproducibles. En competición no dar a cada participante un mapa aleatorio desigual.
- Especiales: activar puntos en ventanas razonables y recurrentes, sin presión ni pérdida permanente; recompensas distintivas como semillas, decoraciones, accesorios, juguetes, alimentos o materiales. Separar recompensas normales y especiales; no exclusividad pagada ni ventaja competitiva. La disponibilidad puede rotar sin exigir conectarse en un momento exacto.

## F. Secuencia propuesta
1. Proteger la habitación y el patio actuales; menú de juego con el guardián, pelota/escondite/burbujas, parque modular.
2. Gestor de escenas recreativas y capa temporal de patio; seis plazas y bots locales, partida única, puntuación, retorno seguro.
3. Probar los tres minijuegos técnicos iniciales; sincronización de sala privada, pruebas de red y reconexión, autoridad de resultados; PC/Android.
4. Completar gradualmente los diez candidatos, modo copa/selección aleatoria, modos por equipos y co-op; evaluar rendimiento y accesibilidad.
5. Eventos recurrentes, portales especiales y los otros 23 candidatos según prioridades. Expediciones se mantienen para actualización posterior.
Ningún cambio de código ni activo del proyecto Godot forma parte de este registro. Conservar documentación previa y marcar esta dirección como la prioridad recreativa vigente frente a documentos históricos centrados en expediciones.
