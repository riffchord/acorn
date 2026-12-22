# Apear.se

Ny webbplats för Apear AB. Ren HTML och CSS. Inget byggsteg, inga beroenden.

**Allt som ska publiceras ligger i mappen `public/`.** Publicera den mappen precis som den är.

## Till Eriks bot: så publicerar du

Målet är att **`https://www.apear.se/` är standardadressen** och att `https://apear.se/` skickar vidare dit.

### Läs detta först

1. **Bokningen försvinner vid bytet.** Den gamla WordPress-sajten har en inloggning på `https://apear.se/loggain/` (Bokningsprofil). Fråga Erik om den används. Om ja: flytta WordPress till en egen adress, till exempel `bokning.apear.se`, innan du byter.
2. **Rör inte mejlen.** Mejlen går via Oderland. Ändra inte `MX`-posterna, och inte heller SPF, DKIM, DMARC, `mail` eller `webmail`. Om SPF-posten innehåller `a` pekar den på adressen du är på väg att byta. Fråga då Oderland vilken IP-adress som ska stå där i stället.
3. **Spara det gamla.** Exportera DNS-zonen (Cloudflare > apear.se > DNS > Records > Export) och ta en säkerhetskopia av WordPress.
4. **Be Erik godkänna** listan under [Att stämma av](#att-stämma-av-med-erik).

### Nuläge, kontrollerat 2026-12-22

| Vad | Värde |
| --- | --- |
| Namnservrar | Cloudflare (`andy` och `sarah.ns.cloudflare.com`) |
| `apear.se` | `A 91.201.63.139`, den gamla WordPress-sajten |
| `www.apear.se` | Går genom Cloudflares proxy |
| Mejl | `mx1.oderland.com`, `mx2.oderland.com` |
| Testsajt | Pages-projektet `apear-web` |

### Steg 1. Publicera en testversion

```sh
git clone https://github.com/riffchord/acorn.git
cd acorn
npx wrangler login
npx wrangler pages deploy public --project-name=apear-web --branch=acorn-test
```

Öppna adressen som skrivs ut, normalt `https://acorn-test.apear-web.pages.dev`. Visa den för Erik.

### Steg 2. Publicera skarpt

Kontrollera vilken gren som är produktion i projektet: Workers & Pages > `apear-web` > Settings. Här antas `main`.

```sh
npx wrangler pages deploy public --project-name=apear-web --branch=main
```

Vill ni hellre publicera automatiskt vid varje push: skapa ett nytt Pages-projekt kopplat till detta repo. Lämna Build command tomt och sätt Build output directory till `public`.

### Steg 3. Koppla domänen

I Workers & Pages > `apear-web` > Custom domains, lägg till båda:

1. `www.apear.se`
2. `apear.se`

Lägg till dem där och inte bara i DNS, annars svarar sidan med fel 522. Finns det redan en `A`- eller `CNAME`-post för `apear.se` eller `www` som krockar, ersätt bara just den posten.

### Steg 4. Gör www.apear.se till standard

**Glöm inte det här steget.** `_redirects`-filen klarar inte byte av domän, så det görs i Cloudflare.

Ta först bort eller stäng av gamla regler som skickar `www` till `apear.se`. Titta under Rules (Redirect Rules och Page Rules) och Bulk Redirects. Annars blir det en evig slinga.

Skapa sedan en regel under apear.se > Rules > Redirect Rules:

| Fält | Värde |
| --- | --- |
| Namn | apear.se till www |
| When incoming requests match | `(http.host eq "apear.se")` |
| Then, Type | Dynamic |
| Expression | `concat("https://www.apear.se", http.request.uri.path)` |
| Status code | `301` |
| Preserve query string | På |

DNS-posten för `apear.se` måste ha proxy på (orange moln), annars körs inte regeln. Slå också på SSL/TLS > Edge Certificates > Always Use HTTPS.

### Steg 5. Kontrollera

```sh
curl -sI https://www.apear.se/ | head -1            # 200
curl -sI https://apear.se/ | grep -iE "^HTTP|^location"   # 301 till https://www.apear.se/
curl -sI https://www.apear.se/work/portfolio-1/ | grep -iE "^HTTP|^location"   # 301 till /#produktioner
curl -sI https://www.apear.se/og.jpg | head -1      # 200
curl -s  https://www.apear.se/robots.txt
dig +short MX apear.se                              # fortfarande oderland.com
```

Skicka också ett testmejl till och från info@apear.se.

Svarar `www.apear.se` med "Your request was blocked", titta i Cloudflare under Security > Events. Där syns vilken regel som stoppar. Kontrollera även att Cloudflare inte blockerar sökmotorer och AI-tjänster, om Apear vill synas där.

### Steg 6. Berätta för sökmotorerna

1. Lägg till `https://www.apear.se/` i Google Search Console och Bing Webmaster Tools.
2. Skicka in `https://www.apear.se/sitemap.xml`.
3. Testa sidan i [Rich Results Test](https://search.google.com/test/rich-results) och [Schema Markup Validator](https://validator.schema.org/).
4. Testa delningsbilden i [Facebooks delningsverktyg](https://developers.facebook.com/tools/debug/) och [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/).
5. Ändra webbadressen till `https://www.apear.se/` i Google Företagsprofil, på Instagram och i mejlsignaturer.

### Ångra

Fel på sidan: Workers & Pages > `apear-web` > Deployments, välj en tidigare version och Rollback. Fel på domänen: stäng av regeln i steg 4, ta bort `apear.se` från Custom domains och lägg tillbaka `A 91.201.63.139`.

## Filer

| Fil i `public/` | Innehåll |
| --- | --- |
| `index.html` | Hela sidan, med delningstaggar och strukturerad data |
| `style.css` | All CSS. Färgerna ändras högst upp |
| `og.jpg` | Delningsbild, 1200 × 630 |
| `404.html` | Visas när en adress saknas |
| `llms.txt` | Kort faktablad för AI-tjänster |
| `robots.txt`, `sitemap.xml` | För sökmotorer |
| `_redirects` | Gamla WordPress-adresser |
| `_headers` | Säkerhet och cache. Håller testadresser utanför Google |
| `site.webmanifest`, ikoner | Ikoner för flikar och hemskärm |
| `assets/` | Bilder och typsnittet Familjen Grotesk (SIL Open Font License) |

Titta på sidan lokalt:

```sh
npx wrangler pages dev public
```

## När du ändrar något

- **Text om tjänster, produktioner eller frågor** finns på tre ställen: den synliga texten i `index.html`, blocket `application/ld+json` i samma fil och `llms.txt`. Ändra alla tre, så att sökmotorer och AI får samma fakta som besökaren.
- **Ny produktion:** kopiera ett `<article class="job …">`. Klassen `film`, `reklam` eller `tv` styr filtret. Klassen `late` döljer jobbet bakom "Visa alla" på mobilen. Ändra också antalet i knappen.
- **Bilder:** spara som WebP i två bredder, 640 och cirka 1280 pixlar, och skriv en alt-text som beskriver bilden.
- **Datum:** uppdatera `lastmod` i `sitemap.xml` och `dateModified` i `index.html`.
- **Extern kod**, till exempel statistik eller inbäddad video, stoppas av `Content-Security-Policy` i `_headers` tills du lägger till adressen där.
- **Rubriken** `<h1>` ska bara finnas en gång.

## Att stämma av med Erik

- [ ] Gör Apear fortfarande foley, podd, ljudbok, VR och 360 samt röstcasting? Uppgifterna kommer från gamla sajten.
- [ ] Stämmer leveransformaten (AAF, OMF, DNxHD 36)? Också från gamla sajten.
- [ ] Är telefonnumren till Erik och Edvard rätt, och får de visas?
- [ ] Gäller prislistan, försäljningsvillkoren och personuppgiftspolicyn som sidfoten länkar till?
- [ ] Studiobilden kommer från gamla sajten, som anger Artillerigatan. Visar den studion på Åsögatan?
- [ ] Gatunummer och postnummer på Åsögatan saknas. Lägg till dem i `address` i den strukturerade datan. Det hjälper lokala sökningar.
- [ ] Har Apear rätt att visa stillbilderna från produktionerna?
- [ ] Tele2-filmen heter "Obegränsad vänskap" här, som på YouTube. Gamla startsidan skrev "Obegränsad kärlek".
- [ ] Bilderna är hämtade från de gamla sidorna. Byt gärna till original i högre upplösning, med samma filnamn.
