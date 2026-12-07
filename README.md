[README.md](https://github.com/user-attachments/files/35982877/README.md)
# battleboard
peleas carton jugar juego
# Battle Cardboard

Shooter 12 vs 12 de navegador con estilo de cartón y texturas pixel art (se pueden apagar).
Modo Conquista con banderas A–E y tickets, modo Hardcore con la Cárcel, clases, derribos, tanques, pantalla dividida local y partidas online P2P.

## Cómo jugar

- Abre `index.html` con doble clic, o sírvelo localmente:
  `python -m http.server 8642` y entra a http://localhost:8642
- Necesita internet la primera vez para descargar Three.js (y PeerJS solo si juegas online).

## Modos

| Modo | Descripción |
|---|---|
| Normal (offline) | Conquista clásica 12v12 con bots. Banderas A–E, sangrado de tickets, regeneración de vida. |
| Hardcore (offline) | Menos vida (60), sin mira ni minimapa, fuego amigo. Al morir vas a la **Cárcel**: duelo 1v1 con el mismo arma para ambos. Ganas → vuelves. Pierdes → pierdes 1 de tus 3 oportunidades; con 0 quedas eliminado. |
| Pública | El host corre la partida en su PC. Otros la encuentran con "Buscar partidas". |
| Privada | Código de 6 letras + contraseña de 4, generados al azar. |

En Normal/Hardcore offline el **Jugador 2** se une en el lobby con `Enter` (teclado) o `A` (mando).

## Clases (se eligen al desplegar)

| Clase | Ventaja (por racha, se reinicia al morir) | Táctico | Especialidad de armas |
|---|---|---|---|
| Asalto | Radar Personal cada 3 bajas: enemigos cercanos en tu minimapa | Estimulante: cura unos segundos, +velocidad, reduce el daño de cuchillo | Rifles de asalto +5% a +10% de cadencia |
| Reconocimiento | Dron cada 5 bajas: los aliados cerca del dron ven a los enemigos (minimapa y marcados en pantalla) | Hombres de cartón (señuelos) | Francotirador firme y contener la respiración |
| Médico | Esfuerzo Puro cada 3 bajas | Botiquín (cura en área) · único que reanima | Con LMGs corre como con un rifle de asalto |
| Ingeniero | Esfuerzo Puro cada 3 bajas | Soplete: repara tanques aliados, daña enemigos | RPG +50% de daño |

**Esfuerzo Puro**: marca a los enemigos cercanos en tu campo de visión (no en el mapa) y mientras los ves tus armas disparan un 40% más rápido.

## Derribos

Al perder toda la vida quedas **derribado** (te desangras en 25 s):
- `F` / `Y`: autorreanimarte (1 vez por partida)
- `Q` / `X`: llamar a un médico (arriba a la izquierda ves los médicos cercanos con el logo de su clase)
- mantener `E` / `B`: rendirte

Un médico te reanima manteniendo `E` / `X` a tu lado.

## Tanques

Un tanque por equipo en su base (también se puede aparecer dentro desde el despliegue). Conductor = artillero (cámara en tercera persona) y 2 pasajeros que disparan sus armas. Las balas no le hacen daño: usa RPG, granadas, el cañón de otro tanque o el soplete. Reaparece 40 s después de ser destruido.

## Armas

- Rifles de asalto: M4A1, AK-47, FAMAS, M14, HK416, SCAR-H
- Subfusiles: MP5, AUG A1, Honey Badger
- Ametralladoras ligeras: MP70B, BAR, PKM, RPD
- Francotirador: Intervention · Escopeta: SPAS-12
- Secundarias: P9 o RPG-7 · Granada · Cuchillo

## Menús

- **Armería**: elige un arma (por categoría), ponle hasta 3 accesorios y un wrap, y equípala como principal (★).
- **Personalizar soldado**: colores de cada pieza.
- **Configuración**: en cualquier barra de sensibilidad pulsa `Enter` (teclado) o `A` (mando), o el botón ±, para cambiar el paso de 0.05 a 0.01.
- **Aim assist (mando)**: *Natural*, *Legacy* o *Desactivado*, con intensidad ajustable. Nunca dispara solo.

## Controles

**Jugador 1 (teclado y ratón):** WASD mover · ratón cámara · clic izq. disparar · clic der. apuntar · Espacio saltar · Shift correr (apuntando con francotirador: contener respiración) · C agacharse (corriendo: slide) · Z tumbarse · R recargar · 1/2/3 o rueda armas · 4 táctico · G granada · V cuchillo · E subir/bajar del tanque (mantener: reanimar) · Tab tabla · Esc pausa

**Jugador 2 (teclado latinoamericano):** P L Ñ { mover · flechas cámara · Enter saltar · 0 ' ¿ armas · 9 táctico · Backspace slide · - tumbarse · Shift der. o `.` disparar · `,` o `+` apuntar · O recargar · K agacharse · I correr · M cuchillo · J tanque/reanimar · derribado: U autorreanimar, J médico, mantener H rendirse

**Mando Xbox:** LS mover · RS cámara · RT disparar · LT apuntar · A saltar · B agacharse (mantener: tumbarse; corriendo: slide) · X recargar / interactuar (mantener: reanimar) · Y cambiar arma · RB táctico · LB granada · R3 cuchillo · L3 correr (apuntando con francotirador: contener respiración) · View tabla · Menu pausa. Derribado: Y autorreanimarte · X llamar médico · mantener B rendirte.

## Archivos

- `js/config.js` – armas, clases, ventajas, accesorios, wraps, mapas
- `js/world.js` – mapa, colisiones, navegación de bots, cielo, arenas de la Cárcel
- `js/rules.js` – Conquista, daño, derribos, despliegue, explosivos, Cárcel
- `js/classes.js` – tácticos, ventajas por racha y marcado de enemigos
- `js/vehicles.js` – tanques y su IA
- `js/aimassist.js` – aim assist Natural y Legacy
- `js/net.js` – multijugador P2P con PeerJS (el servidor público de PeerJS solo se usa para conectar)
