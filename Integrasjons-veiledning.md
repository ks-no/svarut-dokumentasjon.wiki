# Integrasjoner mot SvarUt

For utsending av forsendelser via KS-SvarUt benyttes en SOAP basert web-service. Denne servicen mottar forsendelsen og relevante metadata, og besørger videre ekspedering via elektroniske meldingstjenester eller vanlig post.

For å sikre bakoverkompabilitet versjoneres servicen. Når grensesnittet endres deployes en ny versjon slik at eksisterende klienter selv kan velge når de ønsker å ta i bruk ny versjon. Se tabell under for hvilke versjoner som til enhver tid er støttet. Hver versjon dokumenteres separat. Deprecated bør ikke brukes i nye integrasjoner.

Kall mot svarut, timer ut hvis de tar meir enn 15 minutt. Derfor kan det være lurt å ha timeout på tilkoplingen som er lenger enn dette. Da får avsender ikke timeout uten at den er initiert av SvarUt. Ellers kan avsender risikere å ikke få forsendelse id på forsendelser som har gått ok.

<table>
<tr>
<th>Versjon</th><th>WSDL</th><th>Status</th><th>Endringer</th>
</tr>
<tr>
<td>[forsendelseServiceV1](ForsendelseServiceV1)</td>
<td>[WSDL](https://svarut.ks.no/tjenester/forsendelseservice/ForsendelsesServiceV1?wsdl)</td>
<td>Deprecated</td>
<td>NA</td>
</tr>
<tr>
<td>[forsendelseServiceV2](ForsendelseServiceV2)</td><td>[WSDL](https://svarut.ks.no/tjenester/forsendelseservice/ForsendelsesServiceV2?wsdl)</td><td>Deprecated</td><td><ul><li>Støtte for mottakeradresse ihht NOARK5 (inkl. Land)</li><li>Ny metode for å hente historikk for en spesifikk forsendelse</li><li>Kun digital levering (dvs. dokumenter som ikke skal til print)</li><li>Støtte for giroark i forsendelse</li><li>Ny metode for å sette status lest fra eksternt system</li></ul></td>
</tr>
<tr>
<td>[forsendelseServiceV3](ForsendelseServiceV3)</td><td>[WSDL](https://svarut.ks.no/tjenester/forsendelseservice/ForsendelsesServiceV3?wsdl)</td><td>Deprecated</td><td><ul><li>Støtte for lenker i forsendelser</li><li>Støtte for metadata til bruk i automatisk import service</li></ul></td>
</tr>
<tr>
<td>[forsendelseServiceV4](ForsendelseServiceV4)</td><td>[WSDL](https://svarut.ks.no/tjenester/forsendelseservice/ForsendelsesServiceV4?wsdl)</td><td>Deprecated</td><td><ul><li>Støtte for krypterte forsendelser</li><li>Utvidede metadata til bruk i automatisk import service</li><li>Støtte forsendelser som krever nivå4-innlogging</li></ul></td>
</tr>
<tr>
<td>[forsendelseServiceV5](ForsendelseServiceV5)</td><td>[WSDL](https://svarut.ks.no/tjenester/forsendelseservice/ForsendelsesServiceV5?wsdl)</td><td>Stabil</td><td><ul><li>Kan fylle ut SvarSendesTil for å gi informasjon om hvem svar på forsendelsen skal sendes til, dette blir brukt som avsender adresse på postlagt brev også.</li><li>Kan spesifisere om dette er et svar på en tidligere forsendelse.</li><li>Lagt til dokumentType for å si hvilken type forsendelse dette er(blir renamet til forsendelseType i v6)</li><li>Eksternref en id som kan brukes til å finne forsendelser</li></ul></td>
</tr>
<tr>
<td>[forsendelseServiceV6](ForsendelseServiceV6)</td><td>[WSDL](https://svarut.ks.no/tjenester/forsendelseservice/ForsendelsesServiceV6?wsdl)</td><td>Stabil</td><td><ul><li>Kan legge med svar på forsendelse link, slik at mottaker kan svare på forsendelsen.</li><li>Søke opp forsendelseid basert på eksternref</li></ul></td>
</tr>
</table>



# Nedlasting av forsendelser direkte til sakssystem

Sakssystemer kan kalle Svarut for å laste ned forsendelser direkte ved å bruke enten en REST-tjeneste eller en SOAP web-service.

For å sikre bakoverkompabilitet versjoneres servicen. Når grensesnittet endres deployes en ny versjon slik at eksisterende klienter selv kan velge når de ønsker å ta i bruk ny versjon. Se tabell under for hvilke versjoner som til enhver tid er støttet. Hver versjon dokumenteres separat.

<table>
<tr>
<th>Dokumentasjon</th><th>Status</th><th>Endringer</th>
</tr>
<tr>
<td>[MottaksService V1 REST](mottaksservice-REST)</td><td>Stabil</td><td>NA</td>
</tr>

</table>

