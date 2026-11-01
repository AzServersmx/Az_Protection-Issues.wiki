# Guía de permisos

## Permiso administrativo

| Nodo | Función | Valor predeterminado |
| --- | --- | --- |
| `azprotection.admin` | Entregar estandartes con `/azprotection give` y administrar la retirada | `op` |

No se necesita conceder `azprotection.admin` a todos los jugadores para que coloquen los estandartes que reciben.

## Visualización pública

Cualquier jugador puede hacer clic derecho en un estandarte de protección vinculado para consultar su perímetro verde. **No se requiere permiso especial ni ser propietario.** Esta consulta no permite modificar ni retirar la protección.

## Propiedad y retirada

Al colocar un estandarte válido, el jugador queda registrado como propietario de su región. La retirada directa del estandarte está permitida al propietario o a quien tenga `azprotection.admin`.

El plugin impide retirar primero el bloque que sostiene el estandarte protegido.

## Ejemplo con LuckPerms

Para conceder el permiso administrativo a un grupo que ya hayas definido:

```text
/lp group admin permission set azprotection.admin true
```

Este comando es de LuckPerms y presupone que existe el grupo `admin`. No se recomienda conceder el permiso a grupos públicos.

[Volver al inicio](Home)
