# CampusLab EP5 - Checklist tecnico de despliegue

## Estado local verificado

- [x] BFF: 22 pruebas automatizadas aprobadas.
- [x] Bookings: 12 pruebas automatizadas aprobadas.
- [x] Catalog: 5 pruebas automatizadas aprobadas.
- [x] Ocho imagenes Docker disponibles localmente.
- [x] Sintaxis de docker-compose.aws-backend.yml validada.
- [x] URLs de Bookings y Catalog configuradas en AWS Compose.
- [x] Plantilla de 13 variables AWS documentada sin valores.
- [x] Archivos privados de entorno protegidos con .gitignore.
- [x] Commits locales guardados.

## Publicacion pendiente

- [ ] Revisar estado remoto actualizado de los cuatro repositorios.
- [ ] Obtener autorizacion para publicar las ramas en GitHub.
- [ ] Publicar los commits sin sobrescribir ramas remotas.
- [ ] Determinar un registro de imagenes accesible desde EC2.
- [ ] Publicar o transferir las ocho imagenes correctas.
- [ ] Comprobar versiones y arquitectura de todas las imagenes.

## Dependencias AWS pendientes

- [ ] Definir instancia EC2 y presupuesto disponible.
- [ ] Preparar conectividad con PostgreSQL / RDS.
- [ ] Preparar conectividad con Oracle para Catalog.
- [ ] Preparar conectividad con Kafka.
- [ ] Preparar conectividad con RabbitMQ.
- [ ] Configurar issuer y audience de Microsoft Entra.
- [ ] Configurar variables obligatorias sin subir secretos.
- [ ] Revisar puertos, grupos de seguridad y acceso publico.
- [ ] Definir persistencia y respaldos de Audit y Report.

## Pruebas de integracion pendientes

- [ ] Confirmar inicio saludable de los ocho servicios.
- [ ] Comprobar acceso BFF a Bookings y Catalog.
- [ ] Verificar JWT reales y autorizacion por roles.
- [ ] Verificar que estudiantes consulten Catalog.
- [ ] Verificar que estudiantes no administren Catalog.
- [ ] Probar reserva y liberacion de stock de forma aislada.
- [ ] Verificar mensajes RabbitMQ y eventos Kafka.
- [ ] Verificar auditoria y reportes.
- [ ] Verificar comportamiento ante fallos de servicios.
- [ ] Registrar evidencias sin mostrar credenciales.

## Evidencias para la entrega

- [ ] Capturas de infraestructura y recursos AWS.
- [ ] Estado de contenedores y servicios saludables.
- [ ] Evidencia de comunicaciones entre microservicios.
- [ ] Evidencia de mensajeria Kafka y RabbitMQ.
- [ ] Evidencia de seguridad y permisos.
- [ ] Evidencia de funcionamiento de reservas y stock.
- [ ] Enlaces a repositorios y commits publicados.
- [ ] Documentar limitaciones y tareas no verificadas.

## Restricciones actuales

No ejecutar despliegue AWS sin autorizacion.
No publicar GitHub sin autorizacion.
No modificar frontend.
No detener contenedores o eliminar volumenes existentes.
No registrar contrasenas reales en Git o evidencias.
