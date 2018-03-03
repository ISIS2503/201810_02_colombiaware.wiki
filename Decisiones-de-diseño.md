Arqutectura de los mensajes:

Arquitectura de información en Wiring:

id:#;status:(abierto=true, cerrado=false);suspiciousAttempt:(false-true);presence:(false-true);longAperture:(false-true)

Node-Red

JSON:
{
    id:#,
    status:(true/false),
    numberRecentAttempts:(0-3),
    presence:(false-true)
}

Cliente A: Wiring ID=1
Cliente B: Wiring ID=2
Seguridad: Wiring ID=1, Wiring ID=2
Uri Principal:
pais/ciudad/conjunto/residencia(o Hub)/tipoDispositivo/idDispositivo
Filtro 1:
pais/ciudad/conjunto/residencia(o Hub)/tipoDispositivo/idDispositivo
Filtro 2 (seguridad):
pais/ciudad/conjunto/residencia(o Hub)/tipoDispositivo/+
Filtro 3 (seguridad):
pais/ciudad/conjunto/residencia(o Hub)/#