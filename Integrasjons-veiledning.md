# Integrasjoner mot SvarUt

For utsending av forsendelser via KS-SvarUt benyttes en SOAP basert web-service. Denne servicen mottar forsendelsen og relevante metadata, og besørger videre ekspedering via elektroniske meldingstjenester eller vanlig post.

For å sikre bakoverkompabilitet versjoneres servicen. Når grensesnittet endres deployes en ny versjon slik at eksisterende klienter selv kan velge når de ønsker å ta i bruk ny versjon. Se tabell under for hvilke versjoner som til enhver tid er støttet. Hver versjon dokumenteres separat. Deprecated bør ikke brukes i nye integrasjoner.

Kall mot svarut timer ut hvis de tar meir enn 15 minutt. Derfor kan det være lurt å ha timeout på tilkoplingen som er lenger enn dette. Da får avsender ikke timeout uten at den er initiert av SvarUt.

|Versjon|Dokumentasjon|WSDL|Status|Endringer|
|---|---|---|---|---|
|forsendelseServiceV1|[forsendelseServiceV1](ForsendelseServiceV1)|[WSDL](https://svarut.ks.no/tjenester/forsendelseservice/ForsendelsesServiceV1?wsdl)|Deprecated|NA|
|forsendelseServiceV2|[forsendelseServiceV2](ForsendelseServiceV2)|[WSDL](https://svarut.ks.no/tjenester/forsendelseservice/ForsendelsesServiceV2?wsdl)|Deprecated|<ul><li>Støtte for mottakeradresse ihht NOARK5 (inkl. Land)</li><li>Ny metode for å hente historikk for en spesifikk forsendelse</li><li>Kun digital levering (dvs. dokumenter som ikke skal til print)</li><li>Støtte for giroark i forsendelse</li><li>Ny metode for å sette status lest fra eksternt system</li></ul>|
|forsendelseServiceV3|[forsendelseServiceV3](ForsendelseServiceV3)|[WSDL](https://svarut.ks.no/tjenester/forsendelseservice/ForsendelsesServiceV3?wsdl)|Deprecated|<ul><li>Støtte for lenker i forsendelser</li><li>Støtte for metadata til bruk i automatisk import service</li></ul>|
|forsendelseServiceV4|[forsendelseServiceV4](ForsendelseServiceV4)|[WSDL](https://svarut.ks.no/tjenester/forsendelseservice/ForsendelsesServiceV4?wsdl)|Stabil|<ul><li>Støtte for krypterte forsendelser</li><li>Utvidede metadata til bruk i automatisk import service</li><li>Støtte forsendelser som krever nivå4-innlogging</li></ul>|
|forsendelseServiceV5|[forsendelseServiceV5](ForsendelseServiceV5)|[WSDL](https://svarut.ks.no/tjenester/forsendelseservice/ForsendelsesServiceV5?wsdl)|Under utvikling</span>|<ul><li>Støtte for å velge om dokumenter skal sendes med til SDP for hver forsendelse.</li><li>Kan fylle ut SvarSendesTil for å gi informasjon om hvem svar på forsendelsen skal sendes til.</li><li>Kan spesifisere om dette er et svar på en tidligere forsendelse.</li></ul>|

# Nedlasting av forsendelser direkte til sakssystem

Sakssystemer kan kalle Svarut for å laste ned forsendelser direkte ved å bruke enten en REST-tjeneste eller en SOAP web-service.

For å sikre bakoverkompabilitet versjoneres servicen. Når grensesnittet endres deployes en ny versjon slik at eksisterende klienter selv kan velge når de ønsker å ta i bruk ny versjon. Se tabell under for hvilke versjoner som til enhver tid er støttet. Hver versjon dokumenteres separat.

<table class="table">

<thead>

<tr>

<th>Versjon</th>

<th>Dokumentasjon</th>

<th>Status</th>

<th>Endringer</th>

</tr>

</thead>

<tbody>

<tr>

<td>Sak-import service V1 REST</td>

<td>[Mottaksservice V1 REST](mottaksservice-REST.html)</td>

<td style="color:#FF0000;">Produksjonstest</td>

<td>NA</td>

</tr>

<tr>

<td>Sak-import service V1 SOAP</td>

<td>[Mottaksservice V1 SOAP](mottaksservice-SOAP.html)</td>

<td style="color:#FF0000;">Produksjonstest</td>

<td>NA</td>

</tr>

</tbody>

</table>