---
titulo: "Un ataque al puente doge.gay acuña tokens DOGE falsos y se lleva unos 5 millones de dólares"
descripcion: "Un atacante creó una cantidad enorme de DOGE envueltos sin respaldo en Ethereum y BNB Chain y retiró unos 40 millones de DOGE reales del puente doge.gay."
fecha: 2026-12-21
fuentes:
  - title: "The Block: Attacker mints two septillion fake DOGE on doge.gay bridge, walks off with $5 million"
    url: "https://www.theblock.co/news/defi/2026-12-20-attacker-mints-two-septillion-fake-doge-on-doge-gay-bridge-walks-off-with-5-million-456245"
relacionados:
  - title: "Bridges: cómo se mueven los tokens entre blockchains"
    href: "/academia/bridges"
  - title: "Wrapped token en el glosario"
    href: "/glosario#wrapped-token"
  - title: "¿Cómo declaro una estafa o un hackeo de criptomonedas?"
    href: "/respuestas/declarar-estafa-o-hackeo"
---
El domingo 20 de diciembre de 2026, un atacante aprovechó un fallo en doge.gay, un puente de terceros para Dogecoin, y creó una cantidad enorme de DOGE «envueltos» sin respaldo en las redes Ethereum y BNB Chain. Según The Block, vendió buena parte de ellos y retiró además unos 40 millones de DOGE reales del puente. El medio calcula que el botín ronda los 4,9 millones de dólares. La propia red de Dogecoin no muestra señales de haber sido comprometida.

## Qué ha pasado

Un puente (*bridge*) permite depositar una criptomoneda en una cadena y recibir a cambio un token «envuelto» (*wrapped*) en otra. En teoría, cada token envuelto tiene detrás una moneda real bloqueada en el puente. En este caso, esa garantía se rompió: el atacante consiguió emitir tokens sin que hubiera nada depositado.

Según The Block, que se apoya en datos de la cadena y en herramientas de seguimiento como Etherscan, BscScan y Arkham Intelligence, la secuencia fue esta (hora de la costa este de EE. UU.):

- A las 9:49, el atacante acuñó 100 millones de DOGE en BNB Chain y los devolvió al puente en cinco lotes.
- A las 9:50, acuñó cerca de un septillón (un 1 seguido de 24 ceros) de tokens en Ethereum y, seis segundos después, otro tanto en BNB Chain.
- En unos tres minutos vendió 100.000 millones de esos tokens a través de UniswapX por 1.353 ETH, unos 2,1 millones de dólares. Poco después vendió un billón más en BNB Chain por 1.846 BNB, unos 835.000 dólares.
- Hacia las 9:55, carteras vinculadas al puente enviaron 20 millones de DOGE reales, dos veces, a una nueva dirección de Dogecoin. En total fueron 40 millones de DOGE, que The Block valora en unos 2 millones de dólares.
- Por la tarde, la mitad de esos DOGE pasó por una dirección que Arkham etiqueta como ChangeNOW, un servicio de intercambio, y fue reenviada minutos después.

La firma de seguridad Blockaid, citada por The Block, cifra lo obtenido en unos 2,08 millones de dólares si solo se cuenta la venta en Ethereum. La diferencia con los 4,9 millones del medio viene de sumar la venta en BNB Chain y los DOGE retirados. Las dos carteras principales del puente conservan unos 8,8 millones de DOGE, cerca de 437.000 dólares.

Sobre la causa, The Block explica que el contrato solo acuña tokens cuando recibe una petición firmada por una cartera autorizada. Las peticiones del atacante llevaban firmas válidas, así que o tenía acceso a una de las claves de firma del puente o encontró otra forma de que el sistema aprobara las emisiones. El atacante no está identificado. The Block contactó con doge.gay y no recoge respuesta. También menciona otros ataques recientes a puentes con tokens sin respaldo, entre ellos el de Gala Games, de unos 4,5 millones de dólares, el viernes anterior.

## Qué significa para ti si vives en España

Si solo tienes DOGE en un exchange autorizado o en una cartera propia, y no has usado este puente, esta noticia no cambia nada en la práctica: los DOGE de la red de Dogecoin siguen siendo los que eran. El problema está en los tokens envueltos que emitía este puente y en quien los tuviera depositados en él.

Si usaste doge.gay o tienes DOGE envueltos en Ethereum o BNB Chain, conviene saber que su valor depende por completo del respaldo que haya en el puente, y ese respaldo ha quedado dañado. The Block no indica si el puente está pausado ni si habrá compensaciones, así que no hay una fecha ni una vía de recuperación que podamos confirmar.

Para la Renta, una pérdida por un ataque o una estafa no se trata como una venta cualquiera. Cómo se declara depende de tu caso, y tienes una explicación general en la respuesta enlazada abajo. Si te afecta, guarda las transacciones y las capturas de las direcciones implicadas, y consulta a un asesor fiscal.

Una regla de seguridad útil: cuando puedas, retira o compra directamente en la red que necesitas y evita puentes poco conocidos. Un puente es un punto único de fallo, y un atacante que consigue sus claves puede emitir tokens que no valen nada.

## Para entenderlo

- [Bridges](/academia/bridges): explica cómo funcionan los puentes y por qué concentran tanto riesgo, lo necesario para entender qué se rompió aquí.
- [Wrapped token](/glosario#wrapped-token): define qué es un token envuelto y de qué depende que valga lo que dice valer.
- [¿Cómo declaro una estafa o un hackeo?](/respuestas/declarar-estafa-o-hackeo): resume cómo tratar en la Renta una pérdida por un ataque o fraude.
