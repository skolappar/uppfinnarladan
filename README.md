# Uppfinnarlådan

Uppfinnarlådan is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://uppfinnarladan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/uppfinnarladan

> Dra ihop två saker och se vad de blir – och använd sedan uppfinningen för att bygga vidare. Åtta nivåer som blir djupare ju längre man spelar.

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

Dra ihop två saker och se vad de blir – och använd sedan uppfinningen för att bygga vidare. Åtta nivåer som blir djupare ju längre man spelar.

![Uppfinnarlådan](public/kort.png)

**Spela:** https://uppfinnarladan.skolappar.org · **På Skolappar:** [skolappar.org/app/uppfinnarladan](https://www.skolappar.org/app/uppfinnarladan) · öppen källkod (MIT)

## Om appen

Ett papper och en pinne blir en drake. Draken och en tråd blir en drake som flyger. Varje par man smälter ihop hamnar på hyllan och kan användas i nästa steg, så spelet växer från en enda kombination till en kedja av tre led. Inget textberoende: delarna ritas, lådan talar och målet visas som en silhuett, så även den som inte läser kan spela.

Passar barn 4–8 år, iPad eller mobil. Inget att installera, inga köp, ingen inloggning, inga cookies.

Koppling till Lgr22: Teknik, Förskola till åk 3 – ”Material för konstruktionsarbete. Materialens egenskaper och hur materialen benämns och kan sammanfogas.” Att prova sig fram till vilka två delar som hör ihop är att undersöka material och hur de kan sammanfogas, och varje uppfinning används direkt i spelet.

## Läroplanen

Uppfinnarlådan följer Lgr22 och tränar det här centrala innehållet:

- **Teknik, åk 1–3 – Tekniska lösningar:** Material för konstruktionsarbete. Materialens egenskaper och hur materialen benämns och kan sammanfogas. (TK.1-3.2.3)
- **Teknik, åk 1–3 – Arbetsmetoder för utveckling av tekniska lösningar:** Egna konstruktioner där man använder enkla mekanismer. (TK.1-3.3.2)

## Om Skolappar

Uppfinnarlådan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Uppfinnarlådan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Det som tränas

`A + B = C`, och sedan `C + D = E`. Nivå 1–2 kräver en kombination, nivå 3–6
kräver att det man byggt används i nästa steg, nivå 7 har två grenar som möts
och nivå 8 är tre steg djupt med delar som inte passar alls. Regeln är densamma
hela tiden – bara trädet blir större.

## Filer

    public/index.html      sidan, SEO, JSON-LD, startskärm (injicerad av start_screen.py)
    public/styles.css      layouten, HUD, hyllan
    public/app.js          delarna (ritade i kod), recepten, nivåerna, inmatningen
    public/kort.png        katalogbild 1200×900 (skärmdump från live)
    public/og.png          delningsbild 1200×630
    make_assets.py         ikoner, og.png, manifest, robots, sitemap
    deploy/nginx.conf      statisk servering på 8080

## Köra lokalt

    python3 -m http.server 8441 --directory public

## Ändra nivåer

Recepten ligger i `RECEPT` i `public/app.js` och nivåerna i `NIVÅER` (vilka delar
som ligger på bänken). Antalet prickar i HUD:en räknas fram av
`kvarvarandeSteg()` – lägg till en nivå och prickarna stämmer automatiskt.
Nya delar behöver en ritfunktion i `RITA` och ett namn i `DELAR`.

## Viktigt vid deploy

Hela sajten ligger i `public/`, eftersom `COPY public/ /usr/share/nginx/html/`
annars blandar in sig i nginx förvalda html-katalog och man får
"Welcome to nginx!" på `/`.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
