# Velkommen som SvarUt bruker

Kort introduksjon til SvarUt og hvilke steg som må gjennomføres før SvarUt kan brukes.

## Hvordan håndterer SvarUt forsendelser?

SvarUt sørger for at en forsendelse fra sakssystemet kommer frem til adressaten. En forsendelse kan bestå av én eller flere filer og kan sendes til innbyggere eller organisasjoner. Dersom fødselsnummer eller organisasjonsnummer oppgis vil mottakeren varsles gjennom Altinn og få mulighet til å laste ned forsendelsen digitalt. Dersom lesefristen er utløpt eller det ikke er mulig å levere forsendelsen digitalt vil forsendelsen sendes til en printleverandør.

I forkant av varsling til Altinn kan forsendelser lastes ned og importeres direkte til sakssystemer. Fristen for nedlasting er satt til 2 timer før forsendelsen følger det vanlige forsendelsesløpet i SvarUt. Skissen nedenfor illustrerer hvordan forsendelser behandles.

![forsendelsestatusoversikt](https://cloud.githubusercontent.com/assets/7090712/12776463/70a64fd2-ca56-11e5-8d31-8696824b8df1.png)

## Kom igang med SvarUt

### 1\. Konfigurere SvarUt

1.  Opprett minst én avsender og konfigurér denne.
2.  Sett opp forside (omslagsbrev) til forsendelser.
3.  Sett opp varslingstekst som sendes ut til mottaker.
4.  Velg printleverandør. Her velger du Manuell print med mindre din organisasjon har avtale med Grafisk Digital.
5.  Generér servicepassord. Dette brukes når sakssystemet ditt autentiserer seg mot SvarUt når forsendelser skal sendes.

### 2\. Sett opp integrasjon

Hver gang sakssystemet skal sende en forsendelse via SvarUt må sakssystemet autentisere seg mot SvarUt. Dette gjøres med brukernavn og passord. Brukernavnet er navnet på avsender, og passordet er servicepassordet som du genererte i sted. For å sette opp sakssystemet ditt, gå til dokumentasjon for systemleverandøren din. Du kan også se vår [tekniske dokumentasjon](/dokumentasjon/teknisk.html).

[Start konfigurasjon](https://svarut.ks.no/konfigurasjon/)