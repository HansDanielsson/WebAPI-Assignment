# 📌 Rättningsrapport – ykweb25v1-the-assignment-HansDanielsson

## 🎯 Uppgiftens Krav:
Uppgiftsbeskrivning – Backendprojekt med .NET och Web API
Mål:
Syftet med uppgiften är att skapa ett backend-API i .NET där användare kan registrera sig,
begära en API-nyckel och använda denna för att få åtkomst till skyddade resurser.
Uppgift
Du ska bygga ett Web API i .NET som uppfyller följande krav:
1. Användarregistrering
o En användare ska kunna registrera sig i systemet.
o Användaren ska kunna logga in.
o Du väljer inloggningsstrategi:
▪ Individuella konton (med e-post och lösenord)
2. API-nyckel
o Efter registrering och inloggning ska användaren kunna begära en API-nyckel.
o API-nyckeln ska sparas i databasen och kopplas till användaren.
3. Skyddade API-slutpunkter med CRUD-funktionalitet
o Du ska skapa minst en resurs (t.ex. recept, sportresultat, speldata, personliga
anteckningar) som användaren kan hantera via CRUD:
▪ Create – Lägga till data.
▪ Read – Hämta data.
▪ Update – Ändra befintlig data.
▪ Delete – Ta bort data.
o Alla CRUD-operationer ska kräva giltig API-nyckel.
o API-nyckeln ska skickas med i anropet och valideras innan data returneras eller
ändras.
4. Databas
o Du väljer:
▪ Entity Framework + SQL (här bör inMemory användas)
Tekniska krav
• Projektet ska vara ett .NET Web API.
• Skyddade slutpunkter ska returnera HTTP 401 Unauthorized vid ogiltig eller saknad API-
nyckel.
• CRUD-funktionalitet ska vara korrekt implementerad.
• All kommunikation med databasen ska ske via ORM (Entity Framework).
• API:et ska följa god praxis för REST.
Betygsättning
Denna uppgift bedöms med IG (icke godkänd), G (godkänd) och VG (Väl Godkänt).
För godkänt krävs:
• Användare kan registrera sig och logga in.
• Användare kan begära och få en API-nyckel.
• CRUD-funktionalitet finns för vald resurs och är skyddad med API-nyckel.
• API-nyckeln valideras korrekt vid varje anrop som skall vara skyddat.
• Databasen fungerar enligt vald lösning (SQL med EF).
• Ni använder kontroller som endpoints och hanterar logiken i dessa.
• Korrekta svarskoder skickas från ditt API.
För Väl godkänt krävs:
• Samtliga punkter från G
• Ni har valt en komplex struktur av data att returnera och använder er av DTO:er för att
begränsa informationen.
• Ni använder er av ett utökat användarobjekt med egna egenskaper
• Ni använder designmönster med tjänster och repositories
• Ni använder korrekt validering och har skapat minst en egen validering (custom
validation).
• En fungerande Swagger

Det är ok om något av kraven inte är 100% fungerande då studenterna fortfarande lär sig. Ge gärna positiv och peppande feedback.

## 🔍 ESLint-varningar:


## 🏆 **Betyg: G**
📌 **Motivering:** Projektet uppfyller huvuddelen av G-kraven: det är ett ASP.NET Core Web API med tydlig struktur (Controllers/Services/Repositories/Models/Contexts), använder Entity Framework (InMemory) via ORM, och har registrering/inloggning via ASP.NET Identity (bl.a. `app.MapIdentityApi<User>()`). Användaren kan efter inloggning begära en API-nyckel (t.ex. `POST /User/userapikey`) och nyckeln sparas på ett utökat användarobjekt (`User.ApiKey`). Skydd av resurser sker genom en egen middleware som kräver `X-Api-Key` och returnerar 401 vid saknad/ogiltig nyckel, och det finns CRUD-endpoints för minst en resurs (Notes, samt Categories).

Samtidigt finns brister som gör att helheten inte når VG och som även påverkar “korrekt implementerad CRUD” och säkerhet: `GetAll()`-endpoints verkar inte filtrera på inloggad användare (risk att användare kan läsa andras data), och det finns en oskyddad `DebugController` som exponerar användarlista. Dessutom är REST/felhantering och statuskoder inkonsekventa (t.ex. `return BadRequest(ex)` som läcker intern information och ger otydliga API-svar). Swagger/OpenAPI finns delvis (dev), men det är oklart om API-nyckel-headern (`X-Api-Key`) är dokumenterad som security scheme så att skyddade endpoints blir enkla att testa. Sammantaget: funktionaliteten för G finns och fungerar i stora drag, men säkerhets- och API-designbrister stoppar VG.

💡 **Förbättringsförslag:**  
1) Täpp till dataläckage: filtrera alla list-/read-operationer på aktuell användare (t.ex. `Where(x => x.UserId == currentUserId)` i repository/service) så att varje användare bara ser sin egen data. 2) Ta bort eller skydda `DebugController` (lägg minst `[Authorize]` och begränsa åtkomst, eller ta bort helt i inlämning). 3) Förbättra felhantering: undvik `BadRequest(ex)` i controllers (läcker intern info). Returnera konsekventa fel (t.ex. `ProblemDetails`) och logga exception server-side. 4) Se över REST-statuskoder: använd `400` för valideringsfel, `404` endast när resurs saknas, `409 Conflict` vid konflikter (t.ex. duplicerade relationer), och `201 Created` + `Location` vid skapande när det passar. 5) Gör API-nyckel-middleware mer säker: returnera generiska 401-svar utan att inkludera användare/nyckel i responsen; logga detaljer internt. 6) Swagger/OpenAPI: konfigurera `X-Api-Key` som ett security scheme och lägg på security requirement så att man kan testa skyddade endpoints direkt i UI. 7) DTO-design: undvik tunga/cykliska DTO-strukturer (t.ex. att NoteDto innehåller CategoryDto som innehåller NoteDto). Skapa “smalare” list-/summary-DTO:er för renare payloads och enklare klientanvändning.

Bra jobbat med arkitekturen (services/repositories), Identity-integrationen och att ni har både DTO:er och egen validering—det är precis den typen av byggstenar som gör att ni snabbt kan höja kvaliteten till VG när ni täpper till säkerhetsluckorna och stramar upp API-beteendet.