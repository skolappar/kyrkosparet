# Kyrkospåret – kristendomens spår i svensk vardag

Kyrkospåret – kristendomens spår i svensk vardag is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kyrkosparet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kyrkosparet

> Korset på väggen, klockorna i tornet, ljusen i november – följ kristendomens spår i svensk vardag. 15 uppgifter i tre nivåer med förinspelad röst och en förklaring efter varje svar.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Korset på väggen, klockorna i tornet, ljusen i november – följ kristendomens spår i svensk vardag. 15 uppgifter i tre nivåer med förinspelad röst och en förklaring efter varje svar.

![Kyrkospåret – kristendomens spår i svensk vardag](public/kort.png)

**Spela:** https://kyrkosparet.skolappar.org · **På Skolappar:** [skolappar.org/app/kyrkosparet](https://www.skolappar.org/app/kyrkosparet) · öppen källkod (MIT)

## Om appen

Kyrkospåret tar kristendomens spår i det svenska samhället: tecknen i vardagen, året och veckan, och spåren i samhället. Varje uppgift är en ritad scen, en fråga och tre svarskort.

Nivå 1 – Tecken i vardagen: korset, kyrkan med torn och klockor, ljuset i kyrkan, psalmboken, julkrubban.
Nivå 2 – Året och veckan: juldagen, påskdagen, pingst, ljusen på gravarna i november, söndagen som vilodag.
Nivå 3 – Spår i samhället: klostrens skolor och sjukstugor på medeltiden, namnsdagarna, läskunnigheten på 1600-talet, diakonin och religionsfriheten 1951.

Rätt svar ger en förklaring som både sägs och skrivs. Fel svar kostar ingenting – en uppmuntran kommer, och efter två fel pulserar rätt kort med förklaringen. Stjärna bara vid rätt på första försöket, max 15.

Rösten är förinspelad (omni) och frågan står också skriven, så appen fungerar i ett tyst klassrum. Ingen inloggning, inga länkar ut, ingen reklam, inga uppgifter om barn och inget sparas.

Källa: Lgr22 (Skolverket), religionskunskap åk 4–6 – RE.4-6.2.2 och RE.4-6.1.1.

## Läroplanen

Kyrkospåret följer Lgr22 och tränar det här centrala innehållet:

- **Religionskunskap, åk 4–6 – Religioner och andra livsåskådningar:** Religionens betydelse i människors liv och människors olika sätt att uttrycka sin religiositet. (RE.4-6.1.1)
- **Religionskunskap, åk 4–6 – Religion och samhälle:** Kristendomens betydelse för värderingar och kultur i det svenska samhället förr och nu. (RE.4-6.2.2)

## Om Skolappar

Kyrkospåret är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kyrkospåret körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
