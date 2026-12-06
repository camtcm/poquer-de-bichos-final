# Póquer de Bichos en línea

Versión multijugador del juego de cartas Póquer de Bichos, hecha en Scala para el proyecto
final de Lenguajes de Programación. Se juega desde el navegador, de 4 a 6 personas por sala,
con chat de texto y de voz.

## Requisitos

- Java 21 o superior
- sbt

## Ejecutar en local

Desde la carpeta del proyecto:

```bash
sbt run
```

La primera vez tarda un poco porque descarga las dependencias. Cuando aparezca
`Póquer de Bichos listo en http://localhost:8080`, abrir esa dirección en el navegador.
Para probar con varios jugadores en la misma computadora, abrir una pestaña por jugador.

El servidor usa el puerto 8080. Para cambiarlo:

macOS / Linux:

```bash
PORT=9000 sbt run
```

Windows (Símbolo del sistema, `cmd`):

```bat
set PORT=9000
sbt run
```

El servidor debe iniciarse desde la carpeta del proyecto para que encuentre `web/`.

Para detenerlo, pulsar `Ctrl+C`.

## Jugar

1. Escribir un nombre y pulsar **Crear sala**.
2. Compartir el código de 4 letras o el enlace de invitación.
3. Los demás entran con el código o el enlace, ponen su nombre y pulsan **Unirse**.
4. En la sala de espera, el anfitrión elige el **tiempo por turno** (15 s, 30 s, 60 s o sin límite).
5. Con 4 a 6 jugadores, el anfitrión pulsa **Iniciar partida**.

Si a alguien se le acaba el tiempo, el servidor juega por esa persona. Ofrece su primera carta al
siguiente diciendo la verdad, le cree a quien le ofreció la carta o la pasa sin cambiar lo que se dice.

Para hablar, pulsar **Unirse a la voz** (abajo a la izquierda). El navegador solo permite usar el
micrófono en `localhost` o con HTTPS.

## Publicar en Render

El repositorio incluye `Dockerfile` y `render.yaml`. En Render, crear un **Blueprint** con este
repositorio. Render compila el proyecto con el `Dockerfile` y asigna el puerto solo.
