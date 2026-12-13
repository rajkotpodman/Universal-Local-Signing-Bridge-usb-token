# Universal Local Signing Bridge

Universal Local Signing Bridge is a localhost signing middleware service built with ASP.NET Core (.NET 8) and a React/TypeScript web dashboard. It exposes REST and WebSocket APIs on `127.0.0.1` so browser applications can discover certificates and request cryptographic signatures using the Windows Certificate Store (CNG/CAPI) or an in-memory mock provider for local development.

## Key Features

- **REST API v1 & OpenAPI/Swagger** (`/swagger`) for status checks, provider discovery, certificate listing, session creation, signing, timestamping, and audit log queries.
- **WebSocket Event Stream** (`/ws/v1`) broadcasting signing and provider scan events to connected local clients.
- **Multi-Provider Signing Abstraction** (`ISigningProvider`):
  - **Mock Provider (`Bridge.Provider.Mock`)**: In-memory signing provider enabled by default (`MOCK_MODE=true`) for testing without hardware tokens.
  - **Windows Certificate Store Provider (`Bridge.Provider.Windows`)**: Enumerates certificates with private keys from `CurrentUser\My` and delegates signing to Windows CNG/CAPI (native OS PIN prompts).
  - **PKCS#11 Provider (`Bridge.Provider.Pkcs11`)**: Detects known vendor PKCS#11 library paths on Windows (see Known Limitations).
- **Hardware Reader & Vendor Catalog Discovery**:
  - `GET /api/v1/hardware/readers` scans PC/SC smart card readers via `PcscHardwareMonitor`.
  - `GET /api/v1/providers/world-catalog` and `POST /api/v1/providers/scan` report detected vendor driver/token statuses.
- **Document & Data Signing Engines (`Bridge.Crypto`)**:
  - Raw payload signing (`POST /api/v1/sign`) with `SHA-256`, `SHA-384`, or `SHA-512` (weak algorithms rejected by `AlgorithmValidator`).
  - Batch signing (`POST /api/v1/sign/batch`).
  - PDF signing (`POST /api/v1/sign/pdf`) using `PdfSignerEngine` with optional visual signature metadata and optional RFC 3161 timestamping.
  - CAdES / CMS signing (`POST /api/v1/sign/cades`) using `System.Security.Cryptography.Pkcs`.
  - Enveloped XML signing (`POST /api/v1/sign/xml`) via `XadesSignerEngine`.
  - RFC 3161 timestamp requests (`POST /api/v1/timestamp`, defaults to `http://timestamp.digicert.com` if `TsaUrl` is omitted).
- **SQLite Audit & Session Storage**:
  - Records signing metadata and SHA-256 payload digests in `audit.db` (`SqliteAuditRepository`).
  - Stores sessions in `sessions.db` (`SqliteSessionStore`).
- **Web Dashboard (`web/`)**: React + TypeScript + Vite interface bundled into `src/Bridge.Api/wwwroot` by `scripts/build.ps1`.
- **Native Messaging Host (`Bridge.Desktop`)**: Browser native messaging host project with manifest templates in `installer/`.
- **Automated Test Suite (`tests/`)**: xUnit/test projects covering API integration, core models/signing, providers, and security rules.

## Tech Stack & Architecture Overview

- **Backend:** C#, .NET 8 (`net8.0`), ASP.NET Core Minimal API, Swashbuckle/Swagger (`6.7.3`), Serilog (`8.0.2`), `Microsoft.Data.Sqlite` (`8.0.8`), `System.Security.Cryptography.Pkcs` (`8.0.0`).
- **Frontend (`web/`):** React `^19.2.8`, TypeScript `~6.0.2`, Vite `^8.3.0`, `lucide-react` `^1.53.0`, `oxlint`.
- **CI (`.github/workflows/ci.yml`):** .NET 8 build & test on `windows-latest`; Node.js 22 frontend build on `ubuntu-latest`.

**Module Flow:**

```text
Browser / Local Web App (http://127.0.0.1:5173 or :8080)
  -> Bridge.Api (Minimal API, Swagger, WebSocketBridgeService, GlobalErrorHandlingMiddleware)
       -> SecurityMiddleware (Bridge.Security: LocalhostEnforcer, OriginValidator, RateLimiter, 5 MB limit)
       -> ProviderManager (Bridge.Providers) + PcscHardwareMonitor + WorldProviderCatalog
            -> Bridge.Provider.Mock      (in-memory test keys)
            -> Bridge.Provider.Windows   (CurrentUser\My, CNG/CAPI)
            -> Bridge.Provider.Pkcs11    (DLL path detection; signing not yet implemented)
       -> Bridge.Crypto (PdfSignerEngine, CadesSignerEngine, XadesSignerEngine, TsaClient, SQLite stores)
       -> Bridge.Core   (models, configuration, ISigningProvider, IAuditRepository)
```

Separate helper/host projects:
- `src/Bridge.Desktop`: Native messaging host entry point.
- `web/`: Active React/Vite dashboard (copied to `src/Bridge.Api/wwwroot` during build).

## Prerequisites & Local Setup

### Prerequisites
- **.NET SDK 8.0.x**
- **Node.js 22.x** (with `npm`)
- **Windows 10/11** for hardware USB token / Smart Card signing via `WindowsCertificateProvider` (Mock mode runs on .NET 8 wherever supported).

### 1. Clone the repository
```bash
git clone https://github.com/rajkotpodman/Universal-Local-Signing-Bridge-usb-token.git
cd Universal-Local-Signing-Bridge-usb-token
```

### 2. Install frontend dependencies
```bash
cd web
npm ci
cd ..
```

### 3. Build backend and frontend
On Windows PowerShell (builds the .NET solution, builds `web/`, and copies `web/dist` to `src/Bridge.Api/wwwroot`):
```powershell
.\scripts\build.ps1
```

Or run manually:
```bash
dotnet restore UniversalSigningBridge.sln
dotnet build UniversalSigningBridge.sln --configuration Release --no-restore
cd web && npm run build && cd ..
```

### 4. Run automated tests
```powershell
.\scripts\test.ps1
```
Or directly with the .NET CLI:
```bash
dotnet test UniversalSigningBridge.sln --logger "console;verbosity=normal"
```

## Usage Example

### Start the bridge service
```powershell
# Mock mode (default, no USB token required)
.\scripts\dev-start.ps1 -Mode MOCK -Port 8080

# Windows Certificate Store mode (for real USB tokens / smart cards)
.\scripts\dev-start.ps1 -Mode WINDOWS -Port 8080
```

If port `8080` is busy, `Bridge.Api` automatically tries the next 50 ports starting at the configured port.

### Start the frontend in dev mode (optional)
```bash
cd web
npm run dev -- --host 127.0.0.1 --port 5173
```

### Verify the API
```bash
# Health check
curl http://127.0.0.1:8080/health

# Service status & active provider
curl http://127.0.0.1:8080/api/v1/status

# List discovered certificates
curl http://127.0.0.1:8080/api/v1/certificates

# List smart card readers
curl http://127.0.0.1:8080/api/v1/hardware/readers
```

Interactive API docs are available at `http://127.0.0.1:8080/swagger` and the WebSocket endpoint at `ws://127.0.0.1:8080/ws/v1`.

### Environment Variable Overrides
`Bridge.Api` reads `src/Bridge.Api/appsettings.json` (`Bridge` section) and supports these environment overrides:
- `MOCK_MODE` (`true` / `false`)
- `BRIDGE_MODE` (e.g., `MOCK`, `WINDOWS`)
- `PORT` (integer, default `8080`)

## Security & Privacy Notes

- **Loopback Enforcement:** `SecurityMiddleware` rejects non-loopback remote IP addresses with `403 Forbidden`.
- **Origin Allowlist:** Requests with an `Origin` header not listed in `Bridge.AllowedOrigins` are rejected (`403`).
- **Rate Limiting & Payload Cap:** Requests to `/api/v1/sign*` are rate-limited (`60` requests/minute by default). Payloads exceeding `MaxRequestSizeBytes` (`5242880` bytes / 5 MB by default) are rejected with `413 Payload Too Large`.
- **Security Headers:** Adds `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and `Referrer-Policy: no-referrer`.
- **No Raw Key Export or PIN Capture:** When using `WindowsCertificateProvider`, private keys remain inside the OS/token store and PIN prompts are handled by Windows CNG/CAPI dialogs.
- **Audit Digest Logging:** `SqliteAuditRepository` stores SHA-256 digests of signed payloads rather than raw document bytes.
- **Algorithm Filtering:** Weak hash algorithms are rejected by `AlgorithmValidator` on `/api/v1/sign`; permitted algorithms are `SHA-256`, `SHA-384`, and `SHA-512`.

## Known Limitations & Roadmap

- **PKCS#11 Direct Signing Not Yet Implemented:** `Bridge.Provider.Pkcs11` currently resolves known vendor library paths on Windows (`eps2003csp11.dll`, `ProxKey\pkcs11.dll`, `eTPKCS11.dll`, `opensc-pkcs11.dll`, or custom `Pkcs11LibraryPath`), but `GetCertificatesAsync`, `CanSignAsync`, `GetX509CertificateAsync`, and `SignAsync` are stubbed. Direct cross-platform PKCS#11 (`C_GetSlotList`, `C_FindObjects`, `C_Sign`) support is not yet implemented.
- **Windows-Only Hardware Store Provider:** `WindowsCertificateProvider` is restricted to Windows (`CurrentUser\My`). Linux PKCS#11 and macOS Keychain providers are not implemented.
- **Session Enforcement Gaps:** On `POST /api/v1/sign`, session token validation only executes if `X-Session-Token` or `Authorization: Bearer` is supplied; requests omitting the header proceed. `POST /api/v1/sign/pdf`, `/sign/cades`, `/sign/xml`, and `/sign/batch` do not enforce session tokens.
- **TLS Disabled by Default:** `Bridge.EnableTls` defaults to `false` in `appsettings.json` (`http://127.0.0.1:8080`).
- **Duplicate Frontend Folder:** Both `web/` (active, referenced by `scripts/build.ps1` and CI) and `src/Bridge.Web/` exist in the repository.

## License

No `LICENSE` file is currently present in this repository. All rights are reserved by default until a license is added.
