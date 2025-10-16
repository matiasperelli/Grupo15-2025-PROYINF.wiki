El siguiente diagrama muestra como el cliente interactúa con el sistema para enviar su solicitud y consultar el estado. 

Priemero, el cliente envía su solicitud a través del endpoint /evaluar.

Segundo, el motor de scoring procesa la información y devuelve un puntaje con una decisión de aprobado o rechazado.

Tercero, la decisión final se guarda en el sistema PostgreSQL (aprobada o rechazada).

Cuarto, el cliente puede consultar el estado posteriormente mediante el endpoint /estado/{id}.


<img width="1332" height="719" alt="image" src="https://github.com/user-attachments/assets/6947d8a7-2ea9-42c1-92a6-c7266814c4e3" />

