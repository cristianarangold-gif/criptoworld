---
titulo: "La Ethereum Foundation pide tratar la curva BN254 como insegura y aconseja a los usuarios de Tornado Cash retirar sus fondos"
descripcion: "La Ethereum Foundation avisa de que BN254, curva de Tornado Cash y otros sistemas ZK, ya no es de fiar. Ethereum y las wallets normales no se ven afectados."
fecha: 2026-12-07
fuentes:
  - title: "Ethereum Foundation: A security warning about the BN254 curve (blog oficial, 6 de diciembre de 2026)"
    url: "https://blog.ethereum.org/2026/12/06/bn254-security-warning"
  - title: "Cointelegraph: Cryptography behind Tornado Cash can 'no longer be trusted', EF says"
    url: "https://cointelegraph.com/news/cryptography-behind-tornado-cash-can-no-longer-be-trusted-ef-says"
relacionados:
  - title: "Seguridad cripto: cómo proteger tus criptomonedas"
    href: "/aprende/seguridad-cripto"
  - title: "Estafas cripto: cómo reconocerlas antes de caer"
    href: "/aprende/estafas-cripto"
  - title: "Smart contracts: qué son y cómo funcionan"
    href: "/academia/smart-contracts"
---
La Ethereum Foundation publicó el 6 de diciembre de 2026 un aviso de seguridad en el que sus investigadores Justin Drake y Antonio Sanso piden tratar la curva elíptica BN254 como insegura, incluso frente a atacantes con ordenadores convencionales. Esa curva sostiene las pruebas de conocimiento cero de Tornado Cash y de otros sistemas de privacidad, y la fundación recomienda a quien tenga fondos allí que los retire con calma en las próximas semanas. El aviso aclara que la red Ethereum no corre peligro, y la advertencia ha generado debate entre criptógrafos.

## Qué ha pasado

El aviso se titula «A security warning about the BN254 curve» y está publicado en el blog oficial de la Ethereum Foundation, en su categoría de seguridad. Según el texto, BN254 «debe tratarse ahora como insegura», también frente a atacantes clásicos, es decir, sin necesidad de ordenadores cuánticos. BN254 es una curva elíptica, una pieza matemática que permite verificar un tipo de pruebas criptográficas llamadas SNARK. Ethereum la incorporó en 2017 mediante un precompilado, una función ya integrada en la red, y desde entonces la usan muchos proyectos de conocimiento cero.

El riesgo que describe la fundación es que un atacante pudiera fabricar pruebas falsas. En el caso de Tornado Cash, eso permitiría retirar fondos que nadie depositó. Según Cointelegraph, Drake advirtió de que existe una «posibilidad material» de que vaciar el protocolo con una sola prueba falsa cueste mucho menos en potencia de cálculo que el dinero que protege. Cointelegraph cita datos de DefiLlama que sitúan el valor bloqueado en Tornado Cash en unos 480 millones de dólares en el momento de escribir su artículo.

El aviso no explica con detalle cómo se rompería la curva ni da una fecha límite: habla de retirar los fondos «con calma» a lo largo de «las próximas semanas» y de no precipitarse. Pide que cada retirada se haga hacia una wallet que controle el propio usuario, y recuerda que cada depósito requiere una transacción de retirada. Además de Tornado Cash, nombra a RAILGUN y Privacy Pools como sistemas que dependen de BN254 e indica a sus usuarios que sigan las indicaciones de esas aplicaciones. A los operadores de rollups, puentes y aplicaciones que usen pruebas BN254 les pide revisar sus defensas adicionales.

La fundación subraya qué no está afectado: Ethereum en su capa base «no está en riesgo», el ETH y los tokens que están en wallets normales no necesitan ninguna acción y la mayoría de las aplicaciones de Ethereum siguen sin verse afectadas.

También hay matices. Según Cointelegraph, Vitalik Buterin señaló que el aviso no se basa en un ataque nuevo ni en conocimiento directo de supuestos avances secretos. Buterin estima que la seguridad de BN254 ya había bajado a unos 78 bits antes de cualquier criptoanálisis nuevo, y que, si se confirmaran los rumores, podría caer hasta unos 60 bits. Su conclusión es que la curva probablemente es segura «para cambio suelto», pero rompible a un coste muy alto. Otros criptógrafos discrepan: Charles Guillemet sostiene que la estimación de 78 bits se apoya en investigación aún sin revisar por pares y que ignora las enormes necesidades de memoria de un ataque así. Hasta ahora no se ha comunicado ningún robo ni ninguna prueba falsa real.

## Qué significa para ti si vives en España

Si no usas Tornado Cash, RAILGUN, Privacy Pools ni otra herramienta de privacidad basada en BN254, la propia fundación dice que no tienes que hacer nada. Tus ETH y tus tokens en una wallet o en un exchange normal no se ven afectados por este aviso.

Si tienes fondos en alguno de esos sistemas, la recomendación oficial es retirarlos sin prisas, a una dirección que controles tú, y no compartir nunca la «nota» del depósito, que es la clave de acceso a ese dinero. Ninguna entidad legítima te la pedirá.

El riesgo práctico más inmediato para la mayoría de la gente es otro: las estafas. La propia fundación avisa de que aparecerán webs falsas y falsos servicios de «recuperación de fondos». Conviene entrar a cualquier herramienta solo desde un enlace que ya conocías y desconfiar de mensajes que te empujen a actuar con urgencia. Si has sido víctima de un fraude, la guía de la web explica cómo reaccionar y denunciar.

Este artículo no entra en la fiscalidad ni en el estatus legal de estas herramientas, porque la fuente primaria no los trata. Si tienes dudas sobre cómo declarar movimientos con ellas, consulta a un asesor fiscal.

## Para entenderlo

- [Seguridad cripto: cómo proteger tus criptomonedas](/aprende/seguridad-cripto): explica cómo custodiar tus claves y por qué una nota o una frase semilla nunca se comparte.
- [Estafas cripto: cómo reconocerlas antes de caer](/aprende/estafas-cripto): sirve para detectar las webs y los servicios de recuperación falsos que suelen aparecer tras avisos como este.
- [Smart contracts: qué son y cómo funcionan](/academia/smart-contracts): ayuda a entender qué es un protocolo como Tornado Cash, que funciona mediante contratos inteligentes en Ethereum.
