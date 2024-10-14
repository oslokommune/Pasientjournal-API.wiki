Alle operasjoner følger retningslinjer for [HTTP REST](https://www.hl7.org/fhir/http.html) type API som beskrevet av HL7. Som et minimum skal det være mulig å søke etter og lese de ulike ressursene nevnt i denne listen. Det er ønskelig at et EPJ tilbyr flere muligheter for interaksjon med helsedata slik som mulighet til å skrive og oppdatere.  

 

EPJ skal tilby API som til enhver tid baserer seg på anbefalt versjon og norske profiler av HL7 FHIR ressurser. For tiden er dette versjon [R4](https://github.com/HL7Norway/basisprofiler-r4) og så langt det er mulig skal ressurser fra [norsk profil](https://simplifier.net/hl7norwayno-basis) benyttes. Det er et tydelig behov for videreutvikling av de norske profilene og listen med sentrale ressurser peker på en blanding av norske basisprofiler og profiler under arbeid. 

 

 

Sentrale ressurser som foreslås støttet er: 


[Patient](https://simplifier.net/hl7norwayno-basis/nobasispatient)  
[Practitioner](https://simplifier.net/hl7norwayno-basis/nobasispractitioner)   
[Appointment](https://simplifier.net/hl7norwayno-basis/nobasisappointment-duplicate-2)  
[Encounter](https://hl7norway.github.io/AuditEvent/currentbuild/StructureDefinition-no-domain-Trustframework-Encounter.html)   
[Composition](https://simplifier.net/hl7norwayno-basis/nobasiscomposition)  
[Location](https://simplifier.net/hl7norwayno-basis/nobasislocation)  
[DocumentReference](https://simplifier.net/hl7norwayno-basis/nobasisdocumentreference)  
[CarePlan](https://www.hl7.org/fhir/careplan.html)  


Under følger en overordnet beskrivelse av HTTP REST operasjoner som forventes å være tilgjengelige.