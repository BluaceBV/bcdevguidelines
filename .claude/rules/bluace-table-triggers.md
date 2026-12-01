# Bluace: Table Extension Triggers Before Event Subscribers

When the app reacts to changes of a table it extends, it uses triggers in its table extension, not event subscribers on that table in a separate codeunit. This keeps the reaction next to the table it belongs to, and the implementation in the table's helper codeunit (see `bluace-helper-codeunits.md`).

## Rule 1: Prefer table extension triggers over table event subscribers

### Intent
To react to a field change or a record change of a base table, extend the table (or use the existing table extension) and use its triggers:
- `modify("Field") { trigger OnBeforeValidate() / OnAfterValidate() }` instead of a subscriber to `OnBeforeValidateEvent` / `OnAfterValidateEvent`;
- the table extension's `OnInsert`, `OnModify`, `OnDelete`, `OnRename` (and their `OnBefore...`/`OnAfter...` variants) instead of subscribers to `OnBeforeInsertEvent`, `OnAfterDeleteEvent` and so on.

The trigger only calls a suffixed table extension procedure, which calls the helper codeunit.

Be aware of when table extension triggers run:
- `OnInsert`/`OnModify`/`OnDelete`/`OnRename` of a table extension only run when the base operation runs its triggers (`Insert(true)`, `Delete(true)`, ...). Verified in BC 29: the table extension `OnBeforeDelete` did not run for `Delete(false)`/`DeleteAll(false)`. When a scenario must also cover writes without triggers, check whether that happens in standard code before choosing a subscriber instead.
- Triggers also run for temporary records. Let the helper exit when `IsTemporary()` is true, and pass the record `var` so the temporary state is kept.

### Examples

```al
// Good example - field trigger in the table extension
tableextension 90150 "Payment Method ABC" extends "Payment Method"
{
    fields
    {
        modify("Bal. Account No.")
        {
            trigger OnAfterValidate()
            begin
                CheckBalAccountNotUsedABC();
            end;
        }
    }
}

// Good example - record trigger in the table extension
tableextension 90151 "Sales Invoice Header ABC" extends "Sales Invoice Header"
{
    trigger OnDelete()
    begin
        DeleteLinksOfInvoiceABC();
    end;
}
```

```al
// Bad example (avoid a subscriber codeunit for a table the app can extend)
codeunit 90152 "Payment Method Subscr. ABC"
{
    [EventSubscriber(ObjectType::Table, Database::"Payment Method", OnAfterValidateEvent, "Bal. Account No.", false, false)]
    local procedure OnAfterValidateBalAccountNo(var Rec: Record "Payment Method")
    begin
        // ...
    end;
}
```

## Rule 2: Remaining subscribers: one codeunit per publisher

### Intent
Event subscribers are still used for events that are not table triggers of an extended table, such as integration events and codeunit events (e.g. `OnAfterCopyEnvironmentPerCompany` of Codeunit "Environment Triggers"). Put them in a separate codeunit per publisher object, never in one shared "...Subscribers" codeunit.

- Name: `<publisher object name> Subscr. <suffix>`, abbreviated when the 30-character limit is reached (e.g. "Env. Trigger Subscr. ABC").
- Folder: `src/General/` (see `bluace-folder-structure.md`).
- Subscriber parameter names must match the publisher's (e.g. `var Rec`); that is required for binding.

### Examples

```al
// Good example
codeunit 90154 "Env. Trigger Subscr. ABC"
{
    Access = Internal;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Environment Triggers", OnAfterCopyEnvironmentPerCompany, '', false, false)]
    local procedure OnAfterCopyEnvironmentPerCompany()
    var
        Setup: Record "Setup ABC";
    begin
        Setup.DeleteApiToken();
    end;
}
```

## Rule 3: A subscriber procedure has the name of its event

### Intent
Name an event subscriber procedure exactly like the event it subscribes to, with the same spelling and casing: a subscriber to `OnAfterCopyEnvironmentPerCompany` is `OnAfterCopyEnvironmentPerCompany`. Do not add what the subscriber does or a prefix or suffix to the name. Then a search for the event name finds its subscriber, and a subscriber that already exists is reused instead of a second one being added under another name.

The rule is the same for per-tenant extensions and AppSource apps:
- The name has no affix. The subscriber is a member of the app's own subscriber codeunit, not of an extension object, so the suffix rules of `bluace-project-context.md`, Rule 2, do not apply to it.
- Keep the subscriber `local`. Other code does not call it; it calls the table procedure that holds the reaction.

Because the name only says when the code runs, the subscriber's body says what it does: it only calls table or table extension procedures with descriptive names (see `bluace-helper-codeunits.md`), and contains no logic itself.

A subscriber to a field or action event is named after the event without `Event`, followed by the name of the field or action without spaces or special characters. This applies even when the codeunit subscribes to that event for one field or action only.
- Field events (`OnBeforeValidateEvent`, `OnAfterValidateEvent` of a table or page field): a subscriber to `OnAfterValidateEvent` for field "Bal. Account No." is `OnAfterValidateBalAccountNo`.
- Action events (`OnBeforeActionEvent`, `OnAfterActionEvent` of a page action): a subscriber to `OnAfterActionEvent` for action `Post` is `OnAfterActionPost`.

A codeunit has one subscriber per event (per field or action for field and action events). When the app must do several things on the same event, that one subscriber calls them all, one after another; do not add a second subscriber with a different name.

### Examples

```al
// Good example - the subscriber has the name of the event; the called procedures say what happens
[EventSubscriber(ObjectType::Codeunit, Codeunit::"Environment Triggers", OnAfterCopyEnvironmentPerCompany, '', false, false)]
local procedure OnAfterCopyEnvironmentPerCompany()
var
    Setup: Record "Setup ABC";
    PaymentLink: Record "Payment Link ABC";
begin
    Setup.DeleteApiToken();
    PaymentLink.DeleteAllLinks();
end;
```

```al
// Bad example (avoid a descriptive name, a prefix or suffix, and a second subscriber to the same event)
[EventSubscriber(ObjectType::Codeunit, Codeunit::"Environment Triggers", OnAfterCopyEnvironmentPerCompany, '', false, false)]
local procedure DeleteApiTokenOnAfterCopyEnvironmentPerCompany()
...

[EventSubscriber(ObjectType::Codeunit, Codeunit::"Environment Triggers", OnAfterCopyEnvironmentPerCompany, '', false, false)]
local procedure HandleOnAfterCopyEnvironmentPerCompanyABC()
...
```
