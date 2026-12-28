# Samenvatting Full Stack Development (semester 1, 2026-2027)

**Bronnen:** cursus *Full Stack Development* (deel t.e.m. blz. 89, ASP.NET Core MVC .NET 10), opdracht *Vacation TUI*, je notities en je eigen oefenmap (MvcMovies10, MvcMusicStore, Calculate10, Stars10, Travel10, Validator, AutomaticEncoding, PartialViews10 + SQL, VacationTUI10, Beershop).

> ⚠️ Je pdf stopt op blz. 89. **AutoMapper, areas en CRUD met EF** staan wel in de inhoudsopgave maar niet in de pdf. Ik heb ze aangevuld vanuit je Beershop- en PartialViews10SQL-projecten. Kijk op Toledo of er intussen een langere versie staat.

**Legende**

| Symbool | Betekenis |
|---|---|
| 🎯 | Theorie die je moet kunnen uitleggen |
| ✏️ | Moet je zelf kunnen coderen |
| 💡 | Extra uitleg, niet letterlijk uit de cursus |
| ⚠️ | Veelgemaakte fout |

## Inhoud

1. [Het grote plaatje](#1-het-grote-plaatje)
2. [.NET en ASP.NET Core](#2-net-en-aspnet-core)
3. [Het MVC-patroon](#3-het-mvc-patroon)
4. [Program.cs en routing](#4-programcs-en-routing)
5. [Controllers en acties](#5-controllers-en-acties)
6. [Razor](#6-razor)
7. [Model, ViewModel en gegevens doorgeven](#7-model-viewmodel-en-gegevens-doorgeven)
8. [Tag helpers en formulieren](#8-tag-helpers-en-formulieren)
9. [Validatie](#9-validatie)
10. [Partial views, layout en secties](#10-partial-views-layout-en-secties)
11. [Dependency injection](#11-dependency-injection)
12. [Entity Framework Core](#12-entity-framework-core)
13. [Het lagenmodel stap voor stap](#13-het-lagenmodel-stap-voor-stap)
14. [AutoMapper](#14-automapper)
15. [Dropdowns en Ajax](#15-dropdowns-en-ajax)
16. [Externe API's](#16-externe-apis)
17. [Session](#17-session)
18. [Beveiliging en performantie](#18-beveiliging-en-performantie)
19. [Fouten die ik in je oefeningen zag](#19-fouten-die-ik-in-je-oefeningen-zag)
20. [Zelftest](#20-zelftest)

---

## 1. Het grote plaatje

```
Browser → Controller → Service → DAO (repository) → DbContext → SQL Server
Browser ← View (HTML) ← Controller (maakt ViewModel) ←──────────────┘
```

🎯 Elke laag heeft **één taak** en kent enkel de laag eronder, via een **interface**.

| | Client-side | Server-side |
|---|---|---|
| Waar | in de browser | op de webserver |
| Talen | HTML (structuur), CSS (opmaak), JavaScript (gedrag) | C#, Java, PHP, Python |
| Taak | tonen en interactie | logica, database, beveiliging |

### Renderen 🎯

| | Server-side rendering | Client-side rendering | Gemengd |
|---|---|---|---|
| HTML gemaakt | op de server | in de browser | beide |
| Technologie | **MVC**, Razor Pages | Blazor WebAssembly | Blazor Web Apps |
| Data | in de HTML | JSON via Web API | beide |

Angular, React en Vue zijn **geen** ASP.NET-technologieën. Je combineert ze met ASP.NET Core als Web API.

---

## 2. .NET en ASP.NET Core

| | .NET Framework | .NET (vroeger .NET Core) |
|---|---|---|
| Platform | enkel Windows | Windows, macOS, Linux |
| Open source | nee | ja |
| Laatste versie | 4.8 | 10 |
| Opbouw | één groot geheel | modulair, via **NuGet**-pakketten |

- **CLR** (Common Language Runtime): voert de code uit. Doet geheugenbeheer (garbage collection), typeveiligheid, exceptions en threads.
- **Class Library**: kant-en-klare klassen voor tekst, bestanden, database …
- **LTS** (Long-Term Support): 3 jaar ondersteuning. **.NET 10 is LTS**, tot november 2028. **STS** is korter; .NET 9 is STS.

### Waarom MVC in plaats van Web Forms? 🎯

| Probleem van Web Forms | Oplossing in MVC |
|---|---|
| **Responstijd**: server controls en code-behind worden bij elke aanvraag omgezet naar HTML | je schrijft zelf HTML |
| **Bandbreedte**: *viewstate* maakt de pagina veel groter | geen viewstate |
| **Geen controle over HTML**: een Label wordt een `span`, een Panel een `div` | volledige controle |
| Code-behind is moeilijk te testen 💡 | controllers zijn te testen |

---

## 3. Het MVC-patroon

🎯

| Deel | Taak | Doet **niet** |
|---|---|---|
| **Model** | data en regels | HTML maken |
| **View** (`.cshtml`) | HTML tonen | berekenen, database aanspreken |
| **Controller** | aanvraag ontvangen, gegevens ophalen, view kiezen | HTML maken, SQL schrijven |

Voordeel: *separation of concerns*. Je kan elk deel apart aanpassen en testen.

**Mappen in een project**

| Map/bestand | Inhoud |
|---|---|
| `Controllers/` | `MovieController.cs` |
| `Models/`, `ViewModels/` | klassen |
| `Views/Movie/Index.cshtml` | view van actie `Index` in `MovieController` |
| `Views/Shared/` | `_Layout.cshtml`, partial views |
| `Views/_ViewImports.cshtml` | gedeelde `@using` en tag helpers |
| `Views/_ViewStart.cshtml` | welke layout standaard |
| `wwwroot/` | css, js, afbeeldingen |
| `appsettings.json` | instellingen, connectiestring |
| `Program.cs` | opstart, DI, pipeline |

---

## 4. Program.cs en routing

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. Diensten registreren (DI)
builder.Services.AddControllersWithViews();
builder.Services.AddDbContext<VacationDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
builder.Services.AddScoped<IVacationService, VacationService>();
builder.Services.AddScoped<IVacationDAO, VacationDAO>();

var app = builder.Build();

// 2. Middleware: volgorde is belangrijk
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}
app.UseHttpsRedirection();
app.UseRouting();
app.UseAuthorization();
app.MapStaticAssets();

// 3. Route
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}")
    .WithStaticAssets();

app.Run();
```

**Route lezen** 🎯: `/Movie/Details/5` → `MovieController.Details(5)`. `=Home` en `=Index` zijn standaardwaarden, `id?` is optioneel. `/` gaat dus naar `HomeController.Index()`.

**Project maken**: Visual Studio → *ASP.NET Core Web App (Model-View-Controller)* → .NET 10, authenticatie *None*, HTTPS aan.
⚠️ De opdrachtregel in de cursus gebruikt nog `net8.0` en SDK 8.0.100. Voor deze cursus: `dotnet new mvc -o FirstProject --framework net10.0`.

**Debuggen**: klik in de grijze rand voor een breakpoint, F5 = met debugger, Ctrl+F5 = zonder. **Hot Reload** past wijzigingen toe zonder herstart.

---

## 5. Controllers en acties

✏️ **Volledige CRUD-controller** (MvcMovies10)

```csharp
public class MovieController : Controller
{
    private readonly IMovieRepository _repository;
    public MovieController(IMovieRepository repository) => _repository = repository;

    public IActionResult Index(string? search, string? genre)
        => View(_repository.GetAll(search, genre));

    public IActionResult Details(int id)
    {
        var movie = _repository.GetById(id);
        return movie is null ? NotFound() : View(movie);
    }

    public IActionResult Create() => View(new Movie());      // GET: leeg formulier

    [HttpPost]                                               // POST: verwerken
    [ValidateAntiForgeryToken]
    public IActionResult Create(Movie movie)
    {
        if (!ModelState.IsValid) return View(movie);         // fouten tonen
        _repository.Add(movie);
        TempData["Flash"] = "Movie added successfully.";
        return RedirectToAction(nameof(Index));              // Post-Redirect-Get
    }

    public IActionResult Delete(int id)
    {
        var movie = _repository.GetById(id);
        return movie is null ? NotFound() : View(movie);
    }

    [HttpPost, ActionName("Delete")]
    [ValidateAntiForgeryToken]
    public IActionResult DeleteConfirmed(int id)
    {
        if (!_repository.Delete(id)) return NotFound();
        return RedirectToAction(nameof(Index));
    }
}
```

🎯 **Begrippen**

- **GET** toont, **POST** verwerkt.
- **Model binding**: ASP.NET vult parameters uit de URL, de querystring of het formulier. Match op **naam**.
- **Post-Redirect-Get**: na een geslaagde POST altijd `RedirectToAction`. Anders wordt het formulier opnieuw verstuurd als de gebruiker ververst.
- `[ValidateAntiForgeryToken]` beschermt tegen **CSRF**.
- `ActionName("Delete")` is nodig omdat C# geen twee methodes `Delete(int id)` toelaat.

| Resultaat | Gebruik |
|---|---|
| `View(model)` | HTML-pagina |
| `PartialView("_X", model)` | stuk HTML (Ajax) |
| `RedirectToAction("Index")` | naar andere actie |
| `Json(data)` | JSON |
| `NotFound()` / `BadRequest()` | 404 / 400 |

---

## 6. Razor

**Razor** mengt C# met HTML in `.cshtml`-bestanden. `@` schakelt van HTML naar C#.

```cshtml
@model IEnumerable<Movie>            @* type van Model *@
@{ var total = Model.Count(); }      @* codeblok: puntkomma nodig *@

<p>Aantal: @total</p>                @* uitdrukking: geen puntkomma *@
<p>Vorige week: @(DateTime.Now.AddDays(-7))</p>    @* haakjes bij complexe uitdrukking *@
<p>@@seppe</p>                       @* toont @seppe *@

@if (total == 0) { <p>Geen films</p> }
else
{
    <ul>
        @foreach (var movie in Model) { <li>@movie.Title</li> }
    </ul>
}

@{
    if (DateTime.Now.Hour < 12) { @:Goeiemorgen }          @* @: = één regel tekst *@
    else { <text>Goeiemiddag</text> }                      @* text-tag = tekst zonder element *@
}
```

| Commentaar | Zichtbaar in de browser? |
|---|---|
| `@* … *@` | nee |
| `<!-- … -->` | ja, in de paginabron |

- **Voorwaardelijk attribuut**: `checked="@isDone"` verdwijnt volledig bij `false` of `null`.
- **Automatic encoding** 🎯: Razor zet `<script>` om naar `&lt;script&gt;`. Dat beschermt tegen XSS. `@Html.Raw(x)` zet dat uit.

---

## 7. Model, ViewModel en gegevens doorgeven

🎯

| | Model (domain model) | ViewModel |
|---|---|---|
| Stelt voor | een begrip uit de toepassing | wat **één view** nodig heeft |
| In de database | ja, via EF | nee |
| Extra velden | nee | ja, bv. `ConfirmPrice`, dropdownlijst |
| Validatie | bedrijfsregels | invoervalidatie |
| Map | `Domain` / `EntitiesDB` | `ViewModels` |

**Waarom geen entiteit rechtstreeks naar de view?** De pagina en de database zouden aan elkaar vastzitten, je stuurt te veel gegevens mee, en een gebruiker zou velden kunnen meesturen die hij niet mag wijzigen (*overposting* 💡).

```csharp
Product product = new Product { Name = vm.Name, Price = vm.Price, Stock = vm.Stock };
// ConfirmPrice wordt niet gekopieerd: enkel voor het formulier
```

### Gegevens naar de view

| | Type | Leeft | Gebruik |
|---|---|---|---|
| `View(model)` | sterk getypeerd | deze aanvraag | **altijd als het kan** |
| `ViewData["x"]` | object, casten | deze aanvraag | titel |
| `ViewBag.X` | dynamic, geen IntelliSense | deze aanvraag | iets kleins |
| `TempData["x"]` | object | tot de **volgende** aanvraag | melding na redirect |
| Session | string/JSON | zolang de sessie loopt | winkelmandje |

---

## 8. Tag helpers en formulieren

```cshtml
@model MovieVM
<form asp-action="Create" method="post">
    <div asp-validation-summary="ModelOnly" class="text-danger"></div>

    <label asp-for="Title"></label>
    <input asp-for="Title" class="form-control" />
    <span asp-validation-for="Title" class="text-danger"></span>

    <select asp-for="Gender" asp-items="Model.Genders"></select>
    <textarea asp-for="Message" rows="10"></textarea>
    <input asp-for="Password" />       @* [DataType(DataType.Password)] maakt type=password *@
    <input asp-for="Enrolled" />       @* bool wordt een checkbox *@
    <button type="submit">Opslaan</button>
</form>

<a asp-controller="Home" asp-action="Contact" asp-route-groep="vives">Contact</a>

@section Scripts { <partial name="_ValidationScriptsPartial" /> }
```

| Tag helper | Doet |
|---|---|
| `asp-for` | koppelt `id`, `name`, `type`, `value` en validatie aan een property |
| `asp-controller`, `asp-action` | bouwt de URL |
| `asp-route-x` | parameter `x` in de URL |
| `asp-items` | opties van een dropdown |
| `asp-validation-for` / `-summary` | foutmelding bij één veld / allemaal |
| `asp-append-version="true"` | versie in de URL van een bestand, zodat de browser geen oude versie toont |

⚠️ **Oefening Stars**: na een POST toont een tag helper de waarde uit **ModelState**, niet je gewijzigde model. Verhoog je `Stars` met 1, doe dan eerst `ModelState.Remove("Stars")` (of `ModelState.Clear()`).

---

## 9. Validatie

🎯 **Client-side** (JavaScript) is gebruiksvriendelijk maar te omzeilen. **Server-side** (`ModelState.IsValid`) is **altijd nodig**.

| Attribuut | Controleert |
|---|---|
| `[Required]` | ingevuld |
| `[StringLength(50, MinimumLength = 3)]` | lengte |
| `[Range(18, 100)]` | bereik |
| `[EmailAddress]`, `[Phone]`, `[Url]`, `[CreditCard]` | formaat |
| `[RegularExpression(@"…")]` | patroon |
| `[Compare(nameof(Password))]` | gelijk aan ander veld |
| `[Remote("Actie", "Controller")]` | vraagt het aan de server via Ajax |
| `[Display(Name = "…")]`, `[DataType(…)]` | geen controle, enkel weergave |

✏️ **Oefening Register, volledig**

```csharp
public class RegisterVM
{
    [Required(ErrorMessage = "Naam is verplicht")]
    [StringLength(50, MinimumLength = 3)]
    public string? Name { get; set; }

    [Required, EmailAddress]
    public string? Email { get; set; }

    [Required, Range(1000, 9999, ErrorMessage = "Postcode tussen 1000 en 9999")]
    public int? ZipCode { get; set; }                      // int? zodat Required werkt

    [Required, RegularExpression(@"^(00|\+ ?)32\d{3}/\d{6}$",
        ErrorMessage = "Formaat: 0032486/123456 of +32486/123456")]
    public string? Mobile { get; set; }

    [Required, Adult(18)]
    public int? Age { get; set; }

    [Required, Remote("IsBelgian", "Register", ErrorMessage = "Enkel inwoners van België")]
    public string? Country { get; set; }
}
```

**Eigen validator**

```csharp
public class AdultAttribute : ValidationAttribute
{
    private readonly int _minimum;
    public AdultAttribute(int minimum) => _minimum = minimum;

    protected override ValidationResult? IsValid(object? value, ValidationContext context)
        => value is null || (int)value >= _minimum          // null laat je over aan [Required]
            ? ValidationResult.Success
            : new ValidationResult($"Je moet minstens {_minimum} jaar zijn");
}
```

**Remote validator**: de actie geeft **`true` als de waarde geldig is**.

```csharp
public JsonResult IsBelgian(string country)
    => Json(country.Equals("België", StringComparison.OrdinalIgnoreCase));
```

⚠️ `[Required]` op een gewone `int` doet niets: een `int` is altijd 0 of meer. Gebruik `int?`.
⚠️ `[Remote]` werkt enkel in de browser. Controleer het in je POST-actie nog eens.

**ModelState** bevat de ingestuurde waarden en foutmeldingen. Zelf een fout toevoegen: `ModelState.AddModelError("", "Database niet bereikbaar");`. Een lege sleutel toont ze enkel in de summary.

---

## 10. Partial views, layout en secties

**Partial view** 🎯: herbruikbaar stuk view, **zonder layout**. Naam begint met `_`.

```cshtml
@foreach (var item in Model)
{
    <partial name="_TileView" model="item" />
    @* of: @await Html.PartialAsync("_TileView", item) *@
}
```

**Layout** (`_Layout.cshtml`): gemeenschappelijke kop, menu en voet. `@RenderBody()` toont de view.

✏️ **Oefening Change Section**: één pagina met een eigen footer.

```cshtml
@* _Layout.cshtml *@
<footer>
    @if (IsSectionDefined("Footer")) { @await RenderSectionAsync("Footer") }
    else { <p>&copy; @DateTime.Now.Year - Algemene footer</p> }
</footer>
@await RenderSectionAsync("Scripts", required: false)
```

```cshtml
@* Privacy.cshtml *@
@section Footer { <p>&copy; @DateTime.Now.Year - My Privacy page</p> }
```

⚠️ Zonder `required: false` geeft elke view die de sectie niet invult een fout.

---

## 11. Dependency injection

🎯 **Dependency Inversion Principle**: een klasse hangt af van een **interface**, niet van een concrete klasse.

```csharp
// Fout: vast gekoppeld
private readonly VacationDAO _dao = new VacationDAO();

// Goed: via de constructor
private readonly IVacationDAO _dao;
public VacationService(IVacationDAO dao) => _dao = dao;
```

**Voordelen**: losse koppeling, testbaar met een *mock*, je vervangt een implementatie (bv. Oracle in plaats van SQL Server) op één plaats.

Drie vormen: **constructor injection** (die gebruiken wij), setter injection, interface injection.

| | `IServiceCollection` | `IServiceProvider` |
|---|---|---|
| Wat | lijst met registraties | maakt en levert de objecten |
| Wanneer | bij het instellen (`builder.Services`) | tijdens het uitvoeren |

### Levensduur 🎯

| | Nieuw object | Gebruik |
|---|---|---|
| `AddTransient` | telkens als je het vraagt | licht, zonder toestand |
| `AddScoped` | **één per HTTP-aanvraag** | DbContext, DAO, service |
| `AddSingleton` | één voor de hele applicatie | cache, in-memory repository |

⚠️ Een singleton mag niet rechtstreeks een scoped service gebruiken en moet *thread-safe* zijn.
⚠️ Foutmelding *"Unable to resolve service for type 'IVacationService'"* = je vergat de registratie in `Program.cs`.

---

## 12. Entity Framework Core

**ORM** (Object-Relational Mapper) 🎯: vertaalt tussen C#-objecten en databasetabellen. Je schrijft **LINQ**, EF maakt er SQL van.

| Begrip | Betekenis |
|---|---|
| **DbContext** | sessie met de database (Unit of Work + Repository) |
| **DbSet\<T\>** | tabel |
| **Entiteit** | klasse = tabel, property = kolom |
| **Navigatieproperty** | `vacation.Region`: gerelateerd object |
| **Provider** | pakket per databank (SqlServer, SQLite, InMemory …) |
| **Migratie** | bijhouden van wijzigingen aan het schema |

| | Code-first | **Database-first** |
|---|---|---|
| Start | C#-klassen | bestaande database |
| Commando | `dotnet ef migrations add X` en `dotnet ef database update` | `Scaffold-DbContext` |

**NuGet**: `Microsoft.EntityFrameworkCore.SqlServer`, `.Tools`, `.Design`.

✏️ **Scaffolden** (Package Manager Console, *Default project* = Domain):

```powershell
Scaffold-DbContext -Connection "Server=.\SQL25_VIVES; Database=StudentDB27; Trusted_Connection=True; TrustServerCertificate=True; MultipleActiveResultSets=true;" -Provider Microsoft.EntityFrameworkCore.SqlServer -OutputDir "EntitiesDB" -ContextDir "DataDB" -Context "StudentDbContext"
```

`-Force` overschrijft bestaande klassen na een wijziging in de database. ⚠️ Haal daarna de connectiestring uit de gegenereerde context en zet hem in `appsettings.json`:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=.\\SQL25_VIVES; Database=StudentDB27; Trusted_Connection=True; TrustServerCertificate=True;"
}
```

### LINQ die je nodig hebt ✏️

```csharp
await _context.Beers
    .AsNoTracking()                          // enkel lezen: sneller
    .Include(b => b.BrouwernrNavigation)     // join, anders is de navigatie null
    .Where(b => b.Brouwernr == id)
    .OrderBy(b => b.Naam)
    .ToListAsync();                          // pas hier gaat de query naar de database
```

### CRUD

```csharp
public async Task<Beer?> FindByIdAsync(int id) => await _context.Beers.FindAsync(id);

public async Task AddAsync(Beer entity)
{
    await _context.Beers.AddAsync(entity);
    await _context.SaveChangesAsync();
}
public async Task UpdateAsync(Beer entity)
{
    _context.Beers.Update(entity);
    await _context.SaveChangesAsync();
}
public async Task DeleteAsync(Beer entity)
{
    _context.Beers.Remove(entity);
    await _context.SaveChangesAsync();
}
```

⚠️ Zonder `SaveChangesAsync()` gebeurt er niets in de database.

**async/await** 🎯: de server kan andere aanvragen behandelen terwijl de database antwoordt. Gebruik het door de hele keten: controller → service → DAO.

**InMemory-database**: `options.UseInMemoryDatabase("Naam")`. Handig voor tests; alles is weg als de app stopt.

---

## 13. Het lagenmodel stap voor stap

✏️🎯 **Dit is de standaardopdracht** (Vacation TUI, Beershop). Leer deze volgorde.

| Project | Inhoud | Verwijst naar |
|---|---|---|
| `X.Domain` | `EntitiesDB/`, `DataDB/XDbContext` | — |
| `X.Repository` | `Interfaces/IXDAO`, `XDAO` | Domain |
| `X.Services` | `Interfaces/IXService`, `XService` | Domain, Repository |
| `X` (web) | controllers, viewmodels, views | allemaal |

1. Maak de solution en de drie class libraries. Leg de **projectverwijzingen**.
2. NuGet-pakketten voor EF installeren.
3. Database maken en **scaffolden** in Domain.
4. **DAO** met interface:

```csharp
public interface IVacationDAO
{
    Task<IEnumerable<Vacation>> GetByRegionAsync(int regionId);
}

public class VacationDAO : IVacationDAO
{
    private readonly VacationDbContext _context;
    public VacationDAO(VacationDbContext context) => _context = context;

    public async Task<IEnumerable<Vacation>> GetByRegionAsync(int regionId)
        => await _context.Vacations.AsNoTracking()
            .Include(v => v.Region)
            .Where(v => v.RegionId == regionId)
            .ToListAsync();
}
```

5. **Service** met interface (hier komt later de bedrijfslogica):

```csharp
public class VacationService : IVacationService
{
    private readonly IVacationDAO _dao;
    public VacationService(IVacationDAO dao) => _dao = dao;
    public Task<IEnumerable<Vacation>> GetByRegionAsync(int regionId) => _dao.GetByRegionAsync(regionId);
}
```

6. Connectiestring in `appsettings.json`, alles registreren in `Program.cs` (zie hoofdstuk 4).
7. **ViewModel** met enkel wat de view toont.
8. **Controller**:

```csharp
public async Task<IActionResult> Index(int regionId)
{
    try
    {
        var vacations = await _vacationService.GetByRegionAsync(regionId);
        return View(_mapper.Map<List<VacationVM>>(vacations));
    }
    catch
    {
        ModelState.AddModelError("", "De vakanties konden niet geladen worden");
        return View(new List<VacationVM>());
    }
}
```

9. **View** met een partial per tegel:

```cshtml
@model IEnumerable<VacationVM>
<div asp-validation-summary="ModelOnly" class="text-danger"></div>
<div class="row">
    @foreach (var item in Model) { <partial name="DisplayTemplates/_TileView" model="item" /> }
</div>
```

```cshtml
@model VacationVM
<div class="col-md-4">
    <h3>@Model.NameHotel</h3>
    <img src="~/images/@Model.Photo" alt="@Model.NameHotel" asp-append-version="true" />
    <p>@for (var i = 0; i < Model.Stars; i++) { <span>★</span> }</p>
    <p>Score: @Model.Score</p>
</div>
```

10. **Navigatie** in `_Layout.cshtml`:

```cshtml
<a asp-controller="Vacation" asp-action="Index" asp-route-regionId="1">Kust</a>
<a asp-controller="Vacation" asp-action="Index" asp-route-regionId="2">Ardennen</a>
```

💡 Kolommen van het type `nchar(50)` worden aangevuld met spaties. Gebruik `nvarchar`, of `.Trim()`.

### Generieke interface

```csharp
public interface IDAO<T> where T : class
{
    Task<IEnumerable<T>?> GetAllAsync();
    Task<T?> FindByIdAsync(int id);
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(T entity);
}

public interface IBeerDAO : IDAO<Beer>             // extra methodes erbij
{
    Task<IEnumerable<Beer>> GetBeersByBrewery(int brouwerId);
}

builder.Services.AddScoped<IDAO<Brewery>, BreweryDAO>();
```

🎯 **Generics**: `T` is een plaatshouder voor een type. Je schrijft de code één keer en houdt typecontrole.

---

## 14. AutoMapper

Kopieert properties met **dezelfde naam** automatisch van entiteit naar ViewModel. Andere namen stel je zelf in.

```csharp
public class AutoMapperProfile : Profile
{
    public AutoMapperProfile()
    {
        CreateMap<Brewery, BreweryVM>();
        CreateMap<Beer, BeerVM>()
            .ForMember(dest => dest.BrouwerNaam,
                       opts => opts.MapFrom(src => src.BrouwernrNavigation.Naam))
            .ForMember(dest => dest.SoortNaam,
                       opts => opts.MapFrom(src => src.SoortnrNavigation.Soortnaam));
    }
}
```

Registreren: `builder.Services.AddAutoMapper(typeof(Program));`
Gebruiken: `var vms = _mapper.Map<List<BeerVM>>(beers);`

⚠️ Vergeet je `.Include(...)` in de DAO, dan is `BrouwerNaam` leeg.

---

## 15. Dropdowns en Ajax

**Dropdown vullen**: `new SelectList(lijst, "waardeveld", "tekstveld", geselecteerd)`.

```csharp
model.Breweries = new SelectList(await _breweryService.GetAllAsync(), "Brouwernr", "Naam");
```

```cshtml
<select asp-for="BreweryNumber" asp-items="Model.Breweries">
    <option value="">Maak een keuze</option>
</select>
```

⚠️ Geef de eerste optie `value=""`. Zonder `value` stuurt de browser de **tekst** mee.
⚠️ Na een POST is de lijst weg: vul de dropdown **opnieuw** voor je de view toont.

**Drie versies in Beershop**

| Versie | Wat gebeurt er |
|---|---|
| Met knop | volledige pagina herladen |
| Zonder knop | `$("#id").on("change", () => $("form").trigger("submit"))` |
| **Ajax** | enkel een stuk van de pagina wordt vervangen |

✏️ **Ajax met jquery-unobtrusive-ajax**

```cshtml
<form asp-action="GetBeersByBreweryAjax"
      data-ajax="true" data-ajax-method="POST"
      data-ajax-mode="replace" data-ajax-update="#content"
      data-ajax-loading="#divloading">
    <select asp-for="BreweryNumber" asp-items="Model.Breweries">…</select>
</form>
<img id="divloading" src="~/image/spinner-sm.gif" style="display:none" alt="Bezig met laden" />
<div id="content"></div>
```

```csharp
[HttpPost]
public async Task<IActionResult> GetBeersByBreweryAjax(BreweryBeersVM model)
{
    var beers = await _beerServices.GetBeersByBrewery(model.BreweryNumber);
    return PartialView("_SearchBeersPartial", _mapper.Map<List<BeerVM>>(beers));   // geen View!
}
```

---

## 16. Externe API's

✏️ **Oefening Travel**: landen ophalen.

```csharp
public async Task<List<CountryItem>> GetCountriesAsync()
{
    using var response = await _httpClient.GetAsync(_apiBaseUrl);
    response.EnsureSuccessStatusCode();
    var json = await response.Content.ReadAsStringAsync();
    return JsonConvert.DeserializeObject<CountryApiDto>(json)?.Data ?? new List<CountryItem>();
}
```

- **DTO** (Data Transfer Object): klasse met de vorm van het JSON-antwoord.
- De URL staat in `appsettings.json` en lees je via `IConfiguration` (staat automatisch in DI).
- 💡 Maak niet bij elke aanvraag een `new HttpClient()`. Registreer `builder.Services.AddHttpClient<ITravelServices, TravelService>();` en vraag de `HttpClient` in de constructor.

**Niet vertrekken in het weekend** (server-side):

```csharp
if (vm.StartDate.DayOfWeek is DayOfWeek.Saturday or DayOfWeek.Sunday)
    ModelState.AddModelError(nameof(vm.StartDate), "Vertrekken in het weekend kan niet");
int days = (vm.EndDate - vm.StartDate).Days;
```

---

## 17. Session

Gegevens per gebruiker bewaren tussen aanvragen, bv. een winkelmandje.

```csharp
builder.Services.AddSession(o =>
{
    o.Cookie.Name = "be.VIVES.Session";
    o.IdleTimeout = TimeSpan.FromMinutes(20);
});
app.UseSession();        // na UseRouting, vóór MapControllerRoute
```

Session bewaart enkel tekst en bytes. Met **extension methods** sla je objecten op als JSON:

```csharp
public static class SessionExtensions
{
    public static void SetObject(this ISession session, string key, object? value)
        => session.SetString(key, JsonConvert.SerializeObject(value));

    public static T? GetObject<T>(this ISession session, string key)
    {
        var value = session.GetString(key);
        return value == null ? default : JsonConvert.DeserializeObject<T>(value);
    }
}

HttpContext.Session.SetObject("cart", cart);
var cart = HttpContext.Session.GetObject<CartVM>("cart");
```

🎯 **Extension method**: methode toevoegen aan een bestaande klasse zonder die te wijzigen. Statische klasse + statische methode + `this` voor de eerste parameter.

---

## 18. Beveiliging en performantie

| Gevaar | Wat | Bescherming |
|---|---|---|
| **XSS** | aanvaller plaatst JavaScript in je pagina | automatische encoding; geen `Html.Raw` op invoer |
| **CSRF** | andere site verstuurt een formulier in jouw naam | `[ValidateAntiForgeryToken]` |
| **SQL-injectie** 💡 | SQL in een invoerveld | LINQ gebruikt parameters |
| **Overposting** 💡 | extra velden meesturen | ViewModel |

⚠️ Bij een teksteditor zoals **TinyMCE** heb je `Html.Raw` nodig om de opmaak te tonen. Zuiver de HTML dan eerst (bv. met het pakket HtmlSanitizer 💡).

**Bundling** = meerdere bestanden samenvoegen (minder aanvragen). **Minification** = spaties en commentaar verwijderen (kleinere bestanden). Meten met Chrome DevTools → *Network*.

**LibMan**: rechtsklik project → *Add → Client-Side Library*. Pakketten komen in `wwwroot/lib`.

---

## 19. Fouten die ik in je oefeningen zag

Goed om te weten voor een examen; ik heb niets in je projecten gewijzigd.

| Waar | Probleem | Oplossing |
|---|---|---|
| **Validator**, `IsEmailExist` | `[Remote]` verwacht `true` = **geldig**. Nu wordt `abc@gmail.com` aanvaard en elk ander adres geweigerd | `return Json(!isExist);` |
| **Beershop**, `IdleTimeout` | staat op **1 seconde** (commentaar zegt "default"). De sessie is meteen leeg | standaard is 20 minuten |
| **Beershop**, `getBeersByAlcohol.cshtml` | `foreach` over `Model.Beers!` crasht als `Beers` null is (ongeldige invoer of databasefout) | `Model.Beers ?? []` of een null-controle |
| **Beershop**, `AlcoholPercentage` | `[Required]` op `int` werkt niet; de eerste keer zoekt hij op 0 % | `int?` |
| **Beershop**, Ajax-actie | `Thread.Sleep(2000)` blokkeert een thread | `await Task.Delay(2000)` (enkel om de spinner te testen) |
| **Beershop**, Ajax-view | `data-ajax-failure="Failure"` maar de functie `Failure` bestaat niet; `asp-items` staat er dubbel | functie toevoegen, dubbele tekst weg |
| **Travel10** | `new HttpClient()` per aanvraag | `AddHttpClient` |

---

## 20. Zelftest

<details><summary>1. Beschrijf wat er gebeurt als een gebruiker op "Kust" klikt.</summary>

De link gaat naar `/Vacation?regionId=1`. Routing kiest `VacationController.Index` en model binding vult `regionId`. De controller vraagt de vakanties aan de service, die aan de DAO, die via de DbContext een SQL-query uitvoert. De controller zet de entiteiten om naar ViewModels en geeft ze aan de view. Razor maakt HTML en die gaat naar de browser.
</details>

<details><summary>2. Verschil tussen AddScoped en AddSingleton? Welke voor een DbContext?</summary>

Scoped: één object per HTTP-aanvraag. Singleton: één voor de hele applicatie. Een DbContext is scoped: hij is niet thread-safe en hoort bij één aanvraag.
</details>

<details><summary>3. Waarom server-side validatie als de browser al controleert?</summary>

Client-side validatie kan je omzeilen (JavaScript uitzetten, zelf een aanvraag sturen). Alleen de server is te vertrouwen.
</details>

<details><summary>4. `beer.BrouwernrNavigation` is null. Waarom?</summary>

De gerelateerde gegevens zijn niet geladen. Voeg `.Include(b => b.BrouwernrNavigation)` toe in de DAO.
</details>

<details><summary>5. Waarom RedirectToAction na een geslaagde POST?</summary>

Post-Redirect-Get: anders verstuurt verversen (F5) het formulier opnieuw en maak je dubbele records.
</details>

<details><summary>6. ViewBag of TempData voor een melding na een redirect?</summary>

TempData. ViewBag bestaat enkel in de huidige aanvraag en is na de redirect weg.
</details>

<details><summary>7. Wat geeft `@("&lt;b&gt;hallo&lt;/b&gt;")` weer?</summary>

De letterlijke tekst met de tags zichtbaar. Razor codeert automatisch. Met `@Html.Raw` zou je vette tekst zien.
</details>

<details><summary>8. Wat zijn de drie grote delen van MVC en hun taak?</summary>

Model: data en regels. View: HTML tonen. Controller: aanvraag verwerken, gegevens ophalen en de view kiezen.
</details>

<details><summary>9. Database-first of code-first bij een bestaande database? Welk commando?</summary>

Database-first, met `Scaffold-DbContext`.
</details>

<details><summary>10. Je krijgt "Unable to resolve service for type IVacationDAO". Oplossing?</summary>

Registreren in Program.cs: `builder.Services.AddScoped<IVacationDAO, VacationDAO>();`
</details>

<details><summary>11. Waarom geeft een Ajax-actie PartialView terug en niet View?</summary>

`View` bevat ook de layout. Dan zou de hele pagina (menu, voet) in de div terechtkomen.
</details>

<details><summary>12. Noem twee problemen van Web Forms die MVC oplost.</summary>

Trage respons door het omzetten van server controls, en grote pagina's door viewstate. Ook: geen controle over de gemaakte HTML.
</details>
