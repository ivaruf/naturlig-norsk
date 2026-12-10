<p align="center">
  <img src="bilder/professor.svg" width="100%"
       alt="En språkprofessor sitter ved skrivebordet og retter et manuskript med rødt blekk.">
</p>

# Naturlig norsk

**En skill som lærer Claude å skrive norsk som ikke høres oversatt ut.**

Claude skriver godt norsk, men tekst som er oversatt fra engelsk eller tenkt på engelsk, får lett et fremmed preg:
«Vennligst ikke nøl med å ta kontakt», «Vi er glade for å dele denne oppdateringen». Med Naturlig norsk jobber
Claude som en erfaren språkrådgiver. Claude finner ut hva teksten skal oppnå og hvem den er til, skriver slik en
norsk avsender ville formulert seg, og sjekker etterpå mot kilden at fakta og nyanser er bevart.

<img src="bilder/retting.svg" align="right" width="200"
     alt="Et manuskriptark der en frase er strøket over og rettet med rødt blekk.">

Skillen er laget for

- oversettelse og lokalisering til bokmål eller nynorsk
- tekst i apper og på nettsider: knapper, feilmeldinger og varsler
- språkvask og klarspråk, uten at stemmen til den som skrev, forsvinner
- spørsmål om ordvalg, uttrykk og tone

Bokmål er standard. Skriver du nynorsk, eller ber om det, følger Claude det.

<br clear="right">

## Eksempler

Samme engelske setning kan bli to ulike norske setninger, alt etter hvem som skal lese den.

| Engelsk | Naturlig norsk | Sammenheng |
| --- | --- | --- |
| Please reach out if you have any questions. | Ta gjerne kontakt hvis du har spørsmål. | |
| We’re excited to share this update. | Her er det som er nytt. | Kort endringsvarsel |
| | Vi gleder oss til å fortelle hva vi har jobbet med. | Personlig kunngjøring |
| The request has been approved. | Søknaden din er innvilget. | Vedtak |
| | Forespørselen er godkjent. | Systemvarsel om tilgang |

## Installer

Hele skillen er én fil, [`SKILL.md`](SKILL.md). Les den gjerne først, den er kort.

### Be Claude gjøre det

Lim inn dette i Claude Code:

```text
Installer skillen naturlig-norsk: klon https://github.com/ivaruf/naturlig-norsk
til ~/.claude/skills/naturlig-norsk, og vis meg SKILL.md når den er på plass.
```

Claude Code ber deg som regel godkjenne `git clone` før kommandoen kjøres.

### Gjør det selv

```sh
git clone https://github.com/ivaruf/naturlig-norsk.git ~/.claude/skills/naturlig-norsk
```

Claude Code finner skillen selv og tar den i bruk når oppgaven gjelder norsk tekst. Skal den bare gjelde i ett
prosjekt, kloner du til `.claude/skills/naturlig-norsk` i prosjektmappen i stedet. Uten git kan du laste ned
`SKILL.md` og legge den i `~/.claude/skills/naturlig-norsk/`.

Oppdater senere med `git -C ~/.claude/skills/naturlig-norsk pull`.

### Alltid med (valgfritt)

Claude henter inn skillen når beskrivelsen passer til oppgaven. Vil du ha den med i hver økt, legger du til dette i
`~/.claude/CLAUDE.md`, eller ber Claude gjøre det:

```markdown
## Norsk tekst

Last inn skillen naturlig-norsk før første oppgave i hver økt. Den gjelder bare
norsk tekst: oversettelse, grensesnittekst, skriving og språkvask. «Bokmål som
standard» gjelder målformen i norsk tekst. Svar, kode og commit-meldinger
skrives på samme språk som før.
```

Da tar den litt plass i hver samtale, også når det ikke er norsk tekst i den.

`SKILL.md` følger det vanlige formatet for Claude-skills og kan brukes andre steder som støtter dem. Veiledningen
over gjelder Claude Code.

## Lisens

MIT, se [LICENSE](LICENSE). Illustrasjonene er laget med OpenAIs modell gpt-6-astra.
