Arqutectura de los mensajes:

Arquitectura de información en Wiring:

id:#;alert:<<Alert Name>>

Node-Red

JSON: { "id":#,"alert":"<<Alert Name>>" }

Cliente A: Wiring ID=1 Cliente B: Wiring ID=2 Seguridad: Wiring ID=1, Wiring ID=2


Uri Principal: pais/ciudad/residencia/inmueble(o Hub)/idDispositivo


Uri Dispositivo 1: colombia.bogota.residencia1.inmueble1.1



Filtro 1: pais/ciudad/residencia/inmueble(o Hub)/idDispositivo
Filtro 2 (seguridad): pais/ciudad/residencia/inmueble(o Hub)/#