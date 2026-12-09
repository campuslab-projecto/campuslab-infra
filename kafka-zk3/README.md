# CampusLab EP5 - Kafka con 3 ZooKeeper y 3 brokers

## Objetivo

Preparar una infraestructura Kafka basada en Docker Compose,
con tres servidores ZooKeeper, tres brokers Kafka y Kafka UI.

Esta configuracion corresponde a la preparacion de la EFT
de Desarrollo Cloud Native I.

## Archivos

- docker-compose.yml: configuracion base.
- docker-compose.aws.yml: configuracion complementaria AWS.
- docker-compose.zookeeper-3nodes.yml: tres servidores ZooKeeper
  y almacenamiento independiente.
- docker-compose.zookeeper-dependencies.yml: dependencias de
  arranque de los tres brokers hacia los tres ZooKeeper.

Los cuatro archivos deben utilizarse conjuntamente.

## Topologia

ZooKeeper:
- zookeeper (ID 1)
- zookeeper2 (ID 2)
- zookeeper3 (ID 3)

Kafka:
- kafka1 (broker ID 1)
- kafka2 (broker ID 2)
- kafka3 (broker ID 3)

Interfaz:
- Kafka UI

## Puertos definidos

Kafka 1: 19092 hacia 9092.
Kafka 2: 19093 hacia 9092.
Kafka 3: 19094 hacia 9092.
Kafka UI: 8088 hacia 8080, ligado a localhost.

Las publicaciones de Kafka utilizan AWS_KAFKA_PRIVATE_IP.
La variable debe corresponder a una direccion existente
en el host de despliegue y accesible para sus clientes.

Los brokers tambien anuncian listeners INTERNAL
en el puerto 29092 dentro de la red Docker.

## Validacion estatica

Se verifico con Docker Compose:

- Tres ZooKeeper y tres brokers declarados.
- IDs ZooKeeper independientes.
- Tres conexiones ZooKeeper por broker.
- Dependencias de arranque hacia los tres ZooKeeper.
- Volumenes independientes.
- Listeners INTERNAL y EXTERNAL configurados.
- Puertos externos diferenciados.
- Ausencia de bind mounts y contextos build externos.

La validacion se realizo sin ejecutar este nuevo conjunto.

## Ejemplo de validacion sin levantar contenedores

Desde esta carpeta:

```powershell
docker compose `
  -f docker-compose.yml `
  -f docker-compose.aws.yml `
  -f docker-compose.zookeeper-3nodes.yml `
  -f docker-compose.zookeeper-dependencies.yml `
  config --no-interpolate --quiet
```

Esta comprobacion revisa la estructura Compose.
No sustituye las variables obligatorias de despliegue.

## Validaciones pendientes

- Verificar quorum y estado de los tres ZooKeeper.
- Comprobar arranque y registro de los tres brokers.
- Comprobar disponibilidad de Kafka UI.
- Verificar produccion, consumo y replicacion Kafka.
- Validar red, direccion IP privada y seguridad en EC2.
- Comprobar despliegue AWS con las variables reales.

## Precauciones

No utilizar la version experimental defectuosa
docker-compose.zookeeper-3nodes-v2.yml.

No ejecutar este conjunto sobre servicios existentes
sin revisar puertos, redes y recursos disponibles.

La dependencia service_started solo garantiza
que Docker haya iniciado los contenedores,
no que el quorum ZooKeeper este listo.

Esta configuracion no debe presentarse como
un despliegue AWS ejecutado ni como prueba
de funcionamiento de produccion.
