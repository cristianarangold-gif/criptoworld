---
titulo: "Ethereum pausará las penalizaciones automáticas a validadores el 7 de enero por el riesgo de la IA"
descripcion: "Ethereum desactivará de forma temporal el slashing por votos contradictorios. Quien gestione un nodo debe actualizar antes del 7 de enero."
fecha: 2026-12-30
fuentes:
  - title: "Ethereum Foundation: actualización de la capa de consenso del 7 de enero de 2027 (blog oficial, 29 de diciembre de 2026)"
    url: "https://blog.ethereum.org/2026/12/29/cl-upgrade-jan727"
  - title: "EIP-8560: desactivación temporal del slashing de attesters"
    url: "https://eips.ethereum.org/EIPS/eip-8560"
  - title: "Cointelegraph: Ethereum to pause attester slashing amid AI security concerns"
    url: "https://cointelegraph.com/news/ethereum-to-pause-attester-slashing-over-ai-security-concerns"
relacionados:
  - title: "Staking: qué es y cómo funciona"
    href: "/academia/staking"
  - title: "Slashing en el glosario"
    href: "/glosario#slashing"
  - title: "Ethereum: qué es y cómo funciona"
    href: "/academia/ethereum"
---
La Ethereum Foundation anunció el 29 de diciembre de 2026 en su blog oficial una actualización de la capa de consenso de Ethereum que se activará el 7 de enero de 2027. Su efecto es desactivar de forma temporal una de las penalizaciones automáticas que sufren los validadores. Los desarrolladores lo plantean como una medida de precaución ante los avances de la inteligencia artificial, no como señal de que la red esté rota. Si usas Ethereum, no tienes que hacer nada; quien tiene que actuar es quien gestiona un nodo o un validador.

## Qué ha pasado

Según la entrada de la fundación, a partir de la época 501.248 de la red principal (el 7 de enero de 2027, hacia las 06:27 UTC) los nodos actualizados rechazarán cualquier bloque que contenga un «attester slashing». Es la penalización que se impone a los validadores que firman votos contradictorios sobre el estado de la cadena. Las penalizaciones a quien propone dos bloques distintos, llamadas «proposer slashings», siguen activas.

La razón está en el EIP-8560, la propuesta técnica que recoge el cambio. Ethereum agrupa las firmas de muchos validadores en una sola firma agregada. Según el texto, desde el EIP-7549 una única prueba puede abarcar hasta 131.072 validadores, y el esfuerzo de falsificarla no crece con el número de validadores afectados. Si alguien lograra falsificar esa firma, ya fuera por un avance criptográfico o por un ordenador cuántico, podría provocar el castigo de una parte enorme de los validadores a la vez. El propio EIP añade que penalizar a más de un tercio del total apostado detendría la finalización de bloques en la red.

La Ethereum Foundation explica que los desarrolladores temen que modelos de IA futuros puedan llegar a falsificar esa firma, y que la pausa es una precaución mientras Ethereum migra hacia firmas resistentes a la computación cuántica. La entrada insiste en que esto no significa que el sistema de firmas actual (BLS) esté roto. La fundación espera que las penalizaciones vuelvan en el primer trimestre de 2027, cuando los validadores pasen a esos nuevos esquemas de firma.

Hay una contrapartida, que la propia fundación reconoce: mientras dure la pausa se pierde un elemento disuasorio económico contra los votos contradictorios. La entrada señala que la cantidad de ETH necesaria para finalizar dos puntos de control en conflicto no cambia, y que, si hiciera falta, la gobernanza de la red podría imponer el castigo mediante una bifurcación social. Para que la regla se aplique con seguridad, validadores que representen la mayoría del ETH apostado deben actualizar.

Los operadores de nodos de consenso tienen de plazo hasta el 7 de enero de 2027 a las 06:27:35 UTC (slot 16.039.936). Quien quiera validar debe actualizar tanto el nodo de baliza como el cliente validador. Quien no lo haga corre el riesgo de que su nodo incluya una penalización en un bloque que proponga: los nodos actualizados lo rechazarán y podría perder esa oportunidad de proponer. Las redes de prueba Hoodi y Sepolia lo activarán poco después. Los clientes de ejecución solo necesitan actualizarse si incluyen un cliente de consenso. Glamsterdam, la siguiente gran actualización, sigue prevista para el 26 de enero de 2027 y tendrá su propio anuncio.

## Qué significa para ti si vives en España

Si solo tienes ETH en un monedero o en un exchange, la fundación indica que los usuarios corrientes no necesitan actuar y que la criptografía de las cuentas individuales no cambia. Tus fondos, tus direcciones y tus transacciones siguen igual.

Si haces staking a través de una plataforma, es ella quien mantiene los nodos y quien debe actualizar. La pausa no suprime los riesgos del staking, pero sí deja inactiva durante unas semanas una de las causas de pérdida de fondos por penalización. Conviene revisar qué comunica tu proveedor sobre la actualización y sobre sus condiciones, y no dar por hecho que lo gestionará sin avisarte.

Si montas tu propio nodo o validador en casa, esta es la parte que sí te afecta: actualiza el cliente de consenso antes de la fecha límite. No hay ninguna novedad fiscal en este anuncio. Las recompensas de staking se tratan como en cualquier otro ejercicio, y tienes los detalles en [cómo tributa el staking](/respuestas/tributacion-staking).

## Para entenderlo

- [Staking: qué es y cómo funciona](/academia/staking): explica cómo se bloquean criptomonedas para asegurar una red y por qué existen las penalizaciones.
- [Slashing en el glosario](/glosario#slashing): define en una frase la penalización que Ethereum va a pausar.
- [Ethereum: qué es y cómo funciona](/academia/ethereum): da el contexto de la red sobre la que se hace este cambio.
