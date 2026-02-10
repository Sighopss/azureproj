# Text Analyzer - Azure Functions (Local Run)

Quick instructions to run this project locally.

**Prerequisites**
- Python 3.8+ installed
- Azure Functions Core Tools (`func`) installed
- (Optional) Azure Cosmos DB account or emulator for testing

**Environment variables**
- `COSMOS_CONNECTION_STRING` - required. Format: `AccountEndpoint=...;AccountKey=...;`.
  - You can set this in Windows PowerShell for the current session:

```powershell
$env:COSMOS_CONNECTION_STRING = "AccountEndpoint=https://...;AccountKey=...;"
```

  - Or persist it (Windows) with:

```powershell
setx COSMOS_CONNECTION_STRING "AccountEndpoint=https://...;AccountKey=...;"
```

  - Alternatively add it to `local.settings.json` under `Values` for local development.

**Install & run (Windows)**
1. Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # PowerShell
# or
.\.venv\Scripts\activate      # cmd.exe
```

2. Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

3. Start the Functions host:

- From VS Code: run the task `func: host start` (available in this workspace)
- Or from the terminal:

```powershell
func host start
```

**Endpoints**
- Analyze text (GET or POST): `/api/TextAnalyzer`
  - Example GET: `http://localhost:7071/api/TextAnalyzer?text=Hello%20world`
  - Example POST JSON body: `{"text":"Hello world"}`

- Get analysis history: `/api/GetAnalysisHistory?limit=10`

**Notes**
- The function stores analysis results in Cosmos DB using the `COSMOS_CONNECTION_STRING`.
- If you don't have a Cosmos DB account, you can still run the function; storage errors are logged but do not prevent responses.

If you want, I can also: run the Functions host locally, verify endpoints, or add a sample `local.settings.json` entry.