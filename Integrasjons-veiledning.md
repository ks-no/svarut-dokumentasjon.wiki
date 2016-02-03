# Integrasjons-veiledning

Svarut integrasjoner bør gjøre en del tester. Under følger veiledning til hvilke tester som bør gjennomføres før integrasjonen er ferdig - merk at dette ikke er en utfyllende liste, avhengig av hvordan kommunen benytter SvarUt kan ytterligere testing være nødvendig.

### Konfigurasjon

Det første som må gjøres er å konfigurere KS-SvarUt for din kommune. Vi foreslår vi at man benytter "Altinn" som varslingstjeneste og "Manuell Print" som printleverandør i første omgang, senere vil printing med Grafisk Digital som printleverandør være tilgjengelig.

### Testing

#### Forsendelser

Vi har følgende forslag til tester. Under alle testene bør man bekrefte at korrekt informasjon fremkommer i forvaltnings-grensesnittet, spesielt i [forsendelsesoversikten](https://svarut.ks.no/forsendelser/).

*   Benytte funksjonalitet for [manuell forsendelse](https://svarut.ks.no/manuell-innsending/) for å sende en forsendelse til en privat-person ved bruk, for så å bekrefte at denne blir varslet som forventet på Altinn, og at det er mulig å hente ned forsendelsesfilen herfra. Bekreft så at forsendelsen har fått status "lest" i [forsendelsesoversikten](https://svarut.ks.no/forsendelser/).
*   Utføre samme test som over, men ved bruk av automatisk integrasjon mot KS-SvarUts SOAP-baserte forsendelsesservice, f.eks. via kommunens arkivsystem. Merk at systemet da må konfigureres med generert service-passord
*   Det bør også gjøres en test der man _ikke_ laster ned forsendelsen innen fristen, for å bekreft at den da blir sendt til printing. Om man har valgt "manuell print" som printleverandør vil dette innebære at forsendelsen skal fremkomme på [oversikt over forsendelser til manuell print](https://svarut.ks.no/manuell-innsending/). Her kan man så markere forsendelsen som printet.
*   Under oppstart av piloten vil bruk av automatisk print ikke være mulig, men når denne funksjonaliteten kommer på plass bør selvfølgelig også dette alternativet testes. De ulike mulighetene for å spesifisere utskriften (farge/sort-hvitt, ensidig/tosidig) bør forsøkes, og det bør bekreftes at utskriften blir ført på korrekt konteringskode.

#### Avvik

Test av avvik kan være vel så viktig som å teste at ting går i henhold til plan. Vi foreslår at man kjører et par tester som resulterer i feilende forsendelser, for å forsikre seg om at kommunens integrasjon håndterer dette på en elegant måte (systemet bør melde at forsendelsen har feilet med en relevant feilmelding). Bekreft også at informative feilmeldinger fremkommer på forsendelsen i [forsendelsesoversikten](https://svarut.ks.no/forsendelser/). Feilscenarioer som bør testes kan være:

*   Sending av svært stort dokument (251 MB+).
*   Sending av dokument med ugyldig metadata, for eksempel med manglende mottaker
*   Sending med ugyldig autentisering, for eksempel ved å benytte feil service-passord

### Rapportering av feil

For å sikre effektiv håndtering av feil skal disse rapporteres direkte til [utviklingsteamet](mailto:svarut-utvikling@ks.no?Subject=Feilmelding%20KS-SvarUt). Få med brukernavn og evt. id for forsendelsen i feilmeldingen.