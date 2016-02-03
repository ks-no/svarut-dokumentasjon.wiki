# Mottaksservice V1

Her beskrives funksjonalitet for Mottaksservice V1

## Denne versjonen er under utvikling og kan foreløpig endres på kort varsel.

### [WSDL](https://svarut.ks.no/tjenester/mottakerservice/MottakerServiceV1?wsdl)

### Tilgang

Tjenesten bruker HTTP Basic autentication med brukernavn og generert service-passord. Mottakersystem opprettes av KS-SvarUt administrator og service-passordet genereres av person med tilgang via [mottakersystem](https://svarut.ks.no/mottaker/)-siden. Dersom autentiseringen feiler returneres HTTP-status 401 Unauthorized, og ukjent URL gir HTTP-status 404. Detaljerte feilmeldinger følger også ved feil.

### Tjenester

Forsendelser er tilgjengelig for direkte import til sakssystem i 2 timer. Dersom forsendelsene ikke er lastet ned til sakssystemet innen denne fristen går forsendelsene videre i det normale løpet med varsling i Altinn og til slutt printing.

#### hentNyeForsendelser

Henter nye forsendelser for autentisert mottaker (basert på angitt mottaker). En vellykket forespørsel returnerer en liste av forsendelser. Dersom ingen forsendelser er tilgjengelig sendes en tom liste.

#### hentForsendelsefil

Tjeneste for å hente filen for en gitt forsendelse. Hvis forsendelsen består flere filer er de enten pakket i en samlet PDF eller en .zip fil. Filen er kryptert med den offentlige nøkkelen til mottakersystemet og må dekrypteres etter nedlasting.

<table class="table table-condensed">

<thead>

<tr>

<th>Felt</th>

<th colspan="2">Beskrivelse</th>

<th>Validering</th>

</tr>

</thead>

<tbody>

<tr>

<td class="bold" rowspan="9">Forsendelseid</td>

<td colspan="2">Identifikator som unikt identifiserer en forsendelse.</td>

<td>Må være utfylt</td>

</tr>

</tbody>

</table>

**For .Net-klienter**  
Når man henter WSDL i .NET blir filtypen til "byte[]", selv om den egentlig skal være en stream. Det kan fikses ved å manuelt endre WSDL-en på denne måten:

<div>

<pre><wsdl:definitions xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/" xmlns:tns="http://www.ks.no/svarut/services" xmlns:soap12="http://schemas.xmlsoap.org/wsdl/soap12/" xmlns:ns1="http://schemas.xmlsoap.org/soap/http" name="MottakerServiceV1" targetNamespace="http://www.ks.no/svarut/services">
    <wsdl:types>
        <xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:xmime="http://www.w3.org/2005/05/xmlmime" xmlns:tns="http://www.ks.no/svarut/services" elementFormDefault="unqualified" targetNamespace="http://www.ks.no/svarut/services" version="1.0">
            ...
        <xs:complexType name="hentForsendelseFilResponse">
            <xs:sequence>
                <xs:element minOccurs="0" name="return" <span style="color:#FFF; background-color: #F44"> type="xs:base64Binary" xmime:expectedContentTypes="application/octet-stream"</span>/>
            </xs:sequence>
        </xs:complexType>

            </pre>

</div>

til

<div>

<pre><wsdl:definitions xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/" xmlns:tns="http://www.ks.no/svarut/services" xmlns:soap12="http://schemas.xmlsoap.org/wsdl/soap12/" xmlns:ns1="http://schemas.xmlsoap.org/soap/http" name="MottakerServiceV1" targetNamespace="http://www.ks.no/svarut/services">
    <wsdl:types>
        <xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" <span style="color:#FFF; background-color: green"> xmlns:ns3="http://schemas.microsoft.com/Message" </span> xmlns:xmime="http://www.w3.org/2005/05/xmlmime" xmlns:tns="http://www.ks.no/svarut/services" elementFormDefault="unqualified" targetNamespace="http://www.ks.no/svarut/services" version="1.0">
            ...
        <xs:complexType name="hentForsendelseFilResponse">
            <xs:sequence>
                <xs:element minOccurs="0" name="return" <span style="color:#FFF; background-color: green">maxOccurs="1" type="ns3:StreamBody"</span> />
            </xs:sequence>
        </xs:complexType>

            </pre>

</div>

Dette gir en "System.IO.Stream" som argument istedenfor.

#### settForsendelseMottatt

Etter mottatt forsendelse kvitteres den ut fra importtjenesten. Forsendelsesstatus endres til lest slik at varsel ikke sendes til Altinn. Forsendelsen blir heller ikke sendt til print siden den er mottatt.

<table class="table table-condensed">

<thead>

<tr>

<th>Felt</th>

<th colspan="2">Beskrivelse</th>

<th>Validering</th>

</tr>

</thead>

<tbody>

<tr>

<td class="bold" rowspan="9">Forsendelsesid</td>

<td colspan="2">Identifikator som unikt identifiserer en forsendelse.</td>

<td>Må være utfylt</td>

</tr>

</tbody>

</table>