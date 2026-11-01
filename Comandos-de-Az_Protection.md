# Comandos de Az_Protection

## Entregar un estandarte

```text
/azprotection give <jugador> <tipo>
```

**Permiso:** `azprotection.admin` (por defecto, operadores).

| Tipo | Protección |
| --- | --- |
| `gratis` | Inicial — 8 × 8 |
| `nivel_1` | Común — 16 × 16 |
| `nivel_2` | Especial — 32 × 32 |
| `nivel_3` | Rara — 64 × 64 |
| `nivel_4` | Épica — 128 × 128 |
| `premium` | Leyenda — 256 × 256 |

Ejemplo:

```text
/azprotection give Steve gratis
```

El comando entrega un estandarte especial al jugador indicado; no crea una región hasta que el jugador lo coloca.

## Consultar visualmente el área

No necesitas un comando: **clic derecho con la mano principal** sobre un estandarte de protección colocado para mostrar su perímetro rojo durante unos 20 segundos. Es visible únicamente para el jugador que interactúa.

## Regiones

Las regiones nuevas usan nombres basados en la categoría y coordenadas, por ejemplo `inicial_x10_y64_z20`. Los prefijos son `inicial`, `comun`, `especial`, `rara`, `epica` y `leyenda`.

WorldGuard permite consultar las regiones con sus propios comandos, por ejemplo `/rg list`. Esos comandos pertenecen a WorldGuard, no a Az_Protection, para mas información sobre como gestionar los permisos de WorldGuard consulta su wiki oficial.

[Volver al inicio](Home)
