FAST SDK - It is the organization's unified software development toolkit. It provides a collection of pre-built functions, helpers, and common patterns for shared tasks across all our software projects. Its goal is to increase code quality and readability while significantly reducing development time.

| Project          | Description                   | Dependencies |
|:-----------------|:------------------------------|:------------ | 
| [FAST.MinimalSDK](./FAST.MinimalSDK)  | Identify the core, essential elements of FAST that function without relying on external packages | None |
| FAST.DatabaseSDK | **NOT LISTED YET.** It is the MinimalSDK with Database SDK, replacement of the entity framework. It is doing less but more close to the database level, still via classes for the database objects. | More ADO Sql libraries | 
| FAST.SDK         | **NOT LISTED YET.** The complete SDK, containing the entire codebase and providing essential helpers and design patterns for application development | | 
| FAST.LegacySDK   | **NOT LISTED YET.** The complete FAST codebase, including legacy and obsolete components, is included for backward compatibility |   | 
| FAST.ServicesSDK | **NOT LISTED YET.** The SDK that provides access to FAST.Services directly via code, bypassing external API calls |   |


---
## Technical Document Per Namespace

Multiple project (currently only the FAST.MinimalSDK is available) are enritching the following Namespaces 

**The Core:**

| The FAST Core        |                                  | Collection of reusable code |                       |
| :------------------- | -------------------------------- | --------------------------- | :-------------------- |
| [FAST.Core](./ns_fast.core)            | The Core FAST object and helpers | [FAST.Core.FileSystem](./ns_fast.core.filesystem)        | Filesystem specific object |
| [FAST.Core.Interfaces](./ns_fast.core.interfaces) | Interfaces used by all FAST      | [FAST.Core.Models](./ns_fast.core.models)            | Models for standarization of common tasks |

**More namespaces:**


| FAST Concepts        |                                  | Collection of reusable code |                       |
| :------------------- | :------------------------------- | :-------------------------- | :-------------------- |
| [FAST.Authentication](./ns_fast.authentication) | Authentication for applications| [FAST.Arithmetic](./ns_fast.)  | Helpers for Arithmetic operations |
| [FAST.Config](./ns_fast.config)          | Configuration managment patterns | [FAST.Files](./ns_fast.files)       | Helpers for file tasks |
| [FAST.DB](./ns_fast.db)                  | Database access                  | [FAST.Html](./ns_fast.html)         | Helprs for HTML topic |
| [FAST.Data](./ns_fast.data)              | Data manipulation & patterns     | [FAST.Printing](./ns_fast.printing) | Helpers for printing solutions  |
| [FAST.Logging](./ns_fast.logging)        | Loggin engine                    | [FAST.Strings](./ns_fast.strings)   | String Helpers and Parsers |
| [FAST.Services.API](./ns_fast.api)       | FAST Services API                | [FAST.Types](./ns_fast.types)       | Types used by FAST and helpers  |
| [FAST.Services.Models](./ns_fast.models) | FAST Services Models used by the API| [FAST.Tools](./ns_fast.tools)    | Collection of usefull tools |




* [Index of Technical Documentation for FAST.MinimalSDK](./index)

.
