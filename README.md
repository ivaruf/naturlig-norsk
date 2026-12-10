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
til ~/.claude/skills/naturlig-norsk/SKILL.md. Legg også inn i ~/.claude/CLAUDE.md
at skillen skal lastes inn i hver økt, men bare gjelder norsk tekst.
```

Den siste setningen er valgfri. Uten den tar Claude i bruk skillen bare når oppgaven gjelder norsk tekst. Med den er
skillen alltid lastet og bruker litt plass i hver samtale. Claude Code ber deg som regel godkjenne endringene.

Vil du heller gjøre det selv, se [Installer selv](#installer-selv).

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
i desember 2026, én gang med skillen og én gang uten. Mange svar ble like, og noen ble litt bedre uten. Her er fire av
eksemplene der skillen gjorde en tydelig forskjell, alle fra Opus 5.5: to oversettelser fra engelsk og to språkvasker
av norsk tekst.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bilder/eksempel-vedtak-mork.png">
  <img src="bilder/eksempel-vedtak-lys.png" width="400"
       alt="Oversettelse, vedtak. Engelsk original: Your application has been reviewed, and we regret to inform you that it has not been successful on this occasion. Uten skillen: Vi har vurdert søknaden din, men den nådde dessverre ikke opp denne gangen. Med skillen: Vi har vurdert søknaden din, og den er dessverre ikke innvilget denne gangen. «Innvilget» er ordet i et vedtak. «Nådde ikke opp» hører hjemme i en konkurranse.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bilder/eksempel-stilling-mork.png">
  <img src="bilder/eksempel-stilling-lys.png" width="400"
       alt="Oversettelse, stillingsannonse. Engelsk original: We are looking for a passionate and driven developer who thrives in a fast-paced environment. Uten skillen: Vi søker en engasjert og målrettet utvikler som trives med høyt tempo. Med skillen: Vi søker en engasjert utvikler med ståpåvilje som trives med høyt tempo. «Ståpåvilje» er det vanlige ordet for «driven» i norske stillingsannonser.">
</picture>
</p>
<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bilder/eksempel-moteord-mork.png">
  <img src="bilder/eksempel-moteord-lys.png" width="400"
       alt="Språkvask, moteord. Norsk original: Teamet vårt er lidenskapelig opptatt av å levere verdi til brukerne, og vi ser frem til å ta dette til neste nivå sammen med deg. Uten skillen: Teamet vårt brenner for å skape verdi for brukerne, og vi ser frem til å ta dette videre sammen med deg. Med skillen: Teamet vårt brenner for å lage noe brukerne har nytte av, og vi gleder oss til å utvikle dette videre sammen med deg. «Skape verdi» sier lite. Med skillen står det hva brukerne får.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bilder/eksempel-saksbehandling-mork.png">
  <img src="bilder/eksempel-saksbehandling-lys.png" width="400"
       alt="Språkvask, saksbehandling. Norsk original: Når det gjelder din henvendelse, så kan vi informere om at saken er under behandling. Uten skillen: Henvendelsen din er under behandling. Med skillen: Vi er i gang med å behandle henvendelsen din. Et verb og en avsender i stedet for «under behandling».">
</picture>
</p>

Svarene varierer litt fra gang til gang.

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
