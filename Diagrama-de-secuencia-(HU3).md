El siguiente diagrama muestra como el cliente interactúa con el sistema para enviar su solicitud y consultar el estado. 

Priemero, el cliente envía su solicitud a través del endpoint /evaluar.

Segundo, el motor de scoring procesa la información y devuelve un puntaje con una decisión de aprobado o rechazado.

Tercero, la decisión final se guarda en el sistema DBMock (aprobada o rechazada).

Cuarto, el cliente puede consultar el estado posteriormente mediante el endpoint /estado/{id}.

<img width="693" height="461" alt="{FC9496E4-EF00-4C20-8043-E727E6A9B37B}" src="https://github.com/user-attachments/assets/fbeeb1ab-a1dc-410e-a849-4bb4dcb70946" />
