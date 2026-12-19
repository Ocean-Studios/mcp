# Ocean Studios MCP

Forbind din AI til [Ocean Studios](https://oceanstudios.dk) og lad den tjekke sikkerheden i din app, forklare rapporten og rette fejlene sammen med dig.

```
Du:      Tjek min app med Ocean Studios, og ret fejlene
Din AI:  starter tjekket → læser rapporten → retter et fund ad gangen → tjekker igen
```

Serveradresse: `https://app.oceanstudios.dk/api/mcp`

Du skal have en konto på [app.oceanstudios.dk](https://app.oceanstudios.dk). Der er ingen nøgler at kopiere: første gang åbner dit AI-værktøj en side i browseren, hvor du logger ind og trykker **Tillad**.

## Kom i gang

Den nemmeste vej er siden **Forbind din AI** i appen: [app.oceanstudios.dk/forbind-ai](https://app.oceanstudios.dk/forbind-ai). Du kan også sætte det op selv:

### Claude Code

```bash
claude mcp add --scope user --transport http ocean-studios https://app.oceanstudios.dk/api/mcp
```

Åbn Claude Code, skriv `/mcp`, vælg `ocean-studios`, og tryk Tillad i browseren.

### Cursor

Læg dette i `~/.cursor/mcp.json`, og tryk Connect under Settings → MCP:

```json
{
  "mcpServers": {
    "ocean-studios": { "url": "https://app.oceanstudios.dk/api/mcp" }
  }
}
```

### Mistral (Le Chat)

Intelligence → Connectors → Tilføj connector → Custom MCP → indsæt `https://app.oceanstudios.dk/api/mcp`.

I Mistrals chat kan din AI starte tjek og forklare rapporten. Skal den også rette koden, så brug et værktøj, der har adgang til dit projekt (Claude Code, Cursor, Codex, VS Code eller Antigravity).

### Antigravity

Åbn agentens menu (…) → MCP Servers → Manage MCP Servers → View raw config, og indsæt:

```json
{
  "mcpServers": {
    "ocean-studios": { "serverUrl": "https://app.oceanstudios.dk/api/mcp" }
  }
}
```

### Codex

```bash
codex mcp add ocean-studios --url https://app.oceanstudios.dk/api/mcp
```

```bash
codex mcp login ocean-studios
```

### VS Code

```bash
code --add-mcp '{"name":"ocean-studios","type":"http","url":"https://app.oceanstudios.dk/api/mcp"}'
```

## Værktøjer

| Værktøj | Hvad det gør |
| --- | --- |
| `list_apps` | Viser dine apps, deres score og hvor mange tjek der er tilbage i denne måned |
| `get_report` | Henter den nyeste rapport for en app med alle fund |
| `get_fix_plan` | Giver en plan for at rette fundene, et ad gangen, med det vigtigste først |
| `start_scan` | Starter et sikkerhedstjek af din app (adressen udefra, og koden hvis GitHub er forbundet) |
| `get_scan` | Henter resultatet: ny score, og hvad der er rettet, stadig åbent og nyt |

## Sådan foregår et tjek

1. **Første gang beviser du, at appen er din.** `start_scan` giver en linje, der skal ind i `<head>` på forsiden (eller en DNS-record). Din AI kan sætte den ind for dig. Udgiv, og start tjekket igen.
2. **Tjekket tager 1-4 minutter.** Din AI henter selv resultatet.
3. **Din AI retter et fund ad gangen** og viser dig hver ændring, før den laver den.
4. **Udgiv rettelserne, og tjek igen.** Tjekket ser på den app, der er live, og koden på GitHub. Det kan ikke se filer, der kun ligger på din computer.

## Sikkerhed

- **Kun dit eget workspace.** Din AI ser kun det, du selv har adgang til.
- **Du bestemmer.** Du vælger, om den kun må læse rapporter eller også starte tjek.
- **Kun apps, du har bevist er dine**, bliver tjekket. Det afgøres på vores server, ikke af din AI.
- **Ocean Studios retter aldrig i din kode.** Det gør din egen AI, på din computer, og kun med dit ja.
- **Ingen adgang til indstillinger, medlemmer eller betaling.**
- **Fjern adgangen når som helst** under Forbind din AI i appen. Den stopper med det samme.

## Ansvarlig brug

Værktøjerne må kun bruges på apps, du ejer eller har ejerens skriftlige ja til at tjekke. Forsøg på at tjekke andres apps bliver afvist.

Har du fundet et sikkerhedsproblem hos os? Skriv til os via [oceanstudios.dk](https://oceanstudios.dk) i stedet for at lægge det offentligt, så retter vi det hurtigt.

## Hjælp

Skriv til os på [oceanstudios.dk](https://oceanstudios.dk), hvis noget driller.
