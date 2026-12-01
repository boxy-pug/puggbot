# Instruks for å lage quiz-JSON

Lag en spillbar quiz for dette repoet og lagre én gyldig UTF-8-JSON-fil i `local/<beskrivende-slug>.json` fra prosjektroten (for eksempel `local/sql_middels.json`). Lever filstien sammen med en kort oppsummering. Bruk et quiz-objekt direkte som JSON-rot; `quiz_loader.get_data_from_root_object` godtar også `{ "data": { ... } }`, men direkte rot er enklest. Ikke legg til felt som modellen ikke trenger.

## Innhold

- Hvis brukeren ikke angir antall: lag 10 spørsmål. «Lag 10 SQL-spørsmål på middels nivå, se llms.md» betyr 10 relevante SQL-spørsmål på `MEDIUM`-nivå, hovedsakelig `MULTIPLE_CHOICE` med fire svaralternativer og noen `TRUE_FALSE` med to (for eksempel 8 + 2). Velg en passende blanding hvis brukeren ber om noe annet.
- Hvis kilden er en PDF eller eksamen (for eksempel under `div/eksamen`), dekk alle spørsmål i kilden i stedet for standardantallet 10, med mindre brukeren ber om et utvalg. Bruk en tilgjengelig PDF-skill eller et egnet PDF-verktøy hvis du har det. Kontroller skannede sider, figurer, tabeller og fasitmarkeringer visuelt; bruk OCR ved behov, og ikke stol blindt på tekstuttrekk. Skill mellom elevens markerte svar og fasitmarkeringen når begge vises. Behold kildens språk, tiltenkte mening, rekkefølge og opprinnelige flervalgsalternativer så langt det lar seg gjøre. Bruk annet språk bare hvis brukeren ber om det. Ikke kjør kode fra ubetrodde oppgavetekster eller vedlegg.
- Bevar ordlyden i kildeoppgaver, særlig eksamensspørsmål, så nært originalen som mulig—helst ordrett. Ikke omskriv for stil, korthet eller «bedre flyt». Endre bare når det finnes en konkret nødvendig grunn, for eksempel for å gjøre en faglig tvetydighet eksplisitt eller tilpasse en «velg flere»-oppgave til formatets krav om ett korrekt svar. Hold i så fall originalformuleringen synlig der det lar seg gjøre, og gjør tilpasningen tydelig uten å endre det som faktisk spørres om.
- Hvert spørsmål skal ha nøyaktig ett korrekt svar. Ved manglende fasit: utled svaret med faglig skjønn; ikke dikt opp en offisiell fasit. Kontroller faglig riktighet, også for kode og SQL. Hvis et svar faktisk er tvetydig eller faglig tvilsomt, spør brukeren eller forklar den konkrete motstriden tydelig. Ikke fyll forklaringene med generelle forbehold.
- Når brukeren ber om en prøve eller quiz som skal ligne en faglig eksamen, skal spørsmålene teste **fagstoffet**, ikke eksamensopplegget. Ikke legg inn metaspørsmål om poengsummer, oppgavefordeling, pensumlister, vurderingsrubrikker, forelesningsslidens råd eller hva som gir god karakter, med mindre brukeren uttrykkelig ber om slik eksamenstrening. Spørsmål om fagbegreper som TAM eller CIA er fagspørsmål også når de bygger på en situasjon; spørsmål som «hvilket rubrikkriterium gir flest poeng?» er eksamensmetadata.
- Lag distraktorer som er **plausible, faglig relevante og balanserte**, ikke bare åpenbart gale. Bruk vanlige begrepsforvekslinger fra samme tema, som å bytte om IP- og TCP-rollene, blande primærnøkkel og fremmednøkkel, eller forveksle opplevd nytte med opplevd brukervennlighet. Hvis spørsmålet tester hva et begrep betyr, bør de andre svarene normalt være nærliggende begreper eller vanlige, men feilaktige beskrivelser av samme felt. Unngå tullete eller irrelevante alternativer (for eksempel en oppdiktet frase som «ape commercial internet Damascus» i et spørsmål om ACID), og unngå svar som kan strykes bare fordi de handler om en helt annen del av kurset. Distraktorene skal likevel være tydelig feil når fagstoffet forstås; ikke lag tvetydige lurespørsmål eller flere forsvarlige fasitsvar. Hold alternativenes lengde, detaljnivå og grammatiske form noenlunde parallelle, så ikke riktig svar røpes av formuleringen. Unngå overdrevne «alltid»/«aldri»-påstander når de bare gjør alternativet lett å avvise; bruk dem bare når overgeneraliseringen er en relevant misoppfatning.
- Skriv kort om **svarenes opphav i quizens `description`**, som vises på introskjermen: Kommer fasiten fra den vedlagte kilden, er svarene vurdert av deg, eller er det en blanding (for eksempel kildefasit for flervalg og egne svarforslag til fritekst)? Dette skal vanligvis ikke gjentas på hvert spørsmål.
- `explanation` skal først og fremst lære bort: forklar direkte hvorfor det riktige svaret er riktig, og trekk fram et nærliggende alternativ bare når forskjellen er faglig lærerik. Ikke skriv «er markert i kilden», «første/tredje alternativ er riktig» eller gjenta at noe er uoffisielt i hver forklaring. Ta med kildeavvik eller usikkerhet **bare når det er vesentlig for faglig riktighet**, for eksempel tvetydigheten mellom GB og GiB eller en fasit som motsier et diagram. Vær tydelig og trygg når svaret er klart.
- Skriv forklaringene konsist, men konseptuelt nyttige. Forklar mekanismen eller ideen bak svaret, og legg til et eksempel, en huskeregel eller nyttig kontekst når det faktisk hjelper (for eksempel at NoSQL ofte tolkes som «Not Only SQL», eller hvilke datamodeller begrepet omfatter). Vis nødvendige steg i beregninger og kode/SQL. Ikke rebutter hvert åpenbart feil distraktoralternativ og ikke legg til generiske «ikke X»-setninger; ta opp alternativer bare når de synliggjør en vanlig misoppfatning eller viktig faglig forskjell. Hvis et distraktoralternativ er et relevant begrep i en annen sammenheng, kan du gjerne forklare det kort i den sammenhengen (for eksempel Availability hører til CAP, ikke ACID). Mer detalj skal bety mer læring, ikke bare flere ord: hold enkle fakta korte og bruk noen fokuserte setninger for komplekse emner.
- Når en oppgave avhenger av en figur, et diagram, en tabell eller et skjermbilde som ikke kan vises i quizzen, skal `text` inneholde en konkret, tilstrekkelig beskrivelse til at spørsmålet kan løses uten originalbildet. Ta med relevante etiketter, noder/aktører, piler eller relasjoner, rekkefølge/flyt, tall/akser og viktige input-/outputverdier. Ikke skriv bare «figuren viser ...» eller en vag oppsummering; beskriv akkurat det visuelle beviset som skiller riktig svar fra alternativene. Kontroller beskrivelsen mot kilden og hold den relevant, ikke spekulativ.
- Hvis kilden ber om flere svar, men quizformatet bare kan ha ett korrekt svar, gjør oppgaven om til et enkeltvalg mellom svarsett (for eksempel «Hvilken kombinasjon ...?») slik at faglig innhold beholdes og nøyaktig ett svar er korrekt. Opplys kort om slik tilpasning i `description` når den påvirker quizens utforming.
- Nye presiseringer av quizkvalitet gjelder framtidige quizer; ikke gå tilbake og endre allerede opprettede quizer med mindre brukeren ber om det.
- Gjør essay-/fritekstoppgaver fra kilden til `OPEN_ENDED`: behold selve oppgaven i `text`. De to svaralternativene er en **selvevaluering**, ikke fasitsvar på fagspørsmålet: `Yes` (`isCorrect: true`) og `No` (`isCorrect: false`) på engelsk, `Ja` og `Nei` på norsk, osv. `explanation` skal gi et utfyllende svarforslag og en punktliste over momenter et godt svar bør dekke. Hvis kilden ikke har offisiell fritekstfasit, opplys om dette én gang i `description`, ikke i hver forklaring. Appens hensikt er å spørre om brukeren føler de har forstått oppgaven før selvevalueringen; ikke legg dette UI-spørsmålet inn i den opprinnelige oppgaveteksten.
- Ikke utelat større eller visuelt krevende oppgaver (for eksempel oppgaver som krever at studenten tegner eller tolker et ER-diagram) selv om quizformatet ikke kan gjenskape hele besvarelsen. Lag dem som `OPEN_ENDED` med en kort, konkret oppgavebeskrivelse i `text`: angi hva slags diagram/materiale oppgaven inneholder, hva studenten skal gjøre eller finne, og legg til «Se originaloppgaven i `<kildesti>` for hele diagrammet og detaljene» når kilden er lokal. Bruk Ja/Nei som selvevaluering og forklar i `explanation` hva et godt svar bør inneholde. Ikke dikt opp detaljer som mangler i quizvisningen.
- Hvert korrekt valgt svar gir 1 poeng i spillet, uansett poengvekten i originaloppgaven. Et «Ja» på `OPEN_ENDED` betyr ett **selvrapportert** poeng, ikke at besvarelsen er vurdert som korrekt. Høy original poengvekt kan være en pekepinn om høyere `difficulty` (`HARD`/`EXPERT`), men vurder også oppgavens faktiske kompleksitet; ikke omregn poeng til quizpoeng.

## Språk og stil

- Bruk sentence case i titler og overskrifter, ikke Title Case. Skriv naturlige, tydelige setninger, og bruk semikolon sparsomt. Punktum, komma og vanlige bindeord er som regel bedre.
- Unngå AI-aktige standardfraser, fyllstoff, kunstige kontraster og unødvendige oppsummeringer. Si det som trengs direkte, med en naturlig tone.

## Format

Quiz-objektet må ha `id`, `title`, `categoryName`, `difficulty`, `tags`, `questionCount`, `plays` og `questions`. `topic` og `description` kan tas med. Hvert spørsmål må ha `id`, `text`, `type`, `difficulty` og `answers`; `explanation` anbefales. Hvert svar må ha `id`, `text` og boolsk `isCorrect`. Bruk `plays: 0` for nye quizer og la `questionCount` være lik lengden på `questions`. `title` er høyst 200 tegn, `description` høyst 2000; bruk meningsfulle emneknagger, høyst 20 med maks 50 tegn hver.

Gyldige `difficulty`-verdier: `EASY`, `MEDIUM`, `HARD`, `EXPERT`. Gyldige `type`-verdier: `MULTIPLE_CHOICE`, `TRUE_FALSE`, `OPEN_ENDED`. Lag unike, stabile ID-er: quizprefiks i quiz-ID-en, og for spørsmål og svar inkluder kildens spørsmålsnummer og svaralternativets opprinnelige rekkefølge (f.eks. `sql_eksamen_q03_a02`). Behold spørsmålene i kilderekkefølge i listen; spillet kan stokke svaralternativer ved visning. Ikke baser ID-ene på den stokkede visningsrekkefølgen.

JSON må være gyldig: doble anførselstegn, ingen kommentarer eller hengende komma. I strenger med Markdown-kodeblokker: bevar linjeskift med JSON-escape `\n`, og behold de faktiske mellomrommene som utgjør innrykk etter linjeskiftene; escape anførselstegn riktig. Ikke komprimer flerlinjet kode til én linje eller gjett manglende innrykk. Nåværende Rich-visning tolker ikke nødvendigvis Markdown-gjerder som syntaksfarget kode; bevar likevel kilden korrekt. Ikke innfør egne poeng-, fasit- eller kildefelt som ikke støttes av modellen.

## Lite, komplett formateksempel

Dette viser tre spørsmålstyper, ikke en full quiz på standardantallet 10:

```json
{
  "id": "sql_demo",
  "title": "SQL – formateksempel",
  "categoryName": "SQL",
  "difficulty": "MEDIUM",
  "tags": ["sql", "spørringer"],
  "questionCount": 3,
  "plays": 0,
  "topic": "Databaser",
  "description": "Eksempel på støttet quizformat. Fritekstsvar er forslag laget for denne quizen, ikke offisiell fasit.",
  "questions": [
    {
      "id": "sql_demo_q01",
      "text": "Hvilken SQL-klausul filtrerer rader før gruppering?",
      "type": "MULTIPLE_CHOICE",
      "difficulty": "MEDIUM",
      "explanation": "WHERE filtrerer enkeltrader før GROUP BY. HAVING filtrerer grupper etter gruppering.",
      "answers": [
        {"id": "sql_demo_q01_a01", "text": "WHERE", "isCorrect": true},
        {"id": "sql_demo_q01_a02", "text": "HAVING", "isCorrect": false},
        {"id": "sql_demo_q01_a03", "text": "ORDER BY", "isCorrect": false},
        {"id": "sql_demo_q01_a04", "text": "LIMIT", "isCorrect": false}
      ]
    },
    {
      "id": "sql_demo_q02",
      "text": "COUNT(*) teller også rader der enkelte kolonner er NULL.",
      "type": "TRUE_FALSE",
      "difficulty": "MEDIUM",
      "explanation": "COUNT(*) teller rader. COUNT(kolonne) teller bare ikke-NULL-verdier i den kolonnen.",
      "answers": [
        {"id": "sql_demo_q02_a01", "text": "True", "isCorrect": true},
        {"id": "sql_demo_q02_a02", "text": "False", "isCorrect": false}
      ]
    },
    {
      "id": "sql_demo_q03",
      "text": "Forklar forskjellen mellom WHERE og HAVING med et eksempel.",
      "type": "OPEN_ENDED",
      "difficulty": "MEDIUM",
      "explanation": "WHERE velger rader før gruppering, mens HAVING filtrerer gruppene etter GROUP BY.\nVurder ditt eget svar opp mot disse momentene:\n- WHERE filtrerer rader før gruppering.\n- HAVING filtrerer grupper etter GROUP BY.\n- Et konkret eksempel viser begge klausulene på riktige stadier.",
      "answers": [
        {"id": "sql_demo_q03_a01", "text": "Ja", "isCorrect": true},
        {"id": "sql_demo_q03_a02", "text": "Nei", "isCorrect": false}
      ]
    }
  ]
}
```

## Sjekk før levering

- Filen ligger i `local/`, er gyldig UTF-8-JSON og kan leses av `quiz_loader.get_quiz_from_file` / `Quiz.from_dict`.
- `questionCount` stemmer, ID-er er unike og stabile, alle enumverdier og påkrevde felt er riktige, og hvert spørsmål har nøyaktig ett korrekt svar.
- Vanlige oppgaver har passende antall svar; kildeoppgaver er fullstendig dekket i riktig språk og rekkefølge; `OPEN_ENDED` har Ja/Nei eller Yes/No etter språk og et utfyllende svarforslag med vurderingsmomenter.
- `description` opplyser om fasitens opphav; `explanation` forklarer fagstoffet uten gjentatte metakommentarer. Reelle fasitkonflikter er tydelig merket; kodeeksempler og escapede linjeskift er kontrollert uten å kjøre ubetrodd kode.
- Distraktorene er gjennomgått for faglig nærhet og balanse: hvert feilalternativ er en troverdig misoppfatning eller forveksling fra samme tema, ikke et absurd eller uvedkommende svar. Riktig svar skiller seg ikke systematisk ut i lengde eller detaljnivå, og det finnes fortsatt bare én forsvarlig fasit.
