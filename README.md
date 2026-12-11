# Motor monofásico de inducción, paso a paso

Modelos 3D interactivos (Three.js) para entender cómo funciona un motor de corriente alterna monofásico de inducción, partiendo de lo que ya se conoce del motor de corriente continua: fuerza sobre un conductor en un campo, espiras, delgas, escobillas y punto muerto.

Cada paso tiene un **visor** con un deslizable para recorrer sus versiones, de la primera a la última, junto con la explicación de cada una. Así se puede elegir más adelante cuáles quedan.

## Cómo verlo

- Abrir `index.html` en el navegador y elegir un paso. Hace falta internet, porque Three.js y los íconos se cargan desde CDN.
- Para que el visor ajuste el alto de cada versión automáticamente, conviene servir la carpeta con `python3 -m http.server` y entrar a `http://localhost:8000`. Abierto como archivo también funciona, pero con alto fijo.
- Con GitHub Pages (rama `main`, carpeta raíz) queda accesible desde el celular.

## Estructura

```
index.html                      Índice de pasos
assets/base.css                 Tema oscuro y estilos comunes
pasos/
  01-puente-motor-cc-con-alterna/
    index.html                  Visor con deslizable
    v1-final.html
  02-monofasico-campo-pulsante/
    index.html
    v1-espiras.html
    v2-polos-frecuencia-tension.html
    v3-bobinado-en-ranuras.html
    v4-rotor-real.html
  03-carga-y-deslizamiento/
    index.html
    v1-motor-0-75kW.html
  04-capacitor-permanente/
    index.html
    v1-capacitor-permanente.html
```

Cada versión es una página independiente. Tiene su explicación en un desplegable "Explicación", además de la leyenda de colores y el gráfico, también desplegables.

## Criterios de diseño (en todas las interacciones)

- Vista 3D en perspectiva con piezas con volumen y color. Se gira arrastrando, con zoom por botones, rueda o pellizco.
- Corriente: puntos amarillos que recorren el cable. Fuerzas: flechas verdes.
- Sobre el dibujo solo letras cortas (N, S, +, −) y los símbolos ⊗ (la corriente entra) y ⊙ (sale hacia vos).
- Nombres de las partes en la leyenda de colores. Explicación y gráficos en desplegables.
- Tema oscuro, botón de pausa, deslizables y medidas en vivo.
- "Ver a través": hace transparentes las piezas que tapan el resto.

## Pasos

### Paso 1 · Tu motor de continua con alterna (1 versión)

Una espira entre un imán N y uno S, alimentada desde una fuente.

- **Continua con delgas:** gira sola, salvo en el punto muerto.
- **Alterna con anillos:** la fuerza cambia de sentido con la red, así que la espira solo tiembla. Si se la empuja, se frena.
- **Llevar a sincrónica:** si gira justo a la velocidad de la red, sigue girando. Es el motor sincrónico, que no arranca solo, y por eso hace falta el de inducción.

Versión:

1. **Final:** con + y −, y las delgas van sin buje para que se vean las soldaduras.

### Paso 2 · Monofásico de inducción: el campo pulsa (4 versiones)

Estator con polos salientes y bobinas, más un rotor jaula de ardilla con núcleo de chapas, barras de aluminio y anillos de cortocircuito. El campo pulsa, el rotor zumba y no arranca, y con un empujón sigue hacia ese lado. "Dos campos" muestra el campo que pulsa como la suma de dos mitades que giran en sentidos opuestos.

Versiones:

1. **Espiras (1 a 5):** una bobina; 1 espira es el motor de referencia. Con tensión fija, más espiras dan menos campo. El botón Empujón brilla mientras el rotor zumba sin arrancar.
2. **Polos, frecuencia y tensión:** 1 a 3 pares de polos (a 50 Hz dan 3000, 1500 o 1000 rpm), frecuencia en Hz y rpm reales, Vᵢ de 90 a 240 V (nominal 220 V) y velocidad de reproducción. Muestra la relación V/f y que la fuerza crece con el cuadrado de la tensión.
3. **Bobinado en ranuras:** estator real con 24 ranuras y bobinado concéntrico, con alambres, papel aislante y cuña en cada ranura. Bornera y puentes entre grupos de bobinas, en serie. El botón "Una bobina" con ‹ › muestra cada bobina sola. La jaula tiene barras inclinadas, y se puede comparar con los polos salientes.
4. **Rotor real:** paquete de chapas con agujeros girados (de ahí la inclinación de las barras), jaula de aluminio fundido con anillos y aletas, y eje con rulemanes y chavetero. Tiene vistas del rotor completo, solo la jaula y solo las chapas.

### Paso 3 · Carga y deslizamiento (1 versión)

Motor de referencia de 0,75 kW, 220 V y 50 Hz, calculado con el circuito equivalente del monofásico (teoría de los dos campos giratorios). Corriente en A, par en N·m y potencia en W. Atrás hay una polea con un freno como carga.

Valores con 1 espira (el motor de referencia), 220 V, 50 Hz y 4 polos (1500 rpm sincrónicas):

| Carga | Par de carga | Deslizamiento | Velocidad | Corriente | Potencia en el eje |
|---|---|---|---|---|---|
| 0 % | 0 N·m | ~0,1 % | 1498 rpm | 4,4 A | 0 W |
| 50 % | 2,6 N·m | 2,4 % | 1465 rpm | 4,9 A | ~390 W |
| 100 % (nominal) | 5,1 N·m | 5,1 % | 1424 rpm | 6,3 A | ~765 W |
| 150 % | 7,7 N·m | 8,7 % | 1370 rpm | 8,6 A | ~1100 W |
| Par máximo | 11,3 N·m | ~23 % | ~1150 rpm | — | — |
| Rotor bloqueado | 0 N·m (no arranca) | 100 % | 0 rpm | 25 A | 0 W |

- **Clavado:** pasando el par máximo (unos 11 N·m), el motor se frena, se para y queda consumiendo 25 A sin arrancar.
- **Rotor bloqueado:** consume 25 A y no hace fuerza, porque sin capacitor no hay par de arranque.

### Paso 4 · Capacitor permanente: el campo gira (1 versión)

El mismo motor con una bobina auxiliar a 90° y un capacitor en serie. La corriente auxiliar se adelanta unos 80°, el campo gira y el motor arranca solo. 2 polos fijos.

Versión:

1. **Bobina auxiliar:** en "Polos salientes" la auxiliar son los polos de arriba y abajo; en "Ranuras" ocupa el tercio de ranuras que quedaba vacío. Botones para sacar el capacitor (vuelve a pulsar y zumba) y para invertir el giro (da vuelta la auxiliar). Gráfico con las dos corrientes y el recorrido de la punta del campo (casi un círculo con capacitor, una línea sin él). Los deslizables de espiras, frecuencia y tensión cambian las dos bobinas juntas; el desfase queda fijo en 80°.

## Plan pendiente

1. Trifásico: tres bobinas a 120°, el campo que gira solo sin capacitor, e inversión cruzando dos fases.
2. Opciones a revisar al final: espira de sombra, motor universal y fase partida resistiva.
3. Capacitor de arranque con centrífugo.
4. Paso 4: cálculo del capacitor (µF y espiras de la auxiliar que cambian el desfase).

## Notas de física y simplificaciones

- Los puntos amarillos indican sentido y cantidad de corriente, no la velocidad real de los electrones, que avanzan fracciones de mm/s.
- Desde la v3 del paso 2 el estator se puede ver con ranuras, como en la mayoría de los motores reales. En los pasos anteriores se usan polos salientes, porque se ven más claros y el campo es equivalente.
- En los pasos 1 y 2 las magnitudes son relativas (×). En el paso 3 son valores reales de un motor típico de 0,75 kW, no de una marca en particular.
- La red en Argentina es monofásica de 220 V y 50 Hz.
