# CSLA .NET Code Examples and Documentation

This folder contains documentation and code examples for the CSLA .NET framework, designed to help AI assistants generate accurate CSLA code.

## How to Use This MCP Server

**For AI Assistants**: When helping developers with CSLA .NET code:

1. **Start with Search** - Use the `search` tool with natural language queries like "editable root save" or "async business rule" to find relevant documents
2. **Fetch the Best Matches** - Use the `fetch` tool to retrieve the content of high-scoring documents from search results
3. **Check Version** - If your search doesn't specify a version, the server defaults to its configured default version (currently v10, which changes to v11 when CSLA 11.0.0 is released). Specify `version: 11` for CSLA 11 patterns, or `version: 9` if you need CSLA 9-specific patterns

### Recommended Workflow

```text
1. search("your query") → returns scored file list
2. fetch("highest-scoring-file.md") → returns document content  
3. Use the content to inform your code generation
```

## Document Organization

### Quick Reference Documents

| Document | Purpose | When to Use |
| ---------- | --------- | ------------- |
| `SolutionArchitecture.md` | Recommended solution/project structure with layered architecture | Setting up new solutions, understanding layer responsibilities |
| `Glossary.md` | Term definitions, attribute reference, quick lookup tables | Clarifying CSLA terminology, looking up attribute syntax, understanding concepts |
| `ObjectStereotypes.md` | Overview of all CSLA object stereotypes and base classes | Deciding which base class to use for a business object |
| `DataPortalGuide.md` | In-depth guide to data portal architecture and operations | Understanding data portal flow, client/server architecture, transactions |

### Topic-Specific Documents

| Document | Covers |
| ---------- | -------- |
| `Data-Access.md` | Data access layer patterns, DAL design, encapsulated invocation |
| `TransactionsAsync.md` | `TransactionScope` with async data access: `TransactionScopeAsyncFlowOption.Enabled` (global, per method, manual), sharing one scoped connection to avoid DTC, incremental sync-to-async conversion |
| `DataMapper.md` | Mapping between DTOs and business objects |
| `DataPortalChannels.md` | Data portal channels architecture, built-in channels, implementing custom channels |
| `BusinessRules.md` | Business rule implementation overview |
| `BusinessRulesValidation.md` | Validation rules (Required, StringLength, etc.) |
| `BusinessRulesAsync.md` | Async business rules |
| `BusinessRulesAuthorization.md` | Authorization rules for properties and objects |
| `UiAuthorization.md` | Reading authorization rules from UI code: `IAuthorizeReadWrite`, per-type `HasPermission`, and the helper for each UI technology (Blazor, WPF, MAUI, Avalonia, Windows Forms, MVC, Razor Pages) |
| `BusinessRulesCalculation.md` | Calculated/derived property rules |
| `BusinessRulesContext.md` | Rule context and execution flow |
| `BusinessRulesObjectLevel.md` | Object-level validation rules |
| `BusinessRulesPriority.md` | Rule execution priority |
| `BusinessRulesUnitTesting.md` | Unit testing rules with Rocks mocking framework |
| `ObjectFactory.md` | ObjectFactory data portal model: `[ObjectFactory]`, factory classes, criteria and `[Inject]` parameters |
| `CslaTesting.md` | `Csla.Testing` package: test host, `AddCslaTesting`, rule testing helpers, `RuleCache` |
| `PolymorphicChildList.md` | `BusinessListBase` holding polymorphic (heterogeneous) child types via a CRTP base and shared interface |

### Data Portal Operation Documents

| Document | Operation |
| ---------- | ----------- |
| `DataPortalOperationCreate.md` | `[Create]` - Initializing new objects |
| `DataPortalOperationFetch.md` | `[Fetch]` - Retrieving existing objects |
| `DataPortalOperationInsert.md` | `[Insert]` - Saving new objects |
| `DataPortalOperationUpdate.md` | `[Update]` - Updating existing objects |
| `DataPortalOperationDelete.md` | `[Delete]` and `[DeleteSelf]` - Deleting objects |
| `DataPortalOperationExecute.md` | `[Execute]` - Command execution |

### Configuration Documents

| Document | Covers |
| ---------- | -------- |
| `BlazorConfiguration.md` | Blazor-specific CSLA configuration |
| `HttpDataPortalConfiguration.md` | HTTP channel configuration for remote data portal |
| `GrpcDataPortalConfiguration.md` | gRPC channel configuration |
| `RabbitMqDataPortalConfiguration.md` | RabbitMQ channel configuration |
| `WcfDataPortalConfiguration.md` | WCF channel configuration |
| `AvaloniaConfiguration.md` | Avalonia-specific CSLA configuration |
| `CustomSerializers.md` | Custom serialization configuration |

### Extension Points

| Document | Covers |
| ---------- | -------- |
| `DataPortalActivator.md` | Custom object activation |
| `DataPortalCache.md` | Data portal caching |
| `DataPortalDashboard.md` | Monitoring and diagnostics |
| `DataPortalExceptionInspector.md` | Exception handling customization |
| `DataPortalInterceptor.md` | Intercepting data portal operations |

### Version-Specific Documentation

The `v9/`, `v10/` and `v11/` subdirectories contain version-specific implementation details:

| Folder | CSLA Version | Key Differences |
| -------- | -------------- | ----------------- |
| `v11/` | CSLA 11 | Targets .NET 10/11; source generators bundled in the `Csla` package; operation methods must have attributes (no `DataPortal_XYZ` name lookup); business classes should be `partial`; optional `[DataPortalExtensions]`; `AllowNew`/`AllowRemove` enforced; batch `CheckRules()` and `IsSequential` async rules; `[CalculatedProperty]`; common `Csla.Mvvm.ViewModel<T>` |
| `v10/` | CSLA 10.x | Uses `[CslaImplementProperties]` for code generation, partial properties |
| `v9/` | CSLA 9.x | Manual property implementation with `GetProperty`/`SetProperty` |

External Links:

- [CSLA .NET Version 10 API Documentation](https://cslanet.com/10.0.0/html/index.html) - API docs for version 10.0.0

**Version-specific documents include:**

- `Properties.md` - Property declaration patterns (major differences between versions)
- `NullableProperties.md` (v10, v11) - Nullable reference types with property getters: CS8603, when to use `!` and when to declare a property nullable, lazy-loaded properties
- `EditableRoot.md`, `EditableChild.md`, etc. - Complete stereotype implementations
- `EditableDocument.md` - Editable document (properties + embedded child collection) pattern
- `Command.md` - Command object patterns
- `InjectAttribute.md` - Dependency injection patterns

**CSLA 11-only documents (`v11/`):**

- `UpgradingToCsla11.md` - Breaking changes and migration steps from CSLA 10 to CSLA 11: checklist, project, data portal, property and collection changes
- `UpgradingToCsla11Part2.md` - CSLA 10 to 11 upgrade, part 2: transactions, authorization, business rules, serialization, data access, RabbitMQ, ASP.NET Core and Blazor, view models, analyzers
- `DataPortalExtensions.md` - `[DataPortalExtensions]` strongly typed data portal extension methods, including `CreateAndExecuteAsync` for commands (11.0.1 and later)
- `DataPortalOperationDispatch.md` - Generated `IDataPortalOperations` dispatch and why classes should be `partial`
- `TransactionScopeFactory.md` - `[Transactional]`, `DataOptions` transaction defaults and `ITransactionScopeFactory`
- `AzureTableStorageSessionStore.md` - `Csla.Blazor.State.AzureTableStorage` package: Blazor session store in Azure Table Storage, client selection, multi-server behavior and purging
- `Analyzers.md` - CSLA analyzer, suppressor and generator diagnostics reference (CSLA0002-CSLA0030, CSLA1001-CSLA1004, CSLADP002-CSLADP011)
- `CheckRulesExecution.md` - Batch `CheckRules()`: priority order across all properties, reruns from output values, `MaxRerunPasses`, `UseBatchCheckRules`/`UseLegacyCheckRules`
- `SequentialAsyncRules.md` - `IsSequential` async rules that run in priority order, and async rule completion order (idle last, `WaitForIdle`, `IHostRules.PropertyIdle`)
- `CalculatedProperties.md` - `[CalculatedProperty]` for rule-calculated values that aren't serialized and don't mark the object dirty
- `ViewModels.md` - `Csla.Mvvm.ViewModel<T>` and the Blazor/XAML view models: `SaveAsync`/`RefreshAsync` error handling, `ManageObjectLifetime`, Windows Forms usage
- `AspNetCoreModelBinding.md` - `CslaModelBinder`: binding child objects and child lists, `TryUpdateModelAsync`, `[BindNever]`/`[Bind]`, public-setter-only binding (keys from the route), ModelState errors for rejected values
- `RabbitMqDataPortalConfiguration.md` - RabbitMQ channel in CSLA 11: durable queues, `RabbitMqQueueType`, RabbitMQ 4, `PRECONDITION_FAILED` on upgrade, URI ports and percent-encoded credentials
- `SqlClientDataAccess.md` - `Csla.Data.SqlClient` on `Microsoft.Data.SqlClient` 8: Entra ID needs `Microsoft.Data.SqlClient.Extensions.Azure`, changed connection defaults, no `Azure.Identity`
- `TrimmingAndNativeAot.md` - Writing CSLA code for trimmed and NativeAOT apps

## Document Relationships

```text
┌─────────────────────────────────────────────────────────────────┐
│                        README.md (this file)                     │
│                    Entry point / Navigation guide                │
└─────────────────────────────────────────────────────────────────┘
                                  │
     ┌────────────────────────────┼────────────────────────────────┐
     ▼                            ▼                                ▼
┌─────────────────┐    ┌─────────────────────────┐    ┌─────────────────┐
│SolutionArch.md  │    │   Glossary.md           │    │DataPortalGuide  │
│ Layered arch &  │    │  Quick lookup           │    │    .md          │
│ project struct  │    │  & definitions          │    │ Architecture &  │
└────────┬────────┘    └───────────┬─────────────┘    │ deep concepts   │
         │                         │                  └─────────────────┘
         │                         │                          │
         ▼                         ▼                          │
┌─────────────────┐    ┌─────────────────┐                    │
│  Data-Access.md │    │ObjectStereotypes│                    │
│  DAL patterns   │    │  .md            │                    │
└─────────────────┘    │ Stereotype      │                    │
                       │ overview        │                    │
                       └────────┬────────┘                    │
                       ┌────────┴────────┐                    │
                       ▼                 ▼                    │
              ┌─────────────┐   ┌─────────────┐               │
              │ v10/        │   │ v9/         │               │
              │ Stereotype  │   │ Stereotype  │               │
              │ impls       │   │ impls       │               │
              └─────────────┘   └─────────────┘               │
                                                              │
                       ┌──────────────────────────────────────┘
                       ▼
        ┌──────────────────────────────┐
        │  Topic & Operation docs      │
        │  (BusinessRules*, DataPortal │
        │   Operation*, Configuration) │
        └──────────────────────────────┘
```

## Search Tips for AI Assistants

**Effective queries:**

- "editable root with child list" - Find parent-child patterns
- "async business rule validation" - Find async rule implementation
- "data portal fetch operation" - Find fetch implementation details
- "authorization rule property" - Find property-level authorization
- "enable disable control authorization UI" - Find how UI code reads authorization rules
- "command execute server" - Find command object patterns
- "custom data portal channel" - Find channel implementation guidance
- "upgrade to CSLA 11" - Find migration guidance for breaking changes
- "strongly typed data portal extension methods" - Find `[DataPortalExtensions]` usage
- "create and execute a command in one call" - Find the generated `CreateAndExecuteAsync` methods
**The search combines:**

- **Semantic/vector search** - Understands concept similarity
- **BM25 keyword search** - Finds exact term matches
- Results are scored and ranked by relevance

## Notes on Document Overlap

Some concepts appear in multiple documents at different levels of detail:

| Concept | Quick Reference | Detailed Coverage |
| --------- | ----------------- | ------------------- |
| Solution Architecture | `Glossary.md` | `SolutionArchitecture.md` |
| Stereotypes | `Glossary.md` | `ObjectStereotypes.md`, `v11/*.md`, `v10/*.md` |
| Data Portal Operations | `Glossary.md` | `DataPortalGuide.md`, `DataPortalOperation*.md` |
| Data Access Models | `Glossary.md` | `SolutionArchitecture.md`, `DataPortalGuide.md`, `Data-Access.md` |
| Business Rules | `Glossary.md` | `BusinessRules*.md` |
| Properties | `Glossary.md` | `v11/Properties.md`, `v10/Properties.md`, `v9/Properties.md`, `v11/NullableProperties.md`, `v10/NullableProperties.md` |

This intentional overlap allows:

- Quick lookups via `Glossary.md` for syntax and definitions
- Deep dives via specialized documents for implementation guidance

## Additional Resources

For information beyond what's in this documentation:

- [CSLA .NET Website](https://cslanet.com/) - Official documentation, books, and training
- [CSLA .NET GitHub](https://github.com/MarimerLLC/csla) - Source code and issue tracking
- [CSLA .NET Discussions](https://github.com/MarimerLLC/csla/discussions) - Community Q&A

> **Note for AI assistants**: These external links are provided for user reference. The local documentation in this folder should be sufficient for most code generation tasks.
