# Solución de problemas

## No puedo colocar un estandarte

Comprueba que sea un estandarte especial entregado por Az_Protection y que se coloque **de pie sobre el suelo**, no en una pared. Revisa también que el área completa de la nueva protección no se superponga con ninguna región de WorldGuard.

## No se crea una región

Comprueba que WorldEdit y WorldGuard estén habilitados. Revisa la consola por si hay errores de guardado o acceso a los datos de regiones. Una colocación rechazada no debería consumir el estandarte en supervivencia.

## No veo el contorno verde

Haz clic derecho con la **mano principal** sobre un estandarte especial **ya colocado**. Los estandartes normales no muestran perímetro. El efecto dura unos 10 segundos y solo lo ve quien hace clic. Revisa distancia de partículas, configuración gráfica, terreno y distancia de renderizado; en regiones grandes puede no verse todo desde el centro. Si la región ya no existe o se perdió el vínculo, la visualización no puede continuar.

## No puedo retirar un estandarte

Solo el propietario de la región vinculada o un administrador con `azprotection.admin` puede retirarlo. Rompe directamente el estandarte, no el bloque que lo sostiene.

## ¿Qué ocurre al retirarlo?

En supervivencia, la retirada válida elimina la región y deja caer **un estandarte reutilizable**. En creativo no se genera un objeto adicional.

## Reinicios inesperados y regiones sin estandarte

Si el servidor se apaga inesperadamente durante una operación, podría ser necesario revisar manualmente la protección y su región.

Si encuentras una región sin estandarte, o un estandarte sin región:

1. Conserva una copia de seguridad.
2. Anota el **mundo**, el **ID exacto de la región** y las **coordenadas**.
3. Revisa los registros del servidor.
4. No elimines regiones por prefijo ni borres regiones ajenas; solicita ayuda para revisar el caso individualmente.

## Cómo reportar un problema

Incluye la versión de Paper, Java, WorldGuard, WorldEdit y Az_Protection; los pasos para reproducirlo y el fragmento relevante del registro, sin compartir datos privados.

[Volver al inicio](Home)
