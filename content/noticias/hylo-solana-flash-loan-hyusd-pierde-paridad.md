---
titulo: "Hylo, en Solana, pierde unos 9,9 millones de hyUSD en un ataque con préstamos relámpago"
descripcion: "Un atacante se llevó unos 5,2 millones de dólares de Hylo en 12 segundos. El protocolo de Solana está pausado y su stablecoin hyUSD perdió la paridad."
fecha: 2026-12-13
fuentes:
  - title: "The Block: 'gg no re': Hacker nets $5.2 million from Solana protocol Hylo in 12 seconds"
    url: "https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033"
  - title: "Bitcoin.com News: Solana's Hylo Protocol Hit by $5.19M Flash-Loan Exploit"
    url: "https://news.bitcoin.com/security/solanas-hylo-protocol-hit-by-5-19m-flash-loan-exploit/"
relacionados:
  - title: "DeFi: qué son las finanzas descentralizadas"
    href: "/academia/defi"
  - title: "Stablecoin: qué es y cómo funciona"
    href: "/academia/stablecoin"
  - title: "¿Cómo declaro una estafa o un hackeo de criptomonedas?"
    href: "/respuestas/declarar-estafa-o-hackeo"
---
Hylo, un protocolo de finanzas descentralizadas (DeFi) de Solana, sufrió el viernes 11 de diciembre de 2026 un ataque con préstamos relámpago que destruyó cerca de 9,86 millones de su stablecoin hyUSD. Según The Block, el atacante se quedó con unos 5,19 millones de dólares en unos 12 segundos. El protocolo está en pausa y hyUSD ha perdido su paridad con el dólar.

## Qué ha pasado

Según el relato de The Block, que se apoya en el informe preliminar de Hylo y en datos de la cadena, el ataque empezó el viernes a las 17:16 (hora de la costa este de EE. UU.) y consistió en 11 transacciones con préstamos relámpago desde una sola cartera. Un préstamo relámpago (*flash loan*) es un préstamo que se pide y se devuelve dentro de la misma operación, sin garantía previa; si no se devuelve, la operación entera se anula.

El fallo, tal como lo describe The Block, estaba en cómo Hylo valoraba su token de *staking* líquido hyloSOL. El protocolo usaba dos tipos de cambio: uno «en vivo», tomado del fondo de *staking*, y otro almacenado que solo se actualiza una vez por época de Solana, es decir, más o menos cada dos días. El atacante pidió prestados unos 322.000 SOL (cerca de 18 millones de dólares) en Kamino y Solend y envió 25.000 SOL directamente al fondo de *staking*, sin recibir hyloSOL a cambio. Eso hizo subir el tipo de cambio en vivo de unos 1,09 a unos 1,23 SOL por hyloSOL en el mismo bloque, mientras el almacenado seguía igual. La diferencia era de alrededor del 13 %.

Con esa brecha, el atacante vendió hyloSOL al protocolo al precio alto, lo recuperó al bajo mediante el token xSOL y repitió el ciclo antes de devolver los préstamos. Hylo absorbió la diferencia destruyendo hyUSD de su fondo de rendimiento, el Earn Pool. En total se destruyeron 9.863.670 hyUSD.

Según la estimación de Hylo que recoge The Block, el reparto fue este: unos 5,19 millones de dólares para el atacante, unos 2,68 millones en comisiones para el protocolo, unos 1,61 millones de valor añadido para quienes tenían hyloSOL y unos 380.000 dólares en comisiones, costes de operar e impacto en el precio. Las cámaras de garantía de cbBTC, HYPE, ZEC y ONyc no se vieron afectadas.

La respuesta de Hylo, según las dos fuentes:

- Pausó el protocolo 13 minutos después de que empezara el ataque, ya sin poder frenarlo.
- Ofreció al atacante una recompensa del 10 % si devolvía el 90 % de lo robado en 48 horas; si no, dijo que acudiría a las fuerzas de seguridad y a los exchanges centralizados vinculados a la cartera.
- Rastrea los fondos con varias empresas de seguridad; según The Block, pasaron de Solana a Ethereum en 36 transacciones de puente.

Sobre el precio de hyUSD, las fuentes no coinciden del todo: The Block lo situaba en torno a 0,72 dólares el sábado 12 a las 10:40 (hora de la costa este), y Bitcoin.com News recoge que los rastreadores de mercado registraron mínimos entre unos 0,31 y 0,81 dólares. Hylo no había dicho si compensará a los depositantes ni cuándo reabrirá.

The Block añade que una auditoría de Accretion de julio de 2026 ya advertía de que el precio almacenado podía quedarse desfasado dentro de una época y permitir que alguien extrajera valor. Según el medio, Hylo reconoció el aviso, pero no lo corrigió al considerar bajas las diferencias dentro de cada época.

## Qué significa para ti si vives en España

Si no usas Hylo ni hyUSD, este ataque no te afecta de forma directa: no se ha comprometido Solana ni el dinero de los exchanges, y el fallo estaba en el diseño de un protocolo concreto.

Si sí tenías fondos en Hylo, lo primero es mirar el estado oficial del protocolo y desconfiar de mensajes que prometan «recuperar tus fondos»: tras un ataque suelen aparecer estafas que se hacen pasar por el equipo. Nunca compartas tu frase semilla.

En el plano fiscal, perder criptomonedas por un hackeo puede considerarse una pérdida patrimonial, pero Hacienda exige justificarla. Aquí aún no se sabe qué parte se recuperará; la respuesta enlazada abajo explica el tratamiento general.

## Para entenderlo

- [DeFi](/academia/defi): explica cómo funcionan los protocolos que prestan, cambian y dan rendimientos sin intermediario, y por qué su riesgo depende del código y del diseño.
- [Stablecoin](/academia/stablecoin): aclara qué respalda a estos tokens y por qué pueden perder la paridad, como ha ocurrido con hyUSD.
- [¿Cómo declaro una estafa o un hackeo de criptomonedas?](/respuestas/declarar-estafa-o-hackeo): cómo se trata en la Renta una pérdida por robo o fraude.
