<img width="1000" height="1000" alt="Mermaid Chart - Create complex, visual diagrams with text -2025-11-08-001632" src="https://github.com/user-attachments/assets/b71cbe87-ad2c-4fe0-8b0f-86ed9c0766dd" />

Descripción:
Como cliente, quiero firmar digitalmente el contrato y el pagaré del préstamo aprobado, para finalizar el proceso sin ir presencialmente.

Valor para el negocio:
Permite formalizar préstamos 100 % digitales, reduciendo costos operativos y acelerando la entrega de fondos.

Criterios de aceptación:

Dado que mi solicitud está aprobada, cuando ingreso a la sección de firma y me autentico con Clave Única o biometría, entonces el sistema muestra el contrato y permite firmarlo digitalmente.

Dado que la firma se completa exitosamente, cuando finaliza el proceso, entonces se almacena la evidencia y se cambia el estado del préstamo a “Firmado”.

Definición de Hecho (DoD):

 Endpoint POST /firma implementado en backend.

 Integración mock con servicio de autenticación (Clave Única / biometría).

 Documento firmado almacenado (local o en S3).

 Estado actualizado en base de datos (PostgreSQL).

 Documentado en Wiki con diagrama de secuencia.