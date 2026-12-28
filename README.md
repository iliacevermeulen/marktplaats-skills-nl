# Marktplaats-skills voor Claude, in het Nederlands

Dertien skills waarmee Claude je helpt om tweedehands spullen te verkopen: je zoekertje, je prijs, je foto's en de antwoorden aan je kopers. Alles in gewoon Nederlands, zoals we het in Vlaanderen zeggen.

**Claude schrijft, jij beslist.** Jij plaatst je zoekertje zelf, en er vertrekt geen antwoord zonder jouw ja.

## Installeren

Je hebt de Claude-app op je computer nodig, met een betalend abonnement. Zonder abonnement heb je de tab **Code** niet.

1. Open de Claude-app, kies **Code** en kies een map op je computer.
2. Plak dit en verstuur het:

```
https://github.com/iliacevermeulen/marktplaats-skills-nl

Installeer deze skills voor al mijn projecten en controleer of /advertentie werkt.
```

3. Open een nieuwe chat in Code. Typ `/` en je ziet de skills staan.

<details>
<summary>Liever zelf in de terminal?</summary>

```bash
git clone https://github.com/iliacevermeulen/marktplaats-skills-nl.git
mkdir -p ~/.claude/skills
cp -Rn marktplaats-skills-nl/skills/* ~/.claude/skills/
```

`-n` zorgt dat een skill met dezelfde naam die je al had, blijft staan.

</details>

## Begin hier

Sleep drie tot zes foto's in de chat en typ:

```
Verkoop dit. Afhalen in [gemeente].
```

## Alle dertien

| Typ dit | Wat je krijgt |
| --- | --- |
| `/verkoop` | Alles in één keer: zoekertje, prijs en foto's |
| `/advertentie` | Je titel en beschrijving |
| `/prijs` | Wat het echt opbracht, en een vraagprijs |
| `/foto` | Welke foto eerst komt, en hoe je ze netter maakt |
| `/controle` | Alles nagekeken voor je het plaatst |
| `/plaatsen` | Je zoekertje klaar voor elke site |
| `/antwoord` | Een antwoord op één koper |
| `/onderhandel` | Antwoorden voor al je kopers, met jouw grenzen |
| `/afhalen` | Een uur en een plek om af te spreken |
| `/oplichter` | Een eerste indruk van een verdacht bericht |
| `/opnieuw` | Een nieuw plan voor een zoekertje dat blijft staan |
| `/zolder` | Veel spullen ineens, met wat de moeite is |
| `/overzicht` | Wat er verkocht is, en voor hoeveel |

Je moet de commando's niet kennen. "Help me deze kast verkopen" werkt ook.

## Claude je berichten laten lezen

Dit heb je nodig voor `/onderhandel`:

1. Installeer de extensie **Claude in Chrome** en meld je aan met hetzelfde Claude-account.
2. Ga in de Claude-app naar **Plugins**, dan **Connectoren** (Connectors), en koppel **Claude in Chrome**.
3. Meld je in Chrome zelf aan bij Facebook. Geef je wachtwoord nooit aan Claude.

Zonder Chrome werkt het ook: plak dan het bericht van je koper in de chat.

## Wat het wel en niet doet

- Het plaatst niks voor jou. Je drukt zelf op Publiceren.
- Je laagste prijs komt nooit in een zoekertje of antwoord.
- Prijzen komen van wat Claude op dat moment vindt. Klik de links zelf na.
- `/oplichter` geeft een eerste indruk, geen zekerheid.
- Je lijst met spullen staat in `~/.claude/marktplaats/` op je eigen computer. Wat je in de chat zet, gaat wel naar Claude, zoals altijd.

Iets gevonden dat raar klinkt of niet werkt? Laat het weten via **Issues**.

## Licentie

MIT, zie [LICENSE](LICENSE). Gemaakt door [Iliace Vermeulen](https://digiduckai.com), naar het idee van [marketplace-skill](https://github.com/maverickmaltin/marketplace-skill) van Maverick Maltin.

Dit project hoort niet bij Facebook, Meta, 2dehands, eBay of Anthropic.
