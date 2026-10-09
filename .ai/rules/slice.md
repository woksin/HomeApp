---
applyTo: '**/*.cs'
paths:
    - '**/*.cs'
name: Slice Anatomy
description: Vertical-slice layout, the slice types, declaration order, naming, and the backend invariants that fail silently when broken.
---

# Slice anatomy

A slice is one behaviour, end to end, in one folder. Read a real one before writing a new one:
`Source/Varde/Chores/Define/Define.cs` (state change) and
`Source/Varde/Chores/Catalog/Catalog.cs` (state view) are the two shapes almost everything is.

## Layout

```
Source/Varde/<Module>/<Feature>/<Slice>/
Source/Varde/<Module>/<Slice>/              ← when the module has no feature level
```

- **The namespace mirrors the path exactly**, with `Source/` dropped:
  `Source/Varde/Chores/Define/` → `namespace Varde.Chores.Define;`. No folder inserted, none dropped.
  There is no `Features/` folder in this repo.
- **All backend artifacts of a slice live in one file, `<Slice>/<Slice>.cs`.** Command, validator,
  constraint, events, read model and queries together. `Source/Varde/Kitchen/Make/Make.cs` holds a
  command _and_ a read model; that is fine and expected.
- **The slice folder is named for the action only** — never repeating a noun already in the path.
  `Chores/Define`, not `Chores/DefineChore`. `Household/Members/Add`, not `AddMember`.
- The command, validator and constraint types take the folder's name (`Define`, `DefineValidator`,
  `UniqueMemberNameConstraint`). Because the type and the namespace segment then collide, specs alias
  at the import site: `using DefineChore = Varde.Chores.Define.Define;`.
- **`[EventType]` records are exempt from the no-repeated-noun rule** — an event name has to stand
  alone forever, so it is a full sentence-like noun phrase: `ChoreDefined`, `MemberJoinedHousehold`,
  never `Defined`.
- The slice's generated `<Slice>.ts` proxy and its React surface (`<Something>.tsx`) sit in the same
  folder. Create, rename, move and delete a slice **as one unit** — the `.cs`, every `when_*/`
  folder, the `.ts`, the `.tsx`, and the route that mounts it.
- Concepts shared by more than one slice move up: slice-local → `<Module>/<Feature>/<Concept>.cs` →
  `<Module>/<Concept>.cs` → `Source/Varde/Common/<Concept>.cs`. Scan `Common/` and the module root
  before minting a new one — `MemberId`, `ChoreId`, `RewardAmount`, `Level`, `ExperiencePoints`,
  `DisplayName` and `Avatar` already exist.

## The four slice types

| Type              | What it is                                                                                    | Contents                                                                             | Example                                                                       |
| ----------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| **State Change**  | Accepts a command, appends the fact                                                           | `[Command]` + validator + `[EventType]`; optional `IConstraint`                      | `Chores/Define`, `Chores/Complete`                                            |
| **State View**    | Projects events into a stored, queryable read model                                           | `[ReadModel]` with projection attributes + static query method(s)                    | `Chores/Catalog`, `Progression/Standing`                                      |
| **Composed View** | A shape-only read model assembled in the query method from other read models                  | `[ReadModel]` with **no** projection wiring + a static query method that composes it | `Chores/Board`, `Progression/Profile`, `Rewards/Queue`                        |
| **Reduction**     | Folds events into a read model in C#, rather than declaratively through projection attributes | `[ReadModel]` + `IReducerFor<T>`                                                     | `Notifications/Preferences/QuietHours`, `Notifications/Inbox/NotificationLog` |
| **Reaction**      | A reactor observing events to cause a side effect or append a follow-up fact                  | `[Reactor]` + `IReactor`                                                             | `Notifications/Delivery/NotificationReactor`                                  |

There is no fluent `IProjectionFor<T>` in `Source/`. ⚠️ `[Passive]` and `AggregateRoot` also return
nothing, but that grep has **no known-positive control** — nobody has been able to construct one — so
treat those two as _not verified_ rather than _not present_. If a task seems to need a pattern this
table does not list, that is a design decision to raise, not a pattern to invent silently.

⚠️ **Two claims in this paragraph have now expired, and the second one expired three lines below the
correction of the first.**

`IReducerFor<T>` does exist, and this file said for a long time that it did not. **Five files use it**:
`Notifications/Inbox/NotificationLog.cs`, `Notifications/Inbox/ReadReceipts.cs`,
`Notifications/Preferences/Preferences.cs`, `Notifications/Preferences/QuietHours/QuietHours.cs` and
`Household/Periods/Register/Register.cs` (`HouseholdPeriodsReducer`).

⚠️ **And the correction itself decayed within the day.** It read _"four files, all in
`Notifications`"_ — true when written, and false as soon as `Household/Periods` landed a reducer of
its own. A count _and_ a scope are two claims, and the scope is the one that hurts: an agent working
outside `Notifications` reads "all in `Notifications`" as "not a pattern for me". Take the count as
"several, and check", and `Household/Periods/Register` as the proof that the pattern travels.

**And a reactor exists too** — `Notifications/Delivery/NotificationReactor.cs:39`, `[Reactor] public
class NotificationReactor(INotificationDispatcher dispatcher) : IReactor`, fully documented, with
`[OnceOnly]` handlers for `ChoreCompleted`, claims and payouts. Read it as the worked example. Its
`<remarks>` are worth the detour on their own: it is the class where a nagging notification _would_ be
added, so it is the class that has to say no.

**The pattern is what matters, not the two instances.** A "none in this tree" claim is the shape most
certain to expire, because building the first one is exactly what a later agent does — and the cost is
not a gap but an inversion: an agent reaching for the right pattern is told to raise a design decision
instead of reading the worked example sitting in the tree. This file carried the corrected version of
that mistake immediately above an uncorrected instance of it for weeks. **Before trusting any
absence stated here, grep for it.**

**Reach for a reducer when the fold needs C# the projection attributes cannot express** — a
conditional, a merge with a default, anything where "what the new state is" is a function of the old
state and the event together. Prefer projection attributes when they suffice; they are declarative and
there is less to get wrong.

**A household-wide setting keys on a well-known stream**, and `QuietHours` is the worked example:
`HouseholdQuietHours.Stream` is the literal `"household"`, and the command implements
`ICanProvideEventSourceId` to return it. That is the shape to copy for anything the whole household
shares rather than one member — there is no `HouseholdId` in this model and there must not be one.

**Pure domain arithmetic is not a slice.** `Progression/Levelling.cs`, `Progression/UnlockLadder.cs`
and `Kitchen/Balance.cs` are static classes at the module root, specced directly under
`<Module>/for_<Type>/when_*/`. Put a rule there when it is a function of its inputs and nothing else;
that is the only code in the backend that can be specified without the event store.

## Declaration order inside `<Slice>.cs`

> concepts → command + its validator → constraints → events → read models + queries

The validator goes **immediately below** the command it validates. Omit it entirely when there is
nothing to validate — an empty validator is a claim that validation was considered.

## Non-negotiable invariants

These fail _silently_: the build stays green, the specs stay green, and the defect surfaces later as
wrong money or an empty screen.

### Events

1.  **An event property is never nullable.** Model an optional fact as a separate event, or resolve
    it to the concept's `NotSet` / `None` sentinel inside `Handle()`. A nullable event property makes
    every future reader branch on a thing that was never a real state.
2.  **An event never carries a `DateTime` or `DateTimeOffset`.** A business date a person chose is a
    `DateOnly` (`ChoreCompleted.CompletedOn`); when the event happened is the event context's
    business, not the payload's. A wall-clock stamp in a payload is a value that silently means
    something different in every time zone the household is not in.
3.  **An event never carries its own event source id.** The stream _is_ the id. `ChoreCompleted` is
    appended to the member's stream and carries no `MemberId`; a copy in the payload is a second
    answer that can disagree with the first.
4.  **Name the business fact, not the mutation.** `MemberJoinedHousehold`, not `MemberCreated`.
    `RewardSettled`, not `RewardPaid` — no payment happened in the system, a parent asserted one
    happened outside it. `ChoreRetired`, not `ChoreDeleted` — the completions already recorded stay
    valid and the kroner already earned stay owed.
5.  **Copy onto the event what the fact was worth at the time.** `ChoreCompleted` carries the title,
    kind, reward and level as they stood that day. Re-pricing a chore next month must not rewrite
    what a child was told she earned last Tuesday.
6.  **A `[Flags]` enum never reaches an event or a read model.** Carry the mask as an `int` concept
    with a `.Mask` accessor returning the enum at the point of use — `Chores.ChoreSchedule`,
    `Calendar.RepeatDays`. The enum stays the right type _in memory_, and on a `[Command]`, where it
    is the ergonomic shape for a person ticking boxes.

        **The failure mode: it writes fine, throws on read, and takes the projection with it.**
        `Cratis.Json.EnumConverter` tests every value it reads with `Enum.IsDefined`, which is the wrong
        question about a flags enum — combinations are composed at runtime and only a handful were ever
        given names. A chore on Mondays and Wednesdays is `1 | 4 = 5`, which nobody declared. It appended
        without complaint and then threw
        `Unable to convert "5" to Enum "Varde.Chores.Weekdays". Value is not defined.` out of the
        projection — an ordinary chore a parent could define and never read again. Only the named
        combinations (`SchoolDays`, `Weekend`, `EveryDay`) ever round-tripped, which is exactly why every
        spec looked green.

        ⚠️ **Do not "simplify" one of those concepts back to its enum.** It compiles, the type reads
        better, and the specs that use a _named_ combination keep passing. `Chores/Catalog/for_ChoreDefinition/when_a_chore_is_defined/and_it_is_expected_on_mondays_and_wednesdays.cs`
        exists to go red when someone does; keep a spec of that shape beside any new mask.

        ⚠️ **Changing an event property's type is a breaking change to every event already stored**, and
        this is the change that makes it — enum to `int` concept is exactly the shape that does it. An
        enum reaches an event as its **name**: `{"kind":"Oppdrag"}`, `{"role":"Child"}`, mapped back
        through the schema's `x-enumNames`. An `int` concept's schema is
        `{"type":"integer","format":"int32"}` with no names on it, so a stored `"Saturday"` has nothing
        left to map through and the read throws. It throws **inside the kernel**, mid-cursor, so it takes
        the whole query with it rather than one event, and it reaches the app as an opaque
        `Status(StatusCode="Unknown", …)` exception with nothing store-shaped in the message. Emily's board
        came back empty for this reason and it read exactly like a projection bug.

        For disposable development data the answer is `./scripts/dev.sh reset` — reseed, do not debug.
        Recognise it by the message: `An element of type 'String' cannot be converted to a

    'System.Int32'`out of`EventConverter.ResolveContent`. `scripts/smoke.sh`prints that instruction
    when the board check fails, so the next person does not have to know this. The script is scoped
    to this project's volumes; a bare`docker compose` in this checkout is what
    [`general.md`](general.md) warns reaches a neighbouring project's stack. ⚠️ Never reset household
    data: before a real deployment the same event-type change needs an explicit revision or migration.

        ⚠️ **This paragraph used to end _"which is the only reason the remaining conversions in `Kitchen`
        and `Routines` are still cheap"_. There are none remaining.** All three masks now ride an `int`
        concept on their events — `Chores.ChoreSchedule`, `Kitchen.DishProteins`, `Kitchen.DishOccasions`
        and `Routines.RoutineDays` — each with a `…nobody_named` projection spec beside it that goes red
        if somebody "simplifies" it back. `Planning/backlog/EVENT-SHAPE-CHANGE-BREAKS-STORED-EVENTS.md`
        carries the original measurement and is worth reading before the _next_ event-shape change, which
        is what it is now for.

        `Serialization/FlagsEnums.cs` fixes the _command_ side process-wide, and its `<remarks>` records
        what was measured about the alternatives: the converter cannot be installed into the Cratis spec
        harness (a module initializer builds Cratis' type universe too early and fails 290 unrelated
        specs), and a `[JsonConverter]` attribute on the enum or the property changes the generated JSON
        schema so the projection writes nothing at all. It bit `Chores.Weekdays`, `Kitchen.MainIngredient`
        and `Kitchen.Occasion`; `Calendar.RepeatDays` was already carrying the mask as an `int` for this
        reason before the others were found.

### Read models

1. **A `[ReadModel]` parameter carries no default value.** The one exception is a `bool` driven by
   `[SetValue<T>]`, as `ChoreDefinition.IsRetired = false` is. A default on any other parameter is a
   second source of truth for the initial state, and the projection sink is the one that wins.
2. **A `[ChildrenFrom<T>]` collection and a root-level `[AddFrom<T>]` of the same event type cannot
   live on one read model.** The children clause contributes nothing — the collection stays empty
   while the root total projects correctly, and nothing throws. **Split the read model.** This is not
   theoretical: `MemberStanding` and `MemberCompletionLog` are two read models on the same key for
   exactly this reason, and while they were one the "already done today" rule could never fire, so a
   chore could be completed and paid out repeatedly in a single day. `Source/Varde/Progression/Standing/CompletionLog.cs`
   carries the full reproduction; read it before merging any two read models.
3. **A projection sink writes only the properties an event actually touched.** A member who has
   joined and completed nothing has no totals in their document at all, and an absent property
   materializes as `null`, not as zero — on the one path that must work, the brand-new member's
   first load. `MemberStanding` handles this by declaring the totals nullable and normalising on the
   way out through `init`/`get` accessors; a parameter default cannot do it, because materialization
   also assigns through `init`.
4. **A child-only read model with no root scalar does not exist until its first child does.**
   Chronicle deliberately does not persist an untouched empty collection. `MemberCompletionLog`
   and `ChoreCompletionLog` therefore begin with the first `ChoreCompleted`, not with
   `MemberJoinedHousehold` or `ChoreDefined`; callers treat a missing log as empty history and inject
   it as nullable. A shell document materialized by the in-process harness was a harness artifact,
   not production state.
5. **A read model with no query method has no HTTP route and no generated proxy.** That is the whole
   mechanism keeping the PIN verifier off the wire — see
   `Source/Varde/Household/Members/Credentials/Credentials.cs`. Adding a query method there would
   silently publish it. Before adding a query method to any read model, ask what the model contains.

### Queries

1. **One-shot reads in a composed query go through `readModels.GetInstances<T>()`; an injected
   `IMongoCollection<T>` is only for the live-observable form `collection.Observe()` returning
   `ISubject<IEnumerable<T>>`, as in `Chores/Catalog`.**

    ⚠️ This rule previously gave a mechanism, and **the mechanism was wrong in both halves** — the
    correction is kept visible because the wrong version reads perfectly plausibly. An injected
    collection does _not_ resolve against some other namespace: `DefaultMongoDatabaseNameResolver`
    gives `<Cratis:MongoDB:Database>.<camelCase plural of T>`, which is exactly where Chronicle
    writes the read model. And a one-shot `Find` through it does return rows — `Observe()`'s own
    initial query _is_ `collection.Find(FilterDefinition.Empty)` on that same injected collection.

    The real reason is that **the two reads travel different configuration.** `GetInstances<T>` rides
    the Chronicle gRPC connection; an injected collection opens its own MongoDB connection from
    `Cratis:MongoDB`. An application can therefore have one of its two data paths correct and the
    other wrong, and the wrong one **fails silently** — Mongo answers a database that does not exist
    with zero rows rather than an error, so every observable query settles on an empty set with every
    gate green. Keep the places that depend on that second connection to the ones that cannot avoid
    it. There are **ten** today, all `Observe()` — this line said nine until 2026-08-11 and
    `Chores/Describe` made it ten. The number is a tripwire rather than a fact: it is here so that a
    count taken before adding an eleventh is a decision rather than an accident.

    ⚠️ **`Cratis:MongoDB:DirectConnection` is load-bearing in development, and the port is ignored
    without it.** The `cratis/chronicle:*-development` image initiates its bundled Mongo as a
    single-member replica set whose member host is literally `localhost:27017` — the address seen
    from _inside_ the container. Without `directConnection` the driver treats the configured address
    as a **seed only**: it connects, asks `hello`, learns the topology, and re-targets every later
    operation to `localhost:27017`, discarding the host and port that were configured. Overriding
    `Cratis:MongoDB:Server` does not help, because discovery throws the override away. On a machine
    where something else owns 27017 the app reads a _different project's_ database server, finds no
    such database, and shows an empty member picker. `appsettings.Development.json` sets it;
    `deploy/docker-compose.yml` gives Mongo a real hostname whose replica-set member matches, so
    discovery is correct there and must stay enabled.

    The one genuine namespace trap: a non-default `X-Tenant-Id` suffixes the database to
    `<Database>+<tenant>`, which Chronicle does not write to. Varde's frontend never sends the header.

2. **`IReadModels.GetInstanceById<T>()` takes a `ReadModelKey`, not a concept.** Pass
   `id.Value.ToString()`. Handing it the concept compiles and returns null forever.
3. **Every static query method and every `[Command]` carries an explicit `[Roles(...)]` or
   `[AllowAnonymous]`.** Arc routes a static method by its return shape, so making it non-public is
   not a way to keep it off the wire. Roles are always `nameof(MemberRole.X)`, never a string
   literal. Never check a role with an `if` inside `Handle()`.

    ⚠️ **`[Roles]` says _which roles_, never _whose data_ — and until 2026-08-11 nothing in this tree
    said the second part for a query.** A role gate keeps a route off the public internet; it cannot
    express _own, or a parent's on a child's behalf_. Five queries carried `<remarks>` claiming a
    session rule they did not have, and two were **exploited before they were fixed**: signed in as a
    child, a request naming a parent's id returned **HTTP 200** with that parent's entire inbox, and
    with their entire preferences document.

    **A query that returns something personal needs an ownership rule of its own.** Two shapes exist,
    and they refuse differently:
    - **`QueryValidator<{ReadModel}{Query}Parameters>`** — `Household/Members/Preferences` is the
      worked example and the **first in the tree**. Refuses **400**, `isValid: false`, **localized per
      request**, through the channel commands already use. Prefer it.
    - **A session check inside the body**, throwing — what `Notifications` settled for. Refuses
      **500** with an English constant, because Arc routes every query exception through
      `QueryResult.FromException` and offers no way to produce `QueryResult.Unauthorized` from inside
      a query. It works and it is worse; convert when you touch one.

    ⚠️ **The validator binds by NAME, and a rename unwires it in silence.** Arc matches
    `{ReadModel}{Query}Parameters` and, on no match, **falls back to per-argument validation with no
    diagnostic**. Measured: renaming one property reopened the hole live — HTTP 200 with the whole
    document, a clean build, and every other spec green. **So the parameters type needs its own spec
    asserting the binding**, or the guard is one refactor from being decorative.

    ⚠️ **And a refused read must never answer with an empty value or `null`.** Empty is a legitimate
    answer for several of these, and `null` only _looks_ distinguishable in C#: the generated proxy
    declares `defaultValue` as `{} as any`, so a null arrives in the browser **shaped like a real
    answer with nothing in it**. See the query-default table in [`react.md`](react.md).

    ✅ A genuine **403** _is_ reachable through `IAuthorizationQueryFilter`, which short-circuits
    before validation. **Executed on a live stack on 2026-08-11**, twice: a filter returning an
    unauthorized `QueryResult` answers HTTP **403** with `isAuthorized: false` and no stack trace,
    and it fires selectively — every other route kept its behaviour. This paragraph said _"read from
    the decompiled assembly and never run"_ until then.

    ⚠️ **It can also carry a localized message, which this file assumed it could not.** `QueryResult`
    is not a record, so `with` fails (`CS8858`), but
    `new QueryResult { CorrelationId, IsAuthorized = false, ValidationResults = [...] }` compiles and
    returned 403 with a Norwegian sentence. Measured, not reasoned.

    ⚠️ **It is still not automatically the right answer, and the reason is architectural rather than
    technical.** It is a **single global filter that sees every query**, so per-query ownership rules
    routed through it need a central registry — the exact opposite of this codebase's vertical
    slices, where a `QueryValidator` binds per route and lives beside the thing it guards. 403 is the
    honester status code; a registry of every ownership rule in the application is a worse shape than
    a slightly wrong status code. **That trade is a decision to take deliberately, not a cleanup.**

### Commands

1. **A command with more than one candidate event-source-id property must implement
   `ICanProvideEventSourceId`** and state the choice. Two `MemberId`/`ChoreId`-shaped properties and
   no `GetEventSourceId()` is analyzer ARCCHR0002. `Chores/Complete` keys on the member, not the
   chore, because a completion is a fact about a person's day — the reasoning belongs in the method's
   `<remarks>`, since the compiler can only tell you that a choice is _needed_.
2. **Never `RuleFor(command => command.SomeConcept.Value)` in a validator** — analyzer ARC0013.
   A payload that omits the field leaves the concept `null`, and the selector dereferences it before
   any rule runs, so the request throws _out of_ the validator instead of producing the validation
   error the caller should have received. The concept's implicit conversion to its primitive
   dereferences the same way, so `RuleFor(c => c.Reward)` with a numeric comparison is no safer.
   Select the whole command and null-check inside `Must`:

    ```csharp
    RuleFor(command => command)
        .Must(command => command.Reward?.Value <= MaximumReward)
        .WithMessage(_ => ChoresMessages.Define_RewardTooHigh);
    ```

    `RuleFor(command => command.Kind).NotEqual(ChoreKind.None)` is fine — an enum is not a reference.

3. **Every rule carries a `.WithMessage(_ => <Module>Messages.<Key>)`** — the lazy accessor form,
   never a string literal. See [`localization.md`](localization.md) for why the laziness is
   load-bearing.
4. **Authorization is `[Roles]`; ownership is a validator rule.** `[Roles]` answers "may a Child do
   this at all"; `session.Is(command.MemberId) || session.IsParent` answers "may _this_ child do it
   to _that_ member". Both are needed on any command that names a member in its payload.

### Handler shapes in use

| Return                                   | Meaning                                               | Example                                                                  |
| ---------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------ |
| `TEvent`                                 | one event on the command's resolved stream            | `Chores/Retire`                                                          |
| `(TIdConcept, TEvent)`                   | opens a new stream with its first fact                | `Chores/Define`, `Household/Members/Add`                                 |
| `IEnumerable<object>`                    | several events on the command's stream                | `Planning/Lists/Clear`                                                   |
| `Handle(TProvided)` after `Provide(...)` | IO or a lookup done before the decision               | `Rewards/PayOut`                                                         |
| `Handle(TReadModel)`                     | the read model itself, injected — no `Provide` at all | `Planning/Lists/Clear`, `Routines/AddStep`, `Calendar/Events/Reschedule` |

**A read model parameter — on a validator constructor, on `Provide()` or on `Handle()` — is resolved
by the command's event source id, that key and no other.** There is no per-parameter key selection in
Arc: the parameter type picks _which_ read model, the command's resolved key picks _which instance_.
So when the model you need is keyed on the command's stream, inject it straight into `Handle()` and
skip `Provide` entirely.

⚠️ **A read model keyed on anything else must be read explicitly through `IReadModels`.**
`Rewards/Claim` keys on the member, while `RewardOffering` is keyed on the reward — which is exactly
why its `Provide(IReadModels)` cannot be collapsed. Injecting `RewardOffering` into `Handle` there
would ask for one filed under the _member's_ id, resolve null, and reject **every** claim with an
HTTP 400 that reads "reward does not exist". It compiles, and only the claim screen ever finds out.

What a missing read model does depends on the annotation, and both are validation failures rather
than server errors: a **non-nullable** parameter that resolves to nothing becomes HTTP 400
(`ReadModelDoesNotExistForCommand`); a **nullable** one is handed `null`, so declare it nullable when
"does not exist" is a real state you mean to handle. A command carrying no usable key at all is a 400
either way. `ARC0006` is suppressed project-wide because this project deliberately injects
non-nullable must-exist read models — see [`csharp.md`](csharp.md).

`Provide()` is for the reads injection cannot do — a different key, several sources, or a read that
can fail — and for a derivation worth naming and specifying on its own. When the read can fail,
`Provide` returns `Result<TProvided, ValidationResult>` and the error becomes an ordinary validation
rejection (`Chores/Complete`, `Rewards/Claim`). `Handle()` decides, and must never reach for
`IReadModels` or any other reader itself; whatever it needs arrives as a parameter.

Never inject `IEventLog` into a handler or a validator. Everything a slice appends is expressed
through the return type.

## Concepts

- A **stream key** extends `EventSourceId<T>`: `MemberId`, `ChoreId`, `RewardId`. Never
  `ConceptAs<Guid>` for something that keys a stream.
- Everything else extends `ConceptAs<T>`: `ChoreTitle`, `RewardAmount`, `Level`, `Pin`.
  `CompletionId` is `ConceptAs<Guid>` on purpose — it identifies an entry _within_ a stream, not a
  stream.
- Every concept gets `NotSet` (reference-shaped) or `None`/`Nothing` (numeric), an implicit
  conversion from its primitive, and `New()` when it is minted. Global invariants — length, range,
  format — go in a `ConceptValidator<T>` beside it, not in every command validator that touches it.

## Constraints

Uniqueness is a Chronicle `IConstraint`, never a validator read — a validator reads before the
append and two requests can both pass it. The constraint is enforced by the kernel at append time,
so it holds under a race.

```csharp
public class UniqueMemberNameConstraint : IConstraint
{
    public const string Name = "unique-member-name";

    public void Define(IConstraintBuilder builder) => builder
        .Unique(_ => _
            .On<MemberJoinedHousehold>(@event => @event.Name)
            .IgnoreCasing()
            .WithMessage(_ => HouseholdMessages.Add_NameMustBeUnique)
            .WithName(Name));
}
```

The message is always the fluent callback so it can be localized; the `const string Name` exists so
the spec can assert the constraint by name rather than by message.
