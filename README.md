<h1 align="center"> Drone Mission Compiler - Agricultural DSL </h1>

<p align="center">
  An academic application developed in <strong>C# and WPF</strong> to parse and analyze TXT files describing agricultural drone missions. The project implements a compact compiler featuring <strong>lexical, syntactic, and semantic analysis</strong>, along with lookups against JSON databases of farms and drone models.
</p>

<p align="center">
  <a href="README.pt-BR.md">🇧🇷 Read in Portuguese</a>
</p>

---

## Overview

The user defines a mission in a TXT file with parameters such as farm, altitude, speed, area, battery, weather conditions, sensor, and drone model. The application processes this file in stages:

<div align="center">

**TXT File**  
↓  
**Lexer** — characters → tokens  
↓  
**LL(1) Parser** — tokens → structured mission  
↓  
**SemanticAnalyzer** — rules, calculations & compatibility  
↓  
**RelatorioMissao** (Mission Report)  
↓  
**WPF Interface** — console, tokens, symbols, metrics & diagnostics

</div>

---

## Features

- Formal definition of the DSL alphabet
- Recognition of identifiers, numbers, units, statuses, and reserved keywords
- Synonym normalization, such as `ALTURA` → `ALTITUDE` and `CAMERA` → `SENSOR`
- Lexical error detection with line and column numbers
- Recursive-descent parser based on an LL(1) grammar
- Syntactic error detection and panic-mode recovery via synchronization
- Semantic validation of units, ranges, positive values, and duplicate parameters
- Lookup against fictional farms containing coordinates, terrain, and obstacles
- Didactic calculation of route, coverage, battery consumption, and memory usage
- Evaluation of wind, humidity, rain, cloud cover, and lighting
- Verification of RTH, VLOS/BVLOS, Terrain Following, regulations, and anti-collision
- Drone model selection via the `DRONE = ...` command
- Compatibility check between mission requirements and the drone's technical profile
- WPF interface featuring an editor, categorized console, symbol table, and analysis panel
- Test examples covering success, synonyms, lexical/syntactic/semantic errors, autonomy, weather, risk, and technical incompatibility

---

## Interface and Examples

### Complete Mission
![Complete mission example](Imagens/ExemploPerfeito.png)

### Mission with Synonyms
![Mission with synonyms](Imagens/MissaoSinonimo.png)

### Lexical Error Diagnostic
![Lexical error](Imagens/ErroLexico.png)

### Syntactic Error Diagnostic
![Syntactic error](Imagens/ErroSintatico.png)

### Semantic Error Diagnostic
![Semantic error](Imagens/ErroSemantico.png)

### Weather Alert
![Wind alert](Imagens/AlertaVento.png)

---

## Requirements

- Windows 10 or higher
- Visual Studio 2022 or later with the **Desktop development with .NET** workload, or a compatible .NET SDK
- .NET 10 for the current project
- WPF application support

The project targets `net10.0-windows` and has `EnableWindowsTargeting` enabled to allow building in compatible environments, though running the graphical interface requires Windows.

---

## How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/CarolineGrizante/CompiladorDrone-Csharp.git](https://github.com/CarolineGrizante/CompiladorDrone-Csharp.git)
   cd CompiladorDrone-Csharp
   ```

2. Open `CompiladorDrone.sln` in Visual Studio (if included), or open `CompiladorDrone.csproj`.

3. Confirm that the following files are present and copied to the output directory:
   ```text
   Dados/fazendas.json
   Dados/drones.json
   Exemplos/*.txt
   ```

4. Build and run:
   ```bash
   dotnet build CompiladorDrone.csproj
   dotnet run --project CompiladorDrone.csproj
   ```

5. In the interface, load an example from the menu or click **Abrir TXT** (*Open TXT*) to select a mission file.

> Since this project uses WPF, running the graphical window requires Windows.

---

## Mission Format

A mission starts with the header:

```txt
DEFINIR MISSAO
```

Then, parameters follow the general form:

```txt
PARAMETER = VALUE [UNIT]
```

Complete example:

```txt
DEFINIR MISSAO
DRONE = DRONE_AGRI_A1
FAZENDA = FAZ_002
ALTITUDE = 80 m
VELOCIDADE = 25 km/h
AREA = 10 ha
BATERIA = 30000 mAh
RESERVA_BATERIA = 4000 mAh
VENTO = 15 km/h
UMIDADE = 60 %
ILUMINACAO = 75 %
NUVENS = 20 %
CHUVA = 0 mm/h
SENSOR = MULTIESPECTRAL
GSD = 4 cm/pixel
SOBREPOSICAO_FRONTAL = 80 %
SOBREPOSICAO_LATERAL = 70 %
TERRAIN_FOLLOWING = ATIVO
RAIO_MISSAO = 2 km
RTH = ATIVO
OPERACAO = VLOS
ANTI_COLISAO = ATIVO
REGULAMENTACAO = SISANT_OK
```

---

## Compiler Phases

### 1. Lexical Analysis — `Lexer.cs`

The Lexer reads characters and groups lexemes into tokens. Examples:

| Input | Token |
|---|---|
| `ALTITUDE` | `TK_ALTITUDE` |
| `DRONE_AGRI_A1` | `TK_IDENTIFICADOR` |
| `80` | `TK_NUMERO` |
| `m` | `TK_UNIDADE` |
| `=` | `TK_ATRIBUICAO` |

A symbol outside the alphabet, such as `@`, triggers a lexical diagnostic (typically `LEX001`).

### 2. Syntactic Analysis — `Parser.cs`

The Parser verifies that tokens appear in the order expected by the grammar. It recognizes the header and commands formatted as:

```text
comando ::= parametro '=' valor unidade_opcional
```

Syntactic error example:

```txt
ALTITUDE 80 m
```

Here, the `=` operator is missing, causing the Parser to emit a syntactic diagnostic.

### 3. Semantic Analysis — `SemanticAnalyzer.cs`

Semantic analysis verifies whether the mission has valid meaning within the domain. Checks include:
- Required units
- Positive values and valid ranges
- Existing farm lookup
- Altitude relative to obstacles
- Weather conditions
- Battery autonomy and reserve
- Coverage and overlap
- Estimated memory usage
- Regulatory compliance
- Collision risk
- Compatibility between mission requirements and drone specs

An input can be lexically and syntactically valid yet semantically invalid. For example:

```txt
ALTITUDE = 80 km
```

The structure is valid, but altitude must use the unit `m`.

---

## Drone Models

Models are loaded from `Dados/drones.json`. All data is fictional and used to demonstrate semantic analysis.

| ID | Sensor | Battery | Max Speed | Ceiling | Range |
|---|---|---:|---:|---:|---:|
| `DRONE_AGRI_A1` | `MULTIESPECTRAL` | 30000 mAh | 36 km/h | 120 m | 8 km |
| `DRONE_AGRI_B2` | `RGB` | 20000 mAh | 25 km/h | 100 m | 4 km |
| `DRONE_LIDAR_C3` | `LIDAR` | 40000 mAh | 30 km/h | 80 m | 6 km |

The analyzer compares, for instance:
- Requested sensor vs. available sensor
- Requested GSD vs. model's minimum GSD
- Mission speed vs. maximum speed
- Altitude vs. flight ceiling
- Mission radius vs. safe range
- Wind speed vs. drone wind resistance
- Specified battery vs. registered capacity
- Anti-collision, Terrain Following, and RTH support

---

## Databases

### `Dados/fazendas.json`
Contains fictional properties including farm ID, property name, coordinates, terrain type, obstacles, and maximum obstacle height.

### `Dados/drones.json`
Contains technical profiles for each model, including sensor, resolution, minimum GSD, operational altitude, flight ceiling, max speed, range, battery, max flight time, wind resistance, moisture/rain protection, anti-collision, Terrain Following, and RTH.

---

## Diagnostic Examples

| Code | Phase | Meaning |
|---|---|---|
| `LEX001` | Lexical | Character outside the alphabet |
| `SYN001–SYN004` | Syntactic | Invalid header, assignment, or value |
| `SEM001–SEM010` | Semantic | Invalid parameter, unit, range, or value |
| `GEO001–GEO002` | Geographic | Farm or coordinates not found/found |
| `GPS001–GPS002` | Safety | Obstacle-related warning or risk |
| `MET001–MET005` | Meteorological | Wind, rain, cloud, humidity, or lighting condition |
| `AUT001, AUT003, AUT004` | Autonomy | Mission area or battery issue |
| `REG001–REG002` | Regulatory | Missing or disallowed regulation |
| `DRN001–DRN015` | Drone | Incompatibility between mission and equipment |
| `APP001` | Application | Infrastructure failure, such as a missing JSON file |

---

## Test Examples

The `Exemplos/` folder contains test cases demonstrating:
- Valid mission
- Synonyms
- Out-of-alphabet character
- Missing assignment operator
- Incompatible unit
- Wind above limit
- Critical collision risk
- Insufficient autonomy
- Coordinates and regulations
- Rain, clouds, GSD, and BVLOS
- Technical drone incompatibility

For a live presentation, the recommended execution order is:
1. `01_missao_sucesso_completa.txt`
2. `03_missao_sinonimos_completa.txt`
3. `04_erro_lexico_caractere.txt`
4. `05_erro_sintatico_atribuicao.txt`
5. `06_erro_semantico_unidade.txt`
6. `13_incompatibilidade_drone.txt`

---

## ⚠️ Limitations

This is an academic implementation. Therefore:
- Farm and drone data is fictional.
- GeoGIS does not query real maps.
- Consumption and coverage calculations are didactic approximations.
- Sensors are registered, but no actual image processing or NDVI calculation is performed.
- Rain, RTH, VLOS/BVLOS, and Terrain Following are validation rules, not physical controls.
- Risk levels are categorical, not statistical probabilities.
- The system does not replace real flight safety procedures or aviation regulations.

---

## Academic Context

Developed for the **Theory of Computation and Compilers** course in Computer Engineering, this project practically demonstrates:
- Formal alphabets and languages
- Regular expressions & deterministic finite automata (DFA)
- Lexemes, tokens, normalization, and synonyms
- EBNF grammars & LL(1) Parsing
- Symbol tables & semantic analysis
- Error handling & external data integration
- Graphical interface for compiler inspection

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
