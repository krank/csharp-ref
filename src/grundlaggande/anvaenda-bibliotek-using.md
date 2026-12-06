# Använda bibliotek (using)

C# har ett antal inbyggda kodbibliotek. Man kan lägga till ytterligare bibliotek i ett specifikt projekt genom NuGet-paket.

## Using

Skrivs högst upp i en cs-fil för att deklarera att innehållet i ett visst bibliotek ska användas.

{% code lineNumbers="true" %}
```csharp
using System;
using System.Net;
using System.Collections.Generic;
using System.Text.Json;
```
{% endcode %}

Man kan alltid använda sig av bibliotekens innehåll utan att skriva using, men då måste man skriva hela bibliotekets namn varje gång.

### Global using

Globala using-statements skrivs ovanför alla vanliga using-statements.

```csharp
global using Raylib_cs;
```

De gör att man bara behöver skriva varje using-statement en gång per projekt. Lämpligtvis samlar man dem då i samma fil.

### Implicit usings

I nyare Dotnet-versioner ingår som standard vissa globala using-statements utan att man behöver skriva dem. I konsollprogram ingår:

{% code lineNumbers="true" %}
```csharp
using System;
using System.IO;
using System.Collections.Generic;
using System.Linq;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;
```
{% endcode %}

## Externa bibliotek via NuGet

NuGet-systemet gör det enkelt att lägga till nya extra-bibliotek som inte ingår i C# som standard.

### Via C# Dev Kit

Nyare versioner av C# Dev Kit-tillägget till VS Code gör det enkelt:

* Högerklicka på din csproj-fil
* Välj **C# Package Management** och **Add NuGet Package**.
* Skriv in **namnet** på paketet du vill lägga till, och tryck Enter. Du får nu en lista med paket med liknande namn. Välj det paket som är rätt.
* **Välj den senaste versionen.** OBS! Lita inte på att systemet fattar vilken som är den senaste; välj den högsta versions-siffran själv.

### Via terminalen

Om man känner till NuGet-paketets namn så kan man använda terminalkommandon istället. Man placerar sig då först i mappen där projektets csproj-fil ligger och sedan skriver man till exempel:

```powershell
dotnet add package Raylib-cs
```

Då kommer dotnet att upptäcka csproj-filen, lägga in en referens till biblioteket i den, och sedan se till att NuGet-paketet laddas ner och packas upp.

### Via NuGet Gallery

NuGet Gallery är ett Visual Studio Code-tillägg som gör att man kan söka efter och lägga till nya bibliotek till sitt projekt. De är packeterade som NuGet-paket, och Gallery hjälper till att hitta, laddaner och installera dem.

Man kommer åt tillägget genom att ta fram den nedre panelen (med Problems, Terminal osv).

![](<../.gitbook/assets/image (34).png>)

Därefter söker man efter det bibliotek man vill ha, till exempel Raylib eller Restsharp. Man markerar biblioteket man vill ha, sedan kan man trycka på "Install"-länken som står bredvid ens projekts csproj-fil i högerspalten.

![](<../.gitbook/assets/image (17).png>)

