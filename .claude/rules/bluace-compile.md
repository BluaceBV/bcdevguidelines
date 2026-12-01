# Bluace: Compiling and Code Analysis

The apps must compile without warnings or infos under the same analyzers and ruleset that VS Code uses (`.vscode/settings.json` of each app).

## Rule 1: Compile with the workspace analyzers and the Bluace ruleset

### Intent
Use `alc.exe` from the AL extension (`%USERPROFILE%\.vscode\extensions\ms-dynamics-smb.al-<version>\bin`) to get the real diagnostics. The AL MCP `al_build`/`al_compile`/`al_getdiagnostics` results are not reliable in multi-project workspaces: they can report objects of other projects as missing, or return no diagnostics at all.

Pass the same analyzers as `al.codeAnalyzers` in the app's `.vscode/settings.json`; usually:
- `${CodeCop}`, `${UICop}` and the cop for the type of app (see below) (the `Microsoft.Dynamics.Nav.*Cop.dll` files in the extension's `bin` folder);
- `ALCops.ApplicationCop`, `ALCops.Common`, `ALCops.DocumentationCop`, `ALCops.FormattingCop`, `ALCops.LinterCop`, `ALCops.PlatformCop` (`ALCops.*.dll` in the same folder).

The type of app decides which of the two Microsoft cops is used, never both. Determine it from `idRanges` (or the older `idRange`) in `app.json`:
- **Per-tenant extension**: all ranges are within 50000..99999. Use `${PerTenantExtensionCop}`, not AppSourceCop: its manifest and ID-range rules do not apply. The app's `AppSourceCop.json` is still kept, because it defines the app's suffix (see `bluace-project-context.md`).
- **AppSource app**: any range outside 50000..99999 (an ID range assigned by Microsoft). Use `${AppSourceCop}`, not PerTenantExtensionCop: that cop reports every object and field outside 50000..99999 as an error (PTE0001, PTE0002). AppSourceCop reads its settings from `AppSourceCop.json` in the app folder.

If `app.json` has no ID ranges, or `al.codeAnalyzers` names the other cop than the ID ranges indicate, ask instead of choosing.

Pass the Bluace ruleset with `/ruleset:`. It is referenced by `al.ruleSetPath` in the app's `.vscode/settings.json`; download it to a local file first. Without the ruleset many rules appear that the team has switched off (e.g. PC0037, AC0030, DC0004–DC0010, PTE0012).

### Examples

```powershell
# Good example - set $project to the app folder (see bluace-project-context.md); everything else is read from the project
$project = '<repository>\<app folder>'
$bin = (Get-ChildItem "$env:USERPROFILE\.vscode\extensions" -Directory -Filter 'ms-dynamics-smb.al-*' | Sort-Object Name | Select-Object -Last 1).FullName + '\bin'
$alc = (Get-ChildItem $bin -Recurse -Filter alc.exe | Select-Object -First 1).FullName
$app = Get-Content "$project\app.json" -Raw | ConvertFrom-Json
$idRanges = @(@($app.idRanges) + @($app.idRange) | Where-Object { $_ })
if ($idRanges.Count -eq 0) { throw 'app.json has no idRanges: ask whether the app is a per-tenant extension or an AppSource app.' }
$appTypeCop = if ($idRanges | Where-Object { $_.from -lt 50000 -or $_.to -gt 99999 }) { 'AppSourceCop' } else { 'PerTenantExtensionCop' }
$analyzers = @(Get-ChildItem $bin -Recurse -Filter 'Microsoft.Dynamics.Nav.*Cop.dll' | Where-Object Name -match "CodeCop|UICop|$appTypeCop" | Select-Object -Expand FullName -Unique)
$analyzers += 'ApplicationCop','Common','DocumentationCop','FormattingCop','LinterCop','PlatformCop' | ForEach-Object { "$bin\ALCops.$_.dll" }
$vsSettings = Get-Content "$project\.vscode\settings.json" -Raw   # not strict JSON (trailing commas), so read with a regex
$ruleset = "$env:TEMP\bluace-ruleset.json"
Invoke-WebRequest ([regex]::Match($vsSettings, '"al\.ruleSetPath"\s*:\s*"([^"]+)"').Groups[1].Value) -OutFile $ruleset
& $alc /project:"$project" /packagecachepath:"$project\.alpackages" /out:"$project\$($app.publisher)_$($app.name)_$($app.version).app" `
    @($analyzers | ForEach-Object { "/analyzer:$_" }) /ruleset:"$ruleset"
```

## Rule 2: Fix warnings and infos; do not suppress them

### Intent
Fix the cause of every warning and info diagnostic instead of hiding it. Infos are not optional hints: treat them like warnings. Do not use `#pragma warning disable`. If a rule cannot be met, ask the team instead of suppressing it.

## Rule 3: Language facts verified in BC 29

### Intent
These were verified by compiling or testing against BC 29 and save a round of trial and error. For an app that targets an older version (`application` in `app.json`), treat them as likely but unverified:
- Pages cannot have the `Access` property (AL0124); only tables, codeunits, enums and similar objects can be `Access = Internal`.
- An interface can be a parameter of an event publisher, including `[InternalEvent]`.
- Converting `Text` to `SecretText` by assignment only compiles inside a `[NonDebuggable]` procedure; elsewhere use `SecretStrSubstNo(...)`.
- Event subscriber parameters bind by name, so they must use the publisher's names (e.g. `var Rec`).
- Moving a `Label` to another object changes its XLIFF trans-unit id: regenerate the translation files after such a move.
- CodeCop AA0072 compares variable names with the object name: in a test app, `SetupABC: TestPage "Setup ABC"` passes, `SetupPage` or `SetupTestPage` does not. A name without the suffix of the own app passes (`PaymentLink: Record "Payment Link ABC"` within Example App); see `bluace-project-context.md`, Rule 2. For system types, end the name with the type (e.g. `NativeHttpRequestMessage: HttpRequestMessage`).
- ALCops AC0027 treats a `Locked = true` label without placeholders as a token: give it the `Tok` suffix, also when it is used in `Error(...)`.
