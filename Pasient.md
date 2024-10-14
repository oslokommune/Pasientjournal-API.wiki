Kategori av operasjoner relatert til pasienter. En pasient er et individ med en unik system-id og typisk en nasjonal identifikator som F-nr, D-nr eller kombinasjon av fornavn/etternavn og en fødselsdato. En pasient er unik i kontekst av et journalsystem. 

 

Pasient.Søk - GET/POST 

Hent liste med pasienter i samsvar med søkekriterier, returnerer 0 til mange pasienter for kombinasjon av søkeparametere. Liste inneholder basisinformasjon om pasient inklusive id.  

 

Pasient.Hent - GET 

Returnerer personalia og annen data knyttet til pasient med id i samsvar med verdi fra forespørsel. 

 

Pasient.Opprett - POST  

Opprett ny pasient med verdier fra forespørsel. Ny pasient opprettes med id som er unik for journalsystemet. Hvis en pasient allerede finnes (match på f-fn, d-nr eller fødselsdato og fornavn/etternavn) opprettes ingen ny pasient. 

 

Pasient.Oppdater - PUT/PATCH 

Oppdater pasient med verdier fra forespørsel, pasienten identifiseres med id. 