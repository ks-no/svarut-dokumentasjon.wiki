# KS SvarUt teknisk dokumentasjon

Dette dokumentet utgjør en teknisk beskrivelse av KS SvarUt systemet, og miljø for utvikling og drift av dette. Målgruppe er primært utviklere, driftere og arkitekter.

## Overordnet beskrivelse

KS SvarUt er en applikasjon for ekspedering av forsendelser fra norske kommuner til deres innbyggere. Forsendelsene mottas, en forsendelsesfil genereres og lagres, og innbyggeren varsles via Altinns meldingsboks. I varselet ligger en lenke til forsendelsen, denne peker på en pdf i KS SvarUts forsendelsesarkiv. Om ikke meldingen hentes via denne url'en innen en spesifisert tidsperiode sendes den til print-leverandør for utskrift og postlegging.

## Komponenter og driftsmiljø

![svarutkomponenter](https://cloud.githubusercontent.com/assets/7090712/12882356/5e0b376c-ce51-11e5-81fb-680247bef0b7.png)


KS SvarUt er implementert med javascript og Java, og baserer seg utelukkende på åpne bibiloteker og komponenter. De viktigste er [AngularJS](http://angularjs.org/) og [jQuery](http://jquery.com/) på klientsiden og [Jetty](http://www.eclipse.org/jetty/), [Spring](http://spring.io), [Akka](http://akka.io/) og [MongoDB](http://www.mongodb.org/) på serversiden. Utviklingsmiljø kjøres som VM-bokser av [Vagrant](http://www.vagrantup.com/), og alle miljøer rulles ut og oppgraderes ved bruk av [Puppet](https://puppetlabs.com/).

Arkitekturen består av tre hovedkomponenter:

*   Lastbalanserer med Apache webserver
*   Akka-cluster bestående av 1 eller flere Jetty applikasjonservere, og MongoDB dokument database
*   Filserver med MongoDB dokument database

Komponentene jobber sammen på følgende måte: en Apache-webserver på lastbalanserer mottar requests fra brukere (kommuner) og innbyggere. For innbyggere sjekkes det om disse er autentisert tidligere, for eksempel ved at de kommer fra en Altinn innlogging, om ikke rutes de til Id-porten for autentisering. For brukere benyttes en intern autentiseringsmekanisme. Se under for mer detaljer.

Når requesten er autentisert rutes den videre til til Akka-clusteret. Noden i clusteret med færrest åpne connections vil bli valgt.

Hver node består av en java web applikasjon i en Jetty applikasjonsserver og en MongoDB database for å lagre data for visning. I denne databasen ligger all informasjon optimalisert for lesing. Databasen kan gjenbygges fra eventloggen hvis nødvendig. Databasen trenger derfor ingen backup rutiner. Det viktigste som ligger i databasen er søk etter forsendelser og visning av de. Antall noder kan skaleres opp etter behov, ved å legge til flere servere i clusteret. Dette kan gjøres dynamisk, uten nedetid i resten av systemet. Legg merke til at en av nodene til enhver tid vil være "leader", det vil si at noden har ansvar for å manage andre noder, og å utføre en del nøkkel-funksjonalitet som f.eks. lagring av tilstand. Clusteret vil automatisk velge en leder, og finne en ny om lederen skulle gå ned.

All lagring av tilstand foregår mot en server som kjører NFS og en MongoDB database. Inkommende filer og forsendelsesfilene som generers på grunnlag av disse lagres direkte på det delte NFS området, applikasjon-tilstand lagres i databasen. Siden KS SvarUt baserer seg på CQRS/Event-sourcing er datamodellen i denne database svært enkel: en dokumenttype for event-log og en for saga-state. Alle hendelser i systemet blir appendet til event-logen, derfor kan all state i systemet gjennbygges fra denne. Event-logen er en append-only immutable log av eventer.

Kravene til filarkivet er lave for CPU / minne, men høye for lagringsplass, siden alle genererte forsendelsesfiler persisteres her. Dermed anbefales det å knytte denne delen av filsystemet til en mount som lett lar seg utvide etter hvert som behovet oppstår.

## Grensesnitt

Diagrammet under viser grensesnitt KS SvarUt interagerer med. Til venstre ser vi grensesnittene som eksponeres til brukere, innbyggere og administrator, til høyre grensesnitt applikasjonen selv benytter.

![svarutintegrasjoner](https://cloud.githubusercontent.com/assets/7090712/12882407/a0981f28-ce51-11e5-87f0-b390681645da.png)

### Grensesnitt eksponert av KS SvarUt

#### Forsendelsesservice

SOAP-basert web-service for innsending av forsendelser og sporing av status på disse. WSDL er tilgjengelig [her](https://svarut.ks.no/tjenester/forsendelseservice/ForsendelsesServiceV1?wsdl) (krever pålogging). Dokumentasjon av dette grensesnittet, og veiledning til hvordan man lager integrasjoner mot dette finner [her](Integrasjons-veiledning) (https://svarut.ks.no/dokumentasjon/teknisk.html). Det er også utarbeidet [eksempel-kode](https://svarut.ks.no/dokumentasjon/kodeeksempel-java.html) som demonstrerer en integrasjon.

#### Forvaltningsweb for brukere

Web-grensesnitt på svarut.ks.no. Tilbyr følgende funksjonalitet:

*   Generering av passord/brukernavn for forsendelsesservice.
*   Konfigurasjon av parametere som gjelder for alle kommunens forsendelser.
*   Sporing av forsendelser for forvaltning og feilsøking
*   Manuell innsending av forsendelser

Veiledning til konfigurasjon gjennom denne webappen finnes [her](https://svarut.ks.no/forvaltning/velkommen.html).

#### Forvaltningsweb for administrator

Web-grensesnitt på svarut.ks.no. Tilbyr følgende funksjonalitet:

*   Oppretting og forvaltning av brukere
*   Teknisk overvåkning av driftsmiljø
*   Overvåkning av forsendelser fra alle brukere, med advarsel om potensielle problemer

#### Forsendelse-nedlasting for innbyggere

Tjeneste på https://svarut.ks.no/forsendelse/<forsendelses-id> for nedlasting av forsendelsesfiler. Get requests på denne URL'en blir redirigert fra lastbalanserer til Id-port integrasjon for autentisering. Requesten kommer så tilbake til lastbalanserer og blir videreformidlet til den interne nedlastingstjenesten i KS SvarUt.

### Grensesnitt benyttet av KS SvarUt

#### Altinn

KS SvarUt bruker Altinns tjenester til to formål. Den første er som varslingstjeneste. Når KS SvarUt mottar en forsendelse benyttes Altinns Correspondence klient for å legge en melding i mottakers meldingsboks. Denne inneholder en beskrivelse av dokumentet og en lenke tilbake til KS SvarUt for nedlasting fra forsendelsesarkiv.

Det andre formålet er som autorisasjons-mekanisme for forsendelser fra organisasjoner. KS SvarUt benytter denne tjenesten for å spørre om en gitt person innehar en rolle i mottakerorganisasjonen som tillater å lese meldinger fra KS SvarUts meldingstjeneste. For mer detaljer om dette, se sikkerhetskapittelet under.

#### Grafisk Digital

Grafisk Digital AS fyller rollen som print-leverandør i KS SvarUt. Foreløpig er dette den eneste leverandøren som støttes, men det kan senere være aktuelt å integrere mot flere, og koden er utarbeidet med tanke på dette.

En printleverandør mottar ferdige forsendelsesfiler fra KS SvarUt, og trykker og postlegger disse i henhold til konfigurasjon i metadata. Dette gjøres ved at forsendelsesfilen overføres via sftp til Grafisk Digitals server, med metadata enkodet i filnavnet. Følgende parametere inkluderes:

*   Kundeid for KS SvarUt (hardkodet til 1100)
*   Fargeprint (avhengig av forsendelse, 0 eller 1)
*   Brevtype (1 om apost, 2 om brevpost)
*   Tosidig (1 om ensidig, 2 om tosidig)
*   Arktype (hardkodet 00, hvit A4)
*   Vedlegg (hardkodet 0, ingen vedlegg)
*   Land (hardkodet 0, Norge)
*   Bruker_print_id (kommunenummer)
*   Konteringskode (forsendelsens konteringskode)
*   Forsendelsesid (forsendelsens id)

Når forsendelsen er postlagt legger Grafisk Digital ut en kvitteringsfil på samme sftp server. Filen inneholder følgende informasjon pr. forsendelse

*   Antall sort/hvit sider
*   Antall fargesider
*   Antall konvoluttert automatisk
*   Antall ekstra-ark automatisk
*   Antall konvoluttert manuell
*   Antall ekstra-ark manuell
*   Vekt
*   Produksjonskostnad
*   Porto

#### Id-porten

Id-porten er en offentlig fellesløsning driftet av Direktoratet for forvaltning og IKT (Difi). KS SvarUt benytter Id-porten for autentisering av innbyggere identifisert med fødselsnummer før nedlasting av forsendelser. Id-porten vil også benyttes for autentisering av forvaltnings grensesnittet.

## Sikkerhet

### Autentisering og autorisering av innbyggere

Innbyggeres direkte interaksjon med KS SvarUt er begrenset til nedlasting av forsendelser. Når en request kommer inn vil last-balanserer sjekke om innbyggeren allerede er autentisert via Altinn innlogging. Om dette ikke er tilfellet redirigerer lastbalanserer forespørselen til Id-Porten, hvor brukeren autentiserer seg.

Etter autentisering blir forspørsel sendt videre til en tilgjengelig node i Akka-clusteret, hvor brukeren autoriseres basert på fødselsnummeret som ble oppgitt for mottaker når forsendelsen ble mottatt. Om fødselsnummerene for mottaker og forsendelse er like gir systemet tilgang til nedlasting.

### Autentisering og autorisering for organisasjoner

Personer som ønsker å laste ned en forsendelse som er sendt til en organisasjon autentiseres på samme måte som innbyggere over, men autorisasjon skjer ved bruk av Altinns tjenester.

Det gjøres oppslag mot Altinns AuthorizationDecisionPoint tjeneste for å sjekke om det autentiserte fødselsnummeret fra Id-Porten innehar en rolle i mottaker-organisasjonen som gir tilgang til KS SvarUts meldingstjeneste. Hvis dette er tilfelle gis det tilgang til nedlasting av forsendelsen.

### Autentisering og autorisering av brukere

Kommuner tildeles en organisasjon av svarut-admin. Kommunen må da opplyse om minst en person som skal administrere organisasjonen. Kommunen kan da legge til og fjerne organisasjonsadministratorer etter eget ønske. Hver organisasjonadministrator kan opprette avsendere og tildele tilgang til nye personer for hver avsender.

For forsendelsesservicet benyttes basic http authentication, for hver avsender må det genereres et forsendelsesservicepassord, dette sammen med avsendernavnet brukes som autentisering i servicekallet.

### Kryptering

All trafikk, både mot web-sider og tjenester, beskyttes med https/SSL og KS SvarUts server-side sertifikat. Det anvendes ikke klientsertifikater.

## Overvåking av forsendelser

Svarut tar for seg ansvaret når kommunene har fått tilbake en forsendelsesid. Etter denne tid tar svarut seg av at forsendelsen blir levert slik den skal. Unntaket et kun digital levering. Da leverer vi hvis vi klarer.

Vi har en generell overvåking som informerer oss når forsendelser har stått for lenge i en status.

<table>

<thead>

<tr>

<th>Status</th>

<th>Tid til advarsel</th>

<th>Forklaring</th>

</tr>

</thead>

<tbody>

<tr>

<td>Mottatt</td>

<td>1 dag</td>

<td>Hvis forsendelsen står i denne statusen har ikke avsender fått ok på innsendingen.</td>

</tr>

<tr>

<td>Akseptert</td>

<td>1 dag</td>

<td>Skulle vert sendt videre til print eller varslet.</td>

</tr>

<tr>

<td>Varslet</td>

<td>2 arbeidsdager</td>

<td>Skulle vert sendt til print etter 2 arbeidsdager</td>

</tr>

<tr>

<td>Sendt print (Grafisk Digital)</td>

<td>2 arbeidsdager</td>

<td>Vi forventer å få en log om at forsendelsen er printet fra Grafisk Digital innen 2 dager. Den blir postlagt før dette, men vi må vente litt på loggen.</td>

</tr>

<tr>

<td>Sendt SDP</td>

<td>1 time</td>

<td>SDP lover å sende kvittering innen 1 time.</td>

</tr>

</tbody>

</table>

### Eventsourcing

Vi benytter eventsourcing. Dette betyr at vi lagrer en event-log av alle hendelser i systemet. All data som blir vist og brukt i systemet er laget ved å lese av eventene fra loggen. Dette betyr at vi alltid kan finne ut hva som har skjedd med en forsendelse.  
Dette fungerer mye på samme måten som en bankkonto fungerer i dag. En bankkonto har ikke lagret saldo den har lagret alle transasksjonene. Saldoen blir da summen av alle transaksjoner. Dette betyr at en kan alltid etterprøve utregningene siden en alltid har alle transaksjonene.  
Mye av det samme vil da også gjelde for Svarut, alle data som er aggregert opp av eventer kan etterprøves og endres ved å lese eventene på nytt. Dette gjør at vi får et system som er lett å feilsøke og rette. Det vil også være enkelt å lage nye typer aggregerte data. Se f.eks statestikken på framsiden, den ble laget lenge etter at applikasjonen hadde startet. Siden vi hadde alle eventene kan vi lage nesten hvilken som helst statestikk.