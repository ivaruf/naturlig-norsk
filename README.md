<p align="center">
  <img src="bilder/professor.svg" width="100%"
       alt="En språkprofessor sitter ved skrivebordet og retter et manuskript med rødt blekk.">
</p>

# Naturlig norsk

**En skill som lærer Claude å skrive norsk som ikke høres oversatt ut.**

Claude skriver godt norsk. Likevel blir det av og til litt stivt eller litt for engelsk, særlig i oversatte tekster:
«bookingsystemet» der en norsk avsender ville skrevet «bestillingssystemet», eller «skape verdi for brukerne» der det
er bedre å si hva brukerne faktisk får. Med Naturlig norsk jobber Claude som en erfaren språkrådgiver. Claude finner
ut hva teksten skal oppnå og hvem den er til, skriver slik en norsk avsender ville formulert seg, og sjekker etterpå
mot kilden at fakta og nyanser er bevart.

## Kom raskt i gang

Lim inn dette i Claude Code:

```text
Last ned https://raw.githubusercontent.com/ivaruf/naturlig-norsk/main/SKILL.md
til ~/.claude/skills/naturlig-norsk/SKILL.md
```

Claude Code ber deg som regel godkjenne nedlastingen. Vil du heller gjøre det selv, se
[Installer selv](#installer-selv).

## Hva den hjelper med

<img src="bilder/retting.svg" align="right" width="200"
     alt="Et manuskriptark der en frase er strøket over og rettet med rødt blekk.">

- oversettelse og lokalisering til bokmål eller nynorsk
- tekst i apper og på nettsider: knapper, feilmeldinger og varsler
- språkvask og klarspråk, uten at stemmen til den som skrev, forsvinner
- spørsmål om ordvalg, uttrykk og tone

Bokmål er standard. Skriver du nynorsk eller ber om det, bruker Claude nynorsk.

<br clear="right">

## Med og uten

Claude skriver godt norsk også uten skillen. Skillen er testet på drøyt 20 tekster med Claude Opus 5.5 og Sonnet 5.5
i desember 2026, én gang med skillen og én gang uten. Mange svar ble like, og noen ble litt bedre uten. Her er
eksemplene der skillen gjorde en tydelig forskjell. Svarene varierer litt fra gang til gang.

### Oversettelse

**Vedtak** (Opus 5.5)

> Your application has been reviewed, and we regret to inform you that it has not been successful on this occasion.

- **Uten:** Vi har vurdert søknaden din, men den nådde dessverre ikke opp denne gangen.
- **Med:** Vi har vurdert søknaden din, og den er dessverre ikke innvilget denne gangen.

«Innvilget» er ordet i et vedtak. «Nådde ikke opp» hører hjemme i en konkurranse.

**Stillingsannonse** (Opus 5.5)

> We are looking for a passionate and driven developer who thrives in a fast-paced environment.

- **Uten:** Vi søker en engasjert og målrettet utvikler som trives med høyt tempo.
- **Med:** Vi søker en engasjert utvikler med ståpåvilje som trives med høyt tempo.

«Ståpåvilje» er det vanlige ordet for «driven» i norske stillingsannonser.

**Tekst i en app** (Opus 5.5)

> We're excited to announce that our new booking system is now live!

- **Uten:** Nå er det nye bookingsystemet vårt klart til bruk!
- **Med:** Nå kan du bruke det nye bestillingssystemet vårt!

«Bestilling» i stedet for lånordet «booking», og leseren i sentrum.

**Nyhetsbrev** (Sonnet 5.5)

> Simply download the app, register your licence plate, and you're good to go.

- **Uten:** Last ned appen og registrer registreringsnummeret ditt, så er du i gang.
- **Med:** Last ned appen, registrer bilnummeret ditt, så er du i gang.

Ikke lenger «registrer registreringsnummeret».

### Språkvask

**Moteord** (Opus 5.5)

> Teamet vårt er lidenskapelig opptatt av å levere verdi til brukerne, og vi ser frem til å ta dette til neste nivå
> sammen med deg.

- **Uten:** Teamet vårt brenner for å skape verdi for brukerne, og vi ser frem til å ta dette videre sammen med deg.
- **Med:** Teamet vårt brenner for å lage noe brukerne har nytte av, og vi gleder oss til å utvikle dette videre
  sammen med deg.

«Skape verdi» sier lite. Med skillen står det hva brukerne får.

**Saksbehandling** (Opus 5.5)

> Når det gjelder din henvendelse, så kan vi informere om at saken er under behandling.

- **Uten:** Henvendelsen din er under behandling.
- **Med:** Vi er i gang med å behandle henvendelsen din.

Et verb og en avsender i stedet for «under behandling».

**Nettside** (Sonnet 5.5)

> Vi er glade for å kunne dele at den nye nettsiden nå er live. Vennligst ta deg tid til å utforske de nye
> funksjonalitetene, og ikke nøl med å nå ut til oss dersom du har noen spørsmål. Vi ser frem til å høre fra deg, og
> ønsker deg en fantastisk dag videre!

- **Uten:** Den nye nettsiden er nå åpen. Ta gjerne en titt på de nye funksjonene. Har du spørsmål, er du velkommen
  til å kontakte oss. Vi ser fram til å høre fra deg.
- **Med:** Den nye nettsiden er nå åpnet. Ta deg gjerne tid til å se deg rundt og prøve de nye funksjonene. Har du
  spørsmål, er du velkommen til å ta kontakt med oss. Vi blir glade for å høre fra deg. Ha en fin dag!

Uten skillen forsvant hilsenen på slutten. Med skillen beholdt Claude både hilsenen og den vennlige tonen.

## Installer selv

Hele skillen er én kort fil, [`SKILL.md`](SKILL.md). Les den gjerne først. Last ned
[fila](https://raw.githubusercontent.com/ivaruf/naturlig-norsk/main/SKILL.md) og legg den i
`~/.claude/skills/naturlig-norsk/`, eller gjør begge deler med én kommando:

```sh
curl --create-dirs -fsSLo ~/.claude/skills/naturlig-norsk/SKILL.md \
  https://raw.githubusercontent.com/ivaruf/naturlig-norsk/main/SKILL.md
```

Claude Code finner skillen av seg selv og bruker den når oppgaven gjelder norsk tekst. Kjør samme kommando igjen
når du vil oppdatere. Skal skillen bare gjelde i ett prosjekt, legger du fila i `.claude/skills/naturlig-norsk/` i
prosjektmappen i stedet.

### Alltid med (valgfritt)

Vanligvis tar Claude i bruk skillen når oppgaven passer til beskrivelsen i `SKILL.md`. Vil du ha den med i hver økt,
legger du til dette i `~/.claude/CLAUDE.md`, eller ber Claude gjøre det:

```markdown
## Norsk tekst

Last inn skillen naturlig-norsk før første
oppgave i hver økt. Den gjelder bare norsk
tekst: oversettelse, grensesnittekst, skriving
og språkvask. «Bokmål som standard» handler om
målformen i norsk tekst. Svar, kode og
commit-meldinger skrives på samme språk som før.
```

Da bruker den litt plass i hver samtale, også når samtalen ikke handler om norsk tekst.

`SKILL.md` følger det vanlige formatet for Claude-skills og kan også brukes i andre verktøy som støtter skills.
Veiledningen over gjelder Claude Code.

## Lisens

MIT, se [LICENSE](LICENSE). Illustrasjonene er laget med OpenAIs modell gpt-6-astra.
