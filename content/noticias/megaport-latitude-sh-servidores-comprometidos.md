---
titulo: "Megaport confirma que 5 servidores de su filial Latitude.sh fueron comprometidos, con denuncias de robos de criptomonedas"
descripcion: "Latitude.sh, proveedor de servidores con validadores, pidió rotar contraseñas y claves. Algunos clientes denuncian carteras vaciadas, sin confirmar."
fecha: 2026-12-09
fuentes:
  - title: "Latitude.sh: página de estado del incidente de seguridad"
    url: "https://status.latitude.sh"
  - title: "Cointelegraph: Megaport confirms 5 Latitude.sh servers breached amid crypto theft claims"
    url: "https://cointelegraph.com/news/megaport-confirms-5-latitudesh-servers-compromised-amid-crypto-theft-reports"
relacionados:
  - title: "Seguridad en criptomonedas: cómo proteger tus fondos paso a paso"
    href: "/aprende/seguridad-cripto"
  - title: "Qué hacer si te estafan o te hackean y cómo declararlo"
    href: "/respuestas/declarar-estafa-o-hackeo"
  - title: "Clave privada: qué es y por qué no debe estar en un servidor ajeno"
    href: "/glosario#clave-privada"
---
Megaport, una empresa australiana de conectividad cotizada en la bolsa de Australia, ha confirmado que su filial Latitude.sh, proveedor de servidores dedicados, sufrió una intrusión que comprometió cinco servidores. Varios clientes aseguran que les han vaciado carteras de criptomonedas, algo que la compañía no ha confirmado. El incidente empezó el 7 de diciembre de 2026 y sigue abierto.

## Qué ha pasado

Según la cronología que publica la propia Latitude.sh en su página de estado, el 7 de diciembre a las 15:16 UTC la empresa desconectó temporalmente su API, y con ella el panel de control, la línea de comandos y el proveedor de Terraform. Esa misma noche apagó las máquinas virtuales de forma temporal, mientras los servidores físicos en funcionamiento seguían sin verse afectados.

El 8 de diciembre, a la 01:16 UTC, suspendió el acceso a las máquinas virtuales y emitió recomendaciones a los clientes: cambiar la contraseña de root, revisar las claves SSH en busca de entradas que no reconozcan, rotar los secretos guardados en sus servidores y vigilar cualquier actividad sospechosa. Horas después contrató a una empresa externa de ciberseguridad. Según la misma página, la red de Megaport siguió operativa porque funciona en sistemas separados.

El análisis forense preliminar, publicado el 9 de diciembre a las 00:35 UTC, indica que se analizaron los registros de unos 13.000 de los más de 16.000 servidores de clientes activos. De ellos, se identificaron 20 servidores físicos a los que se accedió y 5 resultaron comprometidos. Además, parece que se accedió a una base de datos interna con información limitada de clientes. Los afectados ya han sido avisados y la empresa no prevé un impacto material en sus operaciones. A las 05:47 UTC del 9 de diciembre, la API y el portal volvieron a estar en línea, con algunas funciones limitadas.

Según Cointelegraph, Megaport suspendió la negociación de sus acciones el martes 8 y la reanudó el miércoles tras presentar un comunicado a la bolsa australiana. No hemos podido abrir ese comunicado, por lo que nos basamos en la página de estado de Latitude.sh y en el resumen del medio.

## Qué significa para ti si vives en España

Las denuncias de robo son, por ahora, afirmaciones de terceros. Cointelegraph recoge que clientes de Latitude.sh dicen que se han vaciado criptomonedas de sus carteras, y que el investigador de seguridad Chaofan Shou sostiene que las pérdidas de su equipo se acercan a un millón de dólares. Megaport no ha confirmado si se han sustraído fondos. El mismo medio cita la web de Latitude.sh, que habla de unos 1.170 millones de dólares en SOL en staking con validadores alojados en su infraestructura; es una cifra de la propia empresa y no está verificada de forma independiente.

Si solo guardas tus criptomonedas en un exchange o en una cartera personal, este incidente no te afecta de forma directa: no hay indicios de que haya tocado ni a los exchanges ni a las redes de Bitcoin, Ethereum o Solana. Quien sí debería mirarlo es quien ejecuta un validador o un nodo en un servidor alquilado, o usa un servicio que lo haga, porque ahí es donde suelen vivir las claves de firma.

Si tienes algo alojado en Latitude.sh, el consejo de la propia empresa es el punto de partida: cambia contraseñas, revisa claves SSH y rota los secretos del servidor. Si algún fondo se ha movido sin tu permiso, conviene documentarlo y saber cómo declararlo: pérdidas por robo o estafa tienen un tratamiento fiscal propio y es mejor guardar las pruebas desde el primer momento.

Para el resto, la lección es práctica: una clave privada que vive en un servidor ajeno depende de la seguridad de quien lo gestiona. Un proveedor comprometido puede exponer lo que guardes allí, aunque tú hayas hecho todo bien.

## Para entenderlo

- [Seguridad en criptomonedas](/aprende/seguridad-cripto): una guía paso a paso para decidir dónde y cómo guardar tus claves y reducir riesgos como este.
- [Clave privada](/glosario#clave-privada): el concepto que explica por qué quien accede a ella puede mover tus fondos.
- [Qué hacer si te estafan o te hackean](/respuestas/declarar-estafa-o-hackeo): los pasos y el tratamiento en la declaración si pierdes fondos por un robo.
