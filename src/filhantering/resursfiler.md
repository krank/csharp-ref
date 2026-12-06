# Resursfiler

Ofta jobbar vi med filer som ska finnas i samma mapp som vårt program, eller i en filsökväg relativt programmet. Till exempel:

* Json-filer som ska sparas till eller läsas in
* Bildfiler som Raylib ska läsa in och rita till skärmen
* Textfiler som innehåller spelets berättelse

Dessa letar programmet alltid efter i den nuvarande mappen (**current folder**). Vad som räknas som current folder varierar.

* Har man uppdaterad dotnet och C# Dev Kit så bör det vara samma mapp som csproj-filen ligger i.
* Annars kan det vara i mappen där exe/dll-filen hamnar när projektet kompileras; leta i bin-mappen och dess undermappar.

Det är alltså väldigt bra om man kan se till så att de filer som behövs alltid automatiskt hamnar i rätt mapp.

## Kopiera filerna automatiskt till målmappen

Det här är **det rekommenderade sättet** att lösa problemet på.

Öppna projektets csproj-fil. Den bör se ut ungefär såhär:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net7.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <!-- <Nullable>enable</Nullable> -->
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Raylib-cs" Version="4.5.0.4" />
  </ItemGroup>
</Project>
```

Lägg till en ny ItemGroup, till exempel direkt under den PropertyGroup som redan finns. I den nya ItemGroup:en lägger du in nya Content-element för de filer du vill ha med.

```xml
  <ItemGroup>
    <Content Include="character.png" CopyToOutputDirectory="Always"/>
    <Content Include="tree.png" CopyToOutputDirectory="Always"/>
  </ItemGroup>
```

### Många filer av samma typ

För att kopiera alla filer av en viss typ kan du använda \*-tecken.

```xml
  <ItemGroup>
    <Content Include="*.png" CopyToOutputDirectory="Always"/>
  </ItemGroup>
```

### En hel mapp

Skapa en mapp där du lägger alla bilder, textfiler och annat du vill ha med. Döp den till t.ex. Assets.

Gör så att mappen, inklusive alla undermappar och filer, kopieras:

```xml
  <ItemGroup>
    <Content Include="Assets\**\*.*" CopyToOutputDirectory="Always"/>
  </ItemGroup>
```
