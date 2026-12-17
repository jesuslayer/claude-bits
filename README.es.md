[English](README.md) | **Español**

# Claude Bits

Plataformas 8 bits en un solo archivo, con Claude (la estrella terracota) de protagonista.
Funciona sin internet y sin instalar nada: abre `index.html` en cualquier navegador.
Se puede pasar por USB o Telegram a otra PC y corre igual. El récord se guarda en cada navegador.

## ¿Quién puede usarlo?

Cualquiera. Solo necesitas un navegador (Chrome, Edge, Firefox o Safari), en computadora o
en celular. No hay que instalar nada, no necesita internet y no envía datos a ningún sitio.
**Nivel: básico.**

## Controles

| Acción | Teclado | Celular |
|---|---|---|
| Mover | Flechas o A/D | Botones izquierda/derecha |
| Saltar (mantener = más alto) | Espacio, flecha arriba o W | Botón SALTAR |
| Correr | Shift | Botón CORRER |
| Pausa | P o Esc | Botón Pausa |
| Sonido | M | Botón Sonido |

## El juego

- Enemigos: gotas de agua (se aplastan saltándoles encima) y chispas eléctricas (no se tocan, se esquivan).
- Bloques `?` con chips dorados, ladrillos que se rompen desde abajo, pozos y pilares de cable.
- La meta es el conector de cable al final del nivel. El tiempo que sobra se convierte en puntos.
- 3 vidas, 300 segundos por nivel.

## Agregar niveles

Los niveles están al final de `index.html`, en el array `LEVELS`. Cada nivel es un objeto
`{name:'1-2', time:300, map:[...]}` donde `map` son 14 líneas de texto del mismo ancho.
Hay una leyenda de caracteres en un comentario justo encima del array:

```
' ' aire        '#' suelo/bloque sólido    '=' plataforma flotante
'?' bloque chip  'B' ladrillo               'C' chip suelto
'P' pilar cable  'w' gota de agua           'z' chispa horizontal
'Z' chispa vertical  'S' inicio             'E' conector (meta)   '_' pozo
```

Las dos primeras filas quedan detrás del marcador: déjalas vacías.
Copia el nivel 1-1, cámbiale el nombre y el mapa, y ya aparece después del anterior.

## Aviso

Proyecto de fans, sin fines comerciales. No está afiliado, patrocinado ni respaldado por
Anthropic. "Claude" es una marca de Anthropic, y aquí se usa solo como homenaje.
Todos los gráficos y sonidos están dibujados y generados por código en este mismo archivo.

## Licencia

El código se publica bajo licencia [MIT](LICENSE). La licencia no da ningún derecho sobre
la marca "Claude".
