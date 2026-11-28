# Spredning

Spredning er et verktøy for å sende ut brev som PDF til mange personer på en gang, når det trengs utenom vanlig saksbehandling.

Det ble laget for å sende informasjonsbrev til personer som hadde fått utbetalt for mye feriepenger.

## Hva appen gjør

Appen har et enkelt brukergrensesnitt for teamet. Der skriver du en brevtittel, en brevkode og en mal for brevet, og limer inn en CSV-fil med mottakere og verdiene som skal flettes inn. Du kan forhåndsvise brevet for den første mottakeren før du sender.

Når du sender, lager appen én PDF per mottaker, journalfører den og ber om at den blir distribuert til personen. Etterpå får du en oversikt over hvor mange brev som ble sendt, og hvilke som feilet.

Bare medlemmer av teamet har tilgang.

## Integrasjoner

- **Mottar** forespørsler fra brukergrensesnittet (Azure AD).
- **Journalfører** brevene i Joark (`dokarkiv`).
- **Sender** brevene med Dokumentdistribusjon (`dokdistfordeling`).

## Teknologioversikt

Appen består av standard Kotlin og Ktor, og bygges med Gradle. PDF-ene lages i appen.

UI-et er en HTML-side med ren JavaScript, ingen rammeverk.

## Kjøre applikasjonen lokalt

Start Main-klassen og gå til http://localhost:8080.

Appen krever miljøvariablene `NAIS_TOKEN_ENDPOINT`, `DOKARKIV_URL`, `DOKARKIV_TARGET`, `DOKDISTFORDELING_URL` og `DOKDISTFORDELING_TARGET` for å starte. Skal du bare forhåndsvise brev, kan de ha hvilken som helst verdi.

---

## Henvendelser

Spørsmål knyttet til koden eller repositoryet kan stilles som issues her på GitHub.

### For Nav-ansatte

Interne henvendelser kan sendes på Slack i kanalen [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X).
