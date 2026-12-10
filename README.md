<p align="center">
  <img src="bilder/professor.svg" width="100%"
       alt="En språkprofessor sitter ved skrivebordet og retter et manuskript med rødt blekk.">
</p>

# Naturlig norsk

**En skill som lærer Claude å skrive norsk som ikke høres oversatt ut.**

Claude skriver godt norsk. Likevel blir det av og til litt stivt eller litt for engelsk, særlig i oversatte tekster:
«bookingsystemet» der en norsk avsender ville skrevet «bestillingssystemet», eller «registrer
registreringsnummeret». Med Naturlig norsk jobber Claude som en erfaren språkrådgiver. Claude finner ut hva teksten
skal oppnå og hvem den er til, skriver slik en norsk avsender ville formulert seg, og sjekker etterpå mot kilden at
fakta og nyanser er bevart.

## Kom raskt i gang

Lim inn dette i Claude Code:

```text
Installer skillen naturlig-norsk:
klon https://github.com/ivaruf/naturlig-norsk
til ~/.claude/skills/naturlig-norsk,
og vis meg SKILL.md når den er på plass.
```

Claude Code ber deg som regel godkjenne `git clone` først. Vil du heller gjøre det selv, står det under
[Installer selv](#installer-selv).

## Hva den hjelper med

<img src="bilder/retting.svg" align="right" width="200"
     alt="Et manuskriptark der en frase er strøket over og rettet med rødt blekk.">

- oversettelse og lokalisering til bokmål eller nynorsk
- tekst i apper og på nettsider: knapper, feilmeldinger og varsler
- språkvask og klarspråk, uten at stemmen til den som skrev, forsvinner
- spørsmål om ordvalg, uttrykk og tone

Bokmål er standard. Skriver du nynorsk, eller ber om det, følger Claude det.

<br clear="right">

## Med og uten

Claude skriver godt norsk også uten skillen, og mange setninger ble like. Her er tre steder der de ikke ble det. Hver
tekst fikk samme ledetekst, én gang med skillen og én gang uten, i desember 2026. Svarene varierer litt fra gang til
gang.

**Oversettelse** (Claude Sonnet 5.5)

> Simply download the app, register your licence plate, and you're good to go.

- **Uten:** Last ned appen og registrer registreringsnummeret ditt, så er du i gang.
- **Med:** Last ned appen, registrer bilnummeret ditt, så er du i gang.

**Tekst i en app** (Claude Opus 5.5)

> We're excited to announce that our new booking system is now live!

- **Uten:** Nå er det nye bookingsystemet vårt klart til bruk!
- **Med:** Nå kan du bruke det nye bestillingssystemet vårt!

**Språkvask** (Claude Sonnet 5.5)

> Vi er glade for å kunne dele at den nye nettsiden nå er live. Vennligst ta deg tid til å utforske de nye
> funksjonalitetene, og ikke nøl med å nå ut til oss dersom du har noen spørsmål. Vi ser frem til å høre fra deg, og
> ønsker deg en fantastisk dag videre!

- **Uten:** Den nye nettsiden er nå åpen. Ta gjerne en titt på de nye funksjonene. Har du spørsmål, er du velkommen
  til å kontakte oss. Vi ser fram til å høre fra deg.
- **Med:** Den nye nettsiden er nå åpnet. Ta deg gjerne tid til å se deg rundt og prøve de nye funksjonene. Har du
  spørsmål, er du velkommen til å ta kontakt med oss. Vi blir glade for å høre fra deg. Ha en fin dag!

Uten skillen forsvant hilsenen på slutten. Med skillen beholdt Claude både hilsenen og den vennlige tonen.

## Eksempler

Disse eksemplene står i selve skillen. De viser at samme engelske setning kan bli to ulike norske setninger, alt
etter hvem som skal lese den.

| Engelsk | Naturlig norsk | Sammenheng |
| --- | --- | --- |
| Please reach out if you have any questions. | Ta gjerne kontakt hvis du har spørsmål. | Avslutning i e-post |
| We’re excited to share this update. | Her er det som er nytt. | Kort endringsvarsel |
| We’re excited to share this update. | Vi gleder oss til å fortelle hva vi har jobbet med. | Personlig kunngjøring |
| The request has been approved. | Søknaden din er innvilget. | Vedtak |
| The request has been approved. | Forespørselen er godkjent. | Systemvarsel om tilgang |

## Installer selv

Hele skillen er én fil, [`SKILL.md`](SKILL.md). Les den gjerne først, den er kort.

```sh
git clone https://github.com/ivaruf/naturlig-norsk.git \
  ~/.claude/skills/naturlig-norsk
```

Claude Code finner skillen selv og tar den i bruk når oppgaven gjelder norsk tekst. Oppdater senere med
`git -C ~/.claude/skills/naturlig-norsk pull`.

Skal den bare gjelde i ett prosjekt, kloner du til `.claude/skills/naturlig-norsk` i prosjektmappen i stedet. Uten
git kan du laste ned `SKILL.md` og legge den i `~/.claude/skills/naturlig-norsk/`.

### Alltid med (valgfritt)

Claude henter inn skillen når beskrivelsen passer til oppgaven. Vil du ha den med i hver økt, legger du til dette i
`~/.claude/CLAUDE.md`, eller ber Claude gjøre det:

```markdown
## Norsk tekst

Last inn skillen naturlig-norsk før første
oppgave i hver økt. Den gjelder bare norsk
tekst: oversettelse, grensesnittekst, skriving
og språkvask. «Bokmål som standard» gjelder
målformen i norsk tekst. Svar, kode og
commit-meldinger skrives på samme språk som før.
```

Da tar den litt plass i hver samtale, også når det ikke er norsk tekst i den.

`SKILL.md` følger det vanlige formatet for Claude-skills og kan brukes andre steder som støtter dem. Veiledningen
over gjelder Claude Code.

## Lisens

MIT, se [LICENSE](LICENSE). Illustrasjonene er laget med OpenAIs modell gpt-6-astra.
