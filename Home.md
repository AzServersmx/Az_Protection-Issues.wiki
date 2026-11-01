# Az_Protection — Wiki oficial

**Az_Protection 1.0.0** es un plugin de AZ Servers para proteger terrenos de Minecraft mediante estandartes especiales. Coloca un estandarte sobre el suelo y se creará una región de WorldGuard vinculada a él.
![alt](https://raw.githubusercontent.com/AzServersmx/Az_Protection-Issues/refs/heads/main/Az_Protection_%20Protección%20de%20zonas.png)
## Documentación

- [Instalación](Instalación)
- [Comandos de Az_Protection](Comandos-de-Az_Protection)
- [Guía de permisos](Guía-de-permisos)
- [Solución de problemas](Solución-de-problemas)

## Tipos de protección

| Estandarte | ID de comando | Área horizontal |
| --- | --- | --- |
| Inicial | `gratis` | 8 × 8 |
| Común | `nivel_1` | 16 × 16 |
| Especial | `nivel_2` | 32 × 32 |
| Rara | `nivel_3` | 64 × 64 |
| Épica | `nivel_4` | 128 × 128 |
| Leyenda | `premium` | 256 × 256 |

Todas las regiones abarcan la altura completa del mundo. El estandarte debe colocarse de pie sobre un bloque, no en una pared. No puede superponerse con otra región existente.

## Visualizar los límites de una protección

Haz **clic derecho con la mano principal** sobre un estandarte de Az_Protection ya colocado. Verás un **contorno horizontal verde** con partículas que señala los límites de su región durante aproximadamente **10 segundos**. No necesitas ser el propietario para verlo. La visualización no cambia bloques ni regiones.

El contorno se muestra a una sola altura, un bloque por encima de la base del estandarte; no crea paredes ni columnas. En protecciones grandes, la distancia de renderizado y el terreno pueden impedir ver todo el borde desde un único punto.

## Uso básico

1. Un administrador entrega el estandarte con `/azprotection give <jugador> <tipo>`.
2. El jugador lo coloca sobre el suelo en un área disponible.
3. Az_Protection crea la región y asigna como propietario al jugador que colocó el estandarte.
4. El propietario puede retirar el estandarte directamente para eliminar la región. En supervivencia recupera un estandarte reutilizable.

## Compatibilidad y soporte

Probado en Paper 26.3 con Java 25, WorldGuard 7.0.20 y WorldEdit 7.4.6. Esto no implica compatibilidad garantizada con todas las versiones.

Proyecto de **AZ Servers**. Para reportar problemas, utiliza [GitHub Issues](https://github.com/AzServersmx/Az_Protection-Issues/issues).

> Ante un cierre inesperado del servidor, revisa que las protecciones y sus regiones sigan vinculadas correctamente.
