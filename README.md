# Cardiology inbound simulator

A small offline Node server for **only** `examStatus` and `v2/reportStatus`. No npm dependencies, Java, database, account setup, or connection to Millennium is needed. It validates synthetic requests and returns empty HTTP 200 responses. No clinical data is processed in a real backend. The desktop app can retain received payloads in memory and optionally save them to a folder you choose.

## Desktop application (.exe / .app)

Use the desktop build for a window with **Start server**, **Stop server**, server status, and copy buttons for the server URL and both API URLs. The server stays stopped until you click Start. Choose the port and authority, enable access from your LAN, select a network address, or open the browser API tester. Closing the app stops its server. Successful settings are remembered, including the optional storage folder.

Build on a machine with Node.js 22+:

```sh
node scripts/build-desktop.mjs
```

No `npm install` is required to build. On a Mac, use `node scripts/build-desktop.mjs --all` for Apple silicon, Intel Mac, and Windows x64. The script uses an official Electron runtime ZIP from the local cache, or downloads it with a SHA-256 check. For an offline build, supply `--runtime-zip /path/to/electron-v44.10.2-darwin-arm64.zip` for the selected platform and architecture.

Outputs are `dist/cardiology-inbound-desktop-PLATFORM-ARCH/` and its `.zip` archive. On Windows, extract the whole archive and open **Cardiology Inbound Simulator.exe**, keeping its companion files together. On macOS, extract and open **Cardiology Inbound Simulator.app**. Users do not need Node.js, npm, a terminal, or internet access. These development packages are not publisher-signed/notarized, so the OS may require approval on another machine. See [DESKTOP.md](DESKTOP.md).

For desktop development, `npm install` then `npm run desktop` launches Electron against this folder. The build script itself does not require that install.

The **Exam Status** and **Report Status** dashboard tabs show received requests separately: time, method, URL, source address, response status/body, XML metadata, vendor XML, and attachment names/types/sizes. Select a request to inspect it; use **Save file** or **Save raw body** to export individual payloads. Dashboard history is in memory (50 requests per API, 64 MiB shared budget), and text previews are limited to 256 KiB. Saved files retain all captured bytes up to the server's 16 MiB request limit.

Enable **Save received requests and attachments** before starting the server. Use **Choose folder** or type an absolute local/shared path (`\\server\share\requests` on Windows, or `/Volumes/Shared/requests` on macOS after mounting the share). The app uses the current OS user's share permissions; it does not manage network credentials. The folder must be writable. Each call creates an `exam-status/` or `report-status/` subfolder containing a unique timestamp/request-ID folder with:

- `request-body.bin`: the original received HTTP body, including multipart boundaries.
- `request.json`: request/response details and an attachment manifest.
- `part-01-...`, `part-02-...`, etc.: the extracted XML, PDF and other parts.

Saving is off by default. Dashboards show save status, the destination, and any write failure. A disconnected share after startup does not change API responses; data remains available in the in-memory dashboard until evicted or cleared. A failed write may leave a partial folder. Storage is checked before startup; changing the folder requires stopping and restarting the server. Closing the app waits for outstanding writes. Clearing a dashboard clears memory only; previously saved files are not deleted. Saved requests are not automatically reloaded into dashboards on the next launch. Authorization and Cookie headers are omitted from captured details; the raw request body and attachment contents are preserved.

The desktop build includes Chromium to provide the same UI on Windows and macOS. It is larger than the headless portable server described below.

Open **API Reference** in the desktop app to check the Swagger paths, multipart field names, and attachment requirements for both endpoints. Select a request example to view its XML, save the sample files, or copy a cURL command. The reference is available while the server is stopped. Start the server to use the active URL in the command.

## Launch a portable package

Extract the entire package first. On Windows, double-click `start.bat`. On macOS, double-click `start.command`. Keep the `runtime` folder beside these files. Open **http://localhost:3000** to try both endpoints. The terminal stays open and displays startup errors; Ctrl+C stops the server. macOS may require approval to open a downloaded unsigned launcher through Finder’s Open action.

The portable package includes Node.js. There is no installation or internet requirement on the destination machine. Use the package for your machine’s operating system and architecture.

## Run from this repository

Requires Node.js 22 or newer. No `npm install` step.

```sh
cd mock-server
node server.mjs
```

Or double-click the launcher if Node is on PATH. Change the port or binding with `node server.mjs --port 3100 --host 127.0.0.1`. The launchers accept these arguments too. `PORT` and `HOST` environment variables are also supported. An occupied port produces a readable error and a suggested alternative.

The default binding is `0.0.0.0`; other users on your LAN can call `http://YOUR_IP:3000` if your firewall allows that port. The app prints local network URLs. Both API endpoints require the fixed Basic Authentication credentials below and allow browser CORS requests. Use synthetic test data on a trusted development network. In headless CLI mode, payloads are discarded after validation. The last 100 request summaries are held in memory and cleared on restart.

## API authentication

Both APIs and their URL aliases require **HTTP Basic Authentication**. In the desktop app, edit the username and password in **Server settings** while the server is stopped. Both endpoints use the new credentials when you start the server. The defaults are `system` and `cerner1`. The desktop app saves the username after startup and uses the operating system's secure storage to encrypt custom passwords. In the browser tester or Postman, enter the same credentials. For the command-line server, set `MOCK_USERNAME` and `MOCK_PASSWORD` in the environment before starting it. The curl examples below use the defaults.

Missing, malformed, or incorrect credentials return **401 Unauthorized** with a `WWW-Authenticate: Basic` challenge before the request body is processed. Unauthorized calls appear in the desktop dashboard, but their bodies are discarded. Authorization values remain excluded from logs and saved manifests. The UI, health check and documentation remain accessible; browser `OPTIONS` preflight requests do not require authentication.

## API paths

Both endpoints use POST with `multipart/form-data`.

```
/ml-cardiology-report-inbound/{authority_canonical}/service/{authority}/cardiology-reporting/examStatus
/ml-cardiology-report-inbound/{authority_canonical}/service/{authority}/cardiology-reporting/v2/reportStatus
```

The shorter forms `/service/{authority}/cardiology-reporting/...` and `/{authority}/cardiology-reporting/...` also work. Any nonempty authority is accepted; no domain registration is needed.

Multipart parts are read **in order**, as in the Java handlers. Field names are informational:

1. XML metadata, `application/xml`.
2. Optional PDF, **`application/octet-stream`**, or vendor XML when no PDF is sent.
3. Vendor XML, `application/xml`, when a PDF is sent.

For `examStatus`, a two-part request must be metadata + vendor XML. When sending PDF, send all three parts. Vendor XML is required except for `UNLINK`. A PDF is required for `STORED`, or modality `ECG`, `STRESS`, or `HOLTER`, except for `UNLINK`. Statuses: `INPROGRESS`, `COMPLETED`, `STORED`, `UNLINK`.

For `v2/reportStatus`, `Reviewed` and `Amended` require both PDF and vendor XML. Other statuses may omit them. The simulator recognizes `QC`, `Preliminary`, `Reviewed`, `Amended`, `ExternalDataImported`, `EDReviewed`, and `New` from the backend status mapping. An unrecognized report status returns 500 with `The step status could not be updated.` Report type is optional and uses a vendor-specific mapping in Millennium.

Use the XML samples in `examples/`. The browser tester enables sample vendor XML by default for Exam Status and sends the Report Status example as metadata alone. Select a file or enable sample vendor XML to include the attachment. For a Reviewed/Amended request, change the sample status and include a PDF and vendor XML.

macOS / Linux (run from `mock-server`):

```sh
curl -i -u system:cerner1 http://localhost:3000/mock-domain/cardiology-reporting/examStatus \
  -F 'ExamStatus=@examples/examStatus.xml;type=application/xml' \
  -F 'ReportDataXML=@examples/data.xml;type=application/xml'

curl -i -u system:cerner1 http://localhost:3000/mock-domain/cardiology-reporting/v2/reportStatus \
  -F 'ReportStatus=@examples/v2-reportStatus.xml;type=application/xml'
```

Windows PowerShell:

```powershell
curl.exe -i -u system:cerner1 http://localhost:3000/mock-domain/cardiology-reporting/examStatus -F "ExamStatus=@examples/examStatus.xml;type=application/xml" -F "ReportDataXML=@examples/data.xml;type=application/xml"
curl.exe -i -u system:cerner1 http://localhost:3000/mock-domain/cardiology-reporting/v2/reportStatus -F "ReportStatus=@examples/v2-reportStatus.xml;type=application/xml"
```

To attach PDF, add `-F 'ReportPDF=@report.pdf;type=application/octet-stream'` **before** the vendor XML part. Let your HTTP client create the multipart boundary; do not manually set the request Content-Type.

Valid requests return **200 with an empty body**. Validation errors return plain-text 400 or 415; excessive bodies return 413 (16 MiB limit). Unknown routes return 404 and unsupported methods return 405.

For valid requests, `X-Mock-Status: 400|401|415|500` simulates errors; default is 200. `X-Mock-Delay: 0..10000` adds milliseconds of delay after validation. Both controls are available in the browser page.

For endpoint-specific Millennium responses, use the browser tester's **Simulated response** menu or send one of these `X-Mock-Backend-Error` values with a valid request. The simulator uses the request's identifiers in the response.

| Header value | Endpoint | Response |
| --- | --- | --- |
| `invalid-user` | Both | 400 for an unknown exam user or report results interpreter |
| `invalid-patient` | Both | 400 for an unknown patient |
| `invalid-order` | Both | 400 for an unknown order |
| `already-interpreted` | Exam Status | 400 for an already interpreted procedure, or 200 for `UNLINK` |
| `missing-report-step` | Report Status | 500 for a missing final report step |
| `update-failed` | Both | 500 with the endpoint's update failure message |

`GET /health` checks readiness, `/openapi.json` serves the source spec snapshot filtered to these two paths, `/mock/catalog` supplies examples, and `/mock/requests` returns summaries.

## Contract sources and limits

The simulator follows the lowercase `<examStatus>` and `<reportStatus>` roots and element sequences in `ReportNotification.xsd`. Element names are case-sensitive. Missing, unexpected, or out-of-order elements return 400 with `Unable to process XML in the message.` Required text, date syntax, and multipart attachment types and presence are also checked. Use the supplied XML examples as templates.

The simulator checks the two XSD element sequences using its UTF-8 metadata parser, which rejects DTDs, entity declarations, duplicate elements, mixed content, and excessive nesting. It limits requests to three parts, checks attachment presence and MIME type, and treats attachment bytes as opaque. It returns 400 for unsupported exam statuses and invalid dates during request validation. Backend scenarios are synthetic and require no Millennium connection or archive.

## Build self-contained packages

With Node installed on the build machine, run:

```sh
node scripts/build-portable.mjs --all
```

This downloads pinned official runtimes, verifies SHA-256 checksums, includes their licenses, and produces Windows x64 plus macOS arm64/x64 folders and `.tar.gz` archives under `dist/`. Omit `--all` to build just the current platform. Internet access and the system `tar` command (included in current macOS and Windows) are required on the build machine. On Windows, extract the archive fully with `tar -xf ARCHIVE.tar.gz` before opening the launcher. No downloads occur when the packaged app runs.

Alternatively, use an **official standalone Node.js 22+ distribution**, not a Homebrew runtime linked to external libraries. Supply the official runtime LICENSE file to include its third-party notices. Packaging uses only built-in Node modules:

```sh
node scripts/package.mjs --runtime /path/to/node --license /path/to/LICENSE
```

On Windows, point `--runtime` to `node.exe`. Output is `dist/cardiology-inbound-simulator-PLATFORM-ARCH/`; zip and share the **entire folder**. For a universal macOS binary, add `--arch universal`. Cross-platform packaging is possible by supplying the target binary with `--platform win32 --arch x64 --runtime /path/to/node.exe --license /path/to/LICENSE`; the runtime must match that target.

The repository’s **Simulator portable packages** GitHub Actions workflow is also provided to run tests and build Windows x64, macOS arm64 and macOS x64 artifacts using official Node distributions. It requires Actions and the listed runner labels to be enabled on your GitHub host. Start it manually in GitHub Actions; download and extract the artifact for your platform. The app itself does not require GitHub.

Run tests with `node --test` from this directory. Windows and macOS startup should also be checked on their native OS before broader distribution; local macOS checks do not establish Windows compatibility.
