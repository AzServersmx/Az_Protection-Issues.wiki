# Instalación

## Requisitos

- Servidor **Paper** compatible.
- **WorldEdit** y **WorldGuard** instalados y habilitados: dependencias obligatorias.
- Entorno probado: **Paper 26.3**, **Java 25**, **WorldEdit 7.4.6** y **WorldGuard 7.0.20**.

LuckPerms es opcional para gestionar permisos con mayor comodidad. EssentialsX, Vault y EconomyShopGUI no son dependencias de Az_Protection.

## Pasos

1. Detén el servidor con `stop` y realiza una copia de seguridad del mundo y los datos de WorldGuard.
2. Instala las versiones compatibles de WorldEdit y WorldGuard.
3. Coloca **un único** archivo JAR de Az_Protection 1.0.0 en `plugins/`. Elimina JAR anteriores del mismo plugin.
4. Inicia el servidor.
5. Confirma que la consola indique que Az_Protection se inició correctamente y que WorldGuard esté habilitado.
6. Como operador, ejecuta `/azprotection give <tu_jugador> gratis` y coloca el estandarte sobre el suelo en un área libre.

## Comprobación del contorno

Después de colocar una protección Inicial, haz clic derecho sobre el estandarte con la mano principal. Debe aparecer un contorno verde horizontal durante aproximadamente 10 segundos, sin modificar bloques. Esta función forma parte de **Az_Protection 1.0.0**.

## Consideraciones

Las protecciones no pueden superponerse con regiones preexistentes. Los estandartes de pared no crean regiones. Evita eliminar manualmente regiones vinculadas sin revisar antes su estandarte y propietario.

[Volver al inicio](Home)
