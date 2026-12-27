---
titulo: "Utexo, respaldada por Tether, registra USDT en la red de Bitcoin con el protocolo RGB, aún sin monedas en circulación"
descripcion: "Utexo registró el 23 de diciembre un USDT sobre Bitcoin con RGB. Todavía no se puede acuñar en mainnet: las pruebas siguen en signet."
fecha: 2026-12-27
fuentes:
  - title: "Utexo: documentación de USDT on Bitcoin"
    url: "https://docs.utexo.com/usdt-on-bitcoin/overview"
  - title: "Utexo: conceptos de RGB"
    url: "https://docs.utexo.com/getting-started/rgb-concepts.md"
  - title: "CriptoNoticias: Tether lleva USDT a la red principal de Bitcoin con un nuevo protocolo"
    url: "https://www.criptonoticias.com/tecnologia/tether-lleva-usdt-red-principal-bitcoin-nuevo-protocolo/"
relacionados:
  - title: "USDT (Tether): qué es y cómo funciona"
    href: "/academia/usdt"
  - title: "Bridges: cómo se mueven los activos entre blockchains"
    href: "/academia/bridges"
  - title: "Wallet: qué es y qué tipos hay"
    href: "/academia/wallet"
---
Utexo, una empresa respaldada por Tether, registró el 23 de diciembre de 2026 una versión de USDT en la red principal de Bitcoin, basada en el protocolo RGB. Se trata de un primer paso técnico: el activo existe como registro, pero todavía no hay ni una unidad en circulación y la acuñación en mainnet no está abierta.

## Qué ha pasado

Según la documentación de Utexo, el activo, identificado con el ticker USDTBitcoin, se emitió el 23 de diciembre con una oferta de cero unidades. Esto significa que el identificador ya existe en Bitcoin, pero nadie puede aún crear ni recibir esos tokens. La propia documentación aclara que la acuñación en mainnet todavía no está habilitada y que, mientras tanto, la herramienta de emisión funciona en un entorno de pruebas (signet) con un activo distinto.

El diseño funciona como un puente. Según Utexo, el USDT sobre Bitcoin se crea cuando se bloquea USDT0 en la red Arbitrum, y al quemar el token en Bitcoin se libera ese USDT0. Los depósitos pueden llegar desde Ethereum, Polygon PoS, Plasma o Tron. CriptoNoticias añade, a partir de la información de Utexo, que cada depósito lo verifica un firmante protegido por un entorno aislado de AWS (Nitro Enclave) y que los retiros se liberan mediante un quórum de firmantes independientes.

RGB no es una cadena distinta: es un protocolo que se apoya en Bitcoin. Su documentación explica que no existe un libro mayor global de saldos. El estado de cada activo lo guardan las partes de la transferencia, y Bitcoin solo registra un compromiso criptográfico de cada movimiento. La wallet que recibe valida por sí misma el historial del activo, lo que se conoce como validación en el cliente.

Según CriptoNoticias, Utexo había aplazado un lanzamiento comercial previsto para noviembre a la espera de integraciones con exchanges y wallets. El medio cita a un cofundador de la empresa, que menciona a Gate como uno de los primeros exchanges que habilitarían depósitos y retiros, y señala pruebas con UniSat, Trust Wallet, BingX y GSR. La integración con Lightning Network se prevé para el primer trimestre de 2027. La documentación de RGB advierte, sin embargo, que los pagos con RGB en Lightning están en desarrollo y solo se recomiendan para pruebas experimentales.

## Qué significa para ti si vives en España

Hoy, en la práctica, nada cambia: no hay USDT sobre Bitcoin que puedas comprar, enviar ni guardar, y los ahorros que tengas en USDT en otras redes no se ven afectados.

Cuando el sistema esté activo, convendrá tener presentes varias cautelas que la propia documentación señala. La primera es identificar el activo siempre por su identificador (asset ID) y no por su nombre: cualquiera puede emitir otro activo RGB con el mismo ticker, lo que abre la puerta a falsificaciones y estafas. La segunda es que las wallets RGB guardan el estado en la propia aplicación, por lo que perder la copia de seguridad implica perder el acceso a esos saldos. Y la tercera es que el token depende de un puente: su respaldo está bloqueado en Arbitrum y su emisión depende de firmantes, así que tiene riesgos distintos de los de tener USDT directamente en una red habitual.

Las fuentes consultadas no detallan en qué plataformas reguladas en España estará disponible. Conviene esperar a que el exchange que uses lo anuncie oficialmente y no fiarse de enlaces o mensajes que ofrezcan «el nuevo USDT en Bitcoin» antes de tiempo.

En cuanto a la Renta, este anuncio no crea ninguna obligación. Cuando haya operaciones reales, cambiar este token por euros u otras criptomonedas seguirá las reglas generales de tributación de las stablecoins.

## Para entenderlo

- [USDT (Tether): qué es y cómo funciona](/academia/usdt): para saber cómo mantiene su valor una stablecoin y quién la emite.
- [Bridges: cómo se mueven los activos entre blockchains](/academia/bridges): explica el mecanismo de bloquear un activo en una red y representarlo en otra, y sus riesgos.
- [Wallet: qué es y qué tipos hay](/academia/wallet): por qué la custodia y las copias de seguridad importan, sobre todo en RGB, donde la wallet guarda el estado.
