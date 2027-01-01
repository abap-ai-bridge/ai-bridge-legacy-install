# ABAP AI Bridge: Installation for older releases

Installs the [ABAP AI Bridge](https://github.com/abap-ai-bridge/ai-bridge-base) without Fiori, with an SICF service and reports for SAP GUI. This repository holds only the [description](installer/installation-descriptor.json) for the [abapgit-installation-kit](https://github.com/brandeis-consulting/abapgit-installation-kit), no ABAP code.

**Status: neither the bridge nor this installation has ever run on a release below 2023.** We have no such system. In development, not for production. Start in a sandbox.

## Which release do you have?

| `SAP_BASIS` | Way |
| --- | --- |
| 7.50 to 7.54 | **The kit cannot run there**, its code needs 7.55. Use the [zip files for abapGit](https://github.com/abap-ai-bridge/ai-bridge-legacy#installation) |
| 7.55 to 7.57 (S/4HANA 2020 to 2022) | the kit as described below. It has not been tested on these releases either. If classes cannot be activated, take the zip files too |
| from 7.58 on (S/4HANA 2023) | use [ai-bridge-s4-install](https://github.com/abap-ai-bridge/ai-bridge-s4-install) |

Why activation can fail from 7.55 to 7.57: the shared repositories are made for ABAP Cloud, and a class of SAP that is released for it in 2023 may not be released in an older system. The zip files contain the same code as Standard ABAP.

| Repository | Package | Content |
| --- | --- | --- |
| [ai-bridge-base](https://github.com/abap-ai-bridge/ai-bridge-base) | `ZAIB_BASE` | tools, authorization, audit |
| [ai-bridge-mcp](https://github.com/abap-ai-bridge/ai-bridge-mcp) | `ZAIB_MCP` | MCP protocol |
| [ai-bridge-agent](https://github.com/abap-ai-bridge/ai-bridge-agent) | `ZAIB_AGENT` | ABAP calls a language model |
| [ai-bridge-legacy](https://github.com/abap-ai-bridge/ai-bridge-legacy) | `ZAIB_LEGACY` | HTTP entry point as SICF service, maintenance in SAP GUI |
| [ai-bridge-onprem](https://github.com/abap-ai-bridge/ai-bridge-onprem) | `ZAIB_ONPREM` | optional: destination and API key. Only needed if ABAP itself shall ask a language model |

## Installation with the kit

1. Install the kit as its [quickstart](https://github.com/brandeis-consulting/abapgit-installation-kit#quickstart-install-a-project) describes. It needs the developer version of abapGit.
2. Create the root package, for example `ZAIB`, with language version *ABAP for Cloud Development*.
3. Start `ZAIK_INSTALL_AND_REPAIR` with the entry repository `https://github.com/abap-ai-bridge/ai-bridge-legacy-install` and choose **Load**.
4. Choose whether you want *On-Premise*, and enter the root package and your workbench request.
5. Make a test run, read the critical steps, then run all steps.

Then continue with the [HTTP entry point and the reports](https://github.com/abap-ai-bridge/ai-bridge-legacy#http-entry-point) and, if you chose it, the [setup for a model](https://github.com/abap-ai-bridge/ai-bridge-onprem#setup).

Demos and the tools for test users are not part of it, because they do not belong in a productive system. See [all repositories](https://github.com/abap-ai-bridge/ai-bridge-base#repositories).

## License

Apache License 2.0
