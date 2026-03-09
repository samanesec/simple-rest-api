## Formål

Prosjektet er laget som en del av min læring innen backend-utvikling og API-er.


# Enkelt REST API med Flask

Dette prosjektet er et enkelt REST API utviklet med Python og Flask.  
API-et eksponerer et endpoint som returnerer JSON-data.

Prosjektet er laget som en introduksjon til backend-utvikling og viser hvordan en enkel server kan motta forespørsler og returnere svar.

## Funksjonalitet

API-et inneholder ett endpoint:

GET /hello

Når dette endpointet åpnes i nettleser eller via en HTTP-forespørsel, vil serveren returnere følgende JSON-respons:

{
  "message": "Hello world"
}

## Verktøy brukt

- Python
- Flask

## Hvordan kjøre prosjektet

# 1 steg. Installer nødvendige pakker

pip install flask

# 2 steg. Start applikasjonen

python app.py

# 3 steg. Åpne nettleseren og gå til

http://127.0.0.1:5000/hello

Du vil da få en JSON-respons fra API-et.

## Hva prosjektet demonstrerer

Dette prosjektet viser grunnleggende forståelse av:

- REST API-konsepter
- Backend-ruter (routes)
- JSON-responser
- Hvordan en enkel webserver kan bygges med Flask