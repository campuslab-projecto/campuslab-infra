# CampusLab - Cluster RabbitMQ

## 1. Objetivo

Implementar un cluster RabbitMQ de tres nodos utilizando Docker
Compose para la Evaluacion Final Transversal de Desarrollo Cloud Native I.

## 2. Arquitectura

El cluster esta compuesto por tres nodos RabbitMQ:

| Nodo | Contenedor | Identidad RabbitMQ |
|---|---|---|
| Principal | campuslab-rabbitmq | rabbit@a5116f53562a |
| Secundario 1 | campuslab-rabbit2 | rabbit@campuslab-rabbit2 |
| Secundario 2 | campuslab-rabbit3 | rabbit@campuslab-rabbit3 |

Version utilizada: RabbitMQ 3.13.7.

Los nodos se comunican mediante la red Docker:

campuslab-infra-main_default

## 3. Persistencia

Cada nodo dispone de almacenamiento independiente:

- campuslab-infra-main_rabbitmq_data
- campuslab_rabbit2_data
- campuslab_rabbit3_data

El volumen del nodo principal se conservo durante la ampliacion.

## 4. Configuracion

Se utilizo el archivo:

docker-compose.rabbitmq-cluster-extra.yml

Este archivo permite desplegar los dos nodos adicionales,
sin recrear el servicio RabbitMQ principal.

Los nodos utilizan una Erlang cookie compartida para autenticar
las comunicaciones entre servidores.

La cookie se mantiene fuera del codigo fuente y no debe
incluirse en el repositorio ni en los archivos de entrega.

## 5. Formacion del cluster

Se incorporaron los nodos adicionales mediante:

1. Verificacion de conectividad y autenticacion.
2. Detencion de la aplicacion RabbitMQ en el nodo nuevo.
3. Reinicializacion del nodo nuevo.
4. Union al nodo principal.
5. Reactivacion de la aplicacion.
6. Verificacion mediante rabbitmqctl cluster_status.

No se reinicializo el nodo principal.

## 6. Resultados verificados

- Tres nodos activos en Running Nodes.
- Tres nodos identificados en Disk Nodes.
- RabbitMQ 3.13.7 en los tres nodos.
- Sin alarmas ni particiones de red al finalizar la union.
- Siete colas originales conservadas.
- Tres consumidores conectados.
- Un mensaje conservado en q.cmd.voucher.dlq.

## 7. Evidencias

- evidencias-ep5/38-rabbitmq-cluster-3-nodos.txt
- evidencias-ep5/39-rabbitmq-colas-post-cluster.txt

## 8. Limitaciones

La formacion de un cluster no implica que todas las colas
se repliquen automaticamente.

Las colas actuales son de tipo classic. La tolerancia
a fallos de mensajes requiere evaluar politicas y tipos
de colas adecuados, como quorum queues.

La validacion presentada corresponde al entorno Docker
local y no constituye por si sola evidencia de despliegue
en AWS.

## 9. Estado

Cluster RabbitMQ de tres nodos implementado y verificado
en el entorno local de CampusLab.
