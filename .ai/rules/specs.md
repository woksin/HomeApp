---
applyTo: '**/when_*/**/*.cs,**/for_*/**/*.cs,**/for_*/**/*.ts,**/given/**/*.cs'
paths:
    - '**/when_*/**/*.cs'
    - '**/for_*/**/*.cs'
    - '**/for_*/**/*.ts'
    - '**/given/**/*.cs'
name: Specs
description: BDD specification layout, the scenario tools, and the false-greens that make a spec look like it is working when it is not.
---

# Specs

Specs live **inside** the production project, beside the code they specify. `Source/Directory.Build.props`
adds the test packages in Debug only; `Source/Directory.Build.targets` strips every `when_*/`,
`for_*/` and `given/` folder from Release. Two independent mechanisms, so nothing test-shaped can
reach the shipped assembly.

Specs are mandatory for every slice — Phase 2 of the workflow in [`general.md`](general.md).

## Layout

| Folder                                      | Holds                                                      |
| ------------------------------------------- | ---------------------------------------------------------- |
| `<Slice>/when_<behaviour>/`                 | specs driving the slice's command                          |
| `<Slice>/for_<ReadModel>/when_<behaviour>/` | specs driving a projection                                 |
| `<Module>/for_<Type>/when_<behaviour>/`     | specs for pure domain logic (`Progression/for_Levelling/`) |
| `<Slice>/when_<behaviour>/given/`           | shared base contexts for that folder                       |

- `when_` appears in exactly one place: the folder that names the behaviour. Everything below it is
  `and_`, `with_`, `without_`, `having_`.
- **One `Specification` class per file**, and the class name _is_ the file name, in `snake_case`.
  The namespace mirrors the folder path. The folder listing is the table of contents.
- Read `for_MemberCompletionLog/when_a_chore_is_completed/and_it_lands_in_the_members_history` aloud:
  it should be one plain English sentence about the household. Never name the mechanism —
  no `_is_projected`, `_is_mapped`, `_is_persisted`.
- Assertions are `should_<outcome>`, one assertion per method.

## The shell

```csharp
#if DEBUG
using DefineChore = Varde.Chores.Define.Define;

namespace Varde.Chores.Define.when_defining_a_chore;

public class and_it_is_an_oppdrag_anyone_in_the_household_can_take : given.a_parent_defining_a_chore
{
    async Task Because() => Result = await Scenario.Execute(new DefineChore(...));

    [Fact] void should_succeed() => Result.ShouldBeSuccessful();
}
#endif
```

- **Every spec file is wrapped in `#if DEBUG`.** Without it the file fails the Release compile
  before the strip even applies.
- Alias the command type at the top (`using DefineChore = ...`) — the bare name resolves to the
  namespace segment otherwise.
- `Establish()` sets up, `Because()` performs the single action, `[Fact] should_*()` asserts. Each
  may be `void` or `async Task`. Cratis runs `Establish` base-first up the inheritance chain; never
  call `base.Establish()` yourself.
- Almost no `using` directives are needed — `Source/Varde/GlobalUsings.cs` has a `#if DEBUG` block
  importing xUnit, NSubstitute, the Cratis testing namespaces and `Varde.given`.
- Read-model values are asserted with plain xUnit `Assert.*`. Shouldly is not installed.

## `given/` base contexts

Live at `<Slice>/when_<behaviour>/given/<readable_name>.cs`, namespace `….when_<behaviour>.given`,
inherited as `: given.<readable_name>` with no `using`. Named as the precondition phrase, actor
included: `a_parent_defining_a_chore`. Protected members are `PascalCase`.

**Never put a `[Fact]` on a `given/` base.** Facts are discovered on the concrete leaf class only, so
an inherited fact silently never runs — it will not fail, and it will not appear in the count.

Put something on the base only when it is a constant valid backdrop. The moment a spec varies it,
it belongs in the leaf: what varies is what the spec is about, and hiding it on a base makes the
file unreadable on its own.

## The three scenario tools

| Tool                            | Tests                                                               | Default for                            |
| ------------------------------- | ------------------------------------------------------------------- | -------------------------------------- |
| `CommandScenario<TCommand>`     | authorization + validators + `Provide()` + `Handle()` + the appends | State Change slices                    |
| `ReadModelScenario<TReadModel>` | projection output from a sequence of events                         | State View slices                      |
| `EventScenario`                 | append semantics with no command pipeline                           | constraint violations                  |
| `Specification` alone           | a pure function                                                     | `Levelling`, `UnlockLadder`, `Balance` |

### Command specs

**`.Execute()` for the happy path, `.Validate()` for a rejection.** `Validate` runs authorization
and validation and stops — no handler, no append. A rejection spec asserts `ShouldNotBeSuccessful()`
**and the rule that was supposed to fire, by name**:

```csharp
[Fact] void should_not_succeed() => _result.ShouldNotBeSuccessful();

[Fact] void should_refuse_to_pay_a_second_time_for_one_car() =>
    _result.ShouldHaveValidationErrorFor(ChoresMessages.Complete_AlreadyDoneByAnother);
```

⚠️ **This rule said `ShouldHaveValidationErrors()` — the blanket form — and that instruction did real
damage.** The blanket assertion also passes when a _different_ rule fires and when the validator
**throws**: Arc catches a throwing validator and refuses the command with a generic message, so the
spec is green against a rule that never ran. That is not hypothetical here — it is exactly how the
already-done-by-another rule shipped green while `IReadModels.GetInstances` was throwing
`GrainNotAvailableInTestScenario` underneath it (`Chores/Complete/when_completing_a_chore/and_a_sibling_already_did_this_shared_chore_today.cs`
carries the account in its own comments).

A session converted all **60** blanket assertions to named ones and **none of them failed when
converted**, which is what made the sweep look like tidying rather than a rule change. The rule text
here was not updated with it, so the pattern came straight back: **seven** stood in the tree on
2026-08-11, every one in a slice written after the sweep — four in `Chores/Describe`, two in
`Chores/Amend`, one in `Rewards/PayOut`. Against 94 `ShouldHaveValidationErrorFor` and 30
`ShouldHaveValidationErrorBecauseOf`, so the corpus convention was unambiguous and this file was the
last place still teaching the old one.

⚠️ **This paragraph said _nine_, and the breakdown beside it summed to seven** — the file contradicted
itself in adjacent sentences. Nine was a count of **grep hits**, two of which are the comment prose
above recording the original defect. Counting lines is not counting occurrences.

⚠️ **And the seven were not the false green this section describes.** Each already carried a named
`ShouldHaveValidationErrorFor` in a separate `[Fact]` beside it, so the blanket call was a redundant
_third_ assertion, and **no spec in this tree was asserting rejection without naming its rule.** Real,
and smaller than it was written up as. Settled by mutation: swapping a rule's message key for another
in the same validator — the rule still fires, with the wrong message — left every blanket assertion
green and turned every named one red.

**All seven are gone, and `Source/Varde/for_specDiscipline/` now fails the build on the blanket form**,
naming file and line. It skips comment lines on purpose: a gate that forbade writing this account down
would delete the reason the gate exists, and it failed on its own first run for exactly that reason.

**The lesson is about where a convention lives.** Sweeping the call sites is the visible half; the
instruction that generates new call sites is the half that decides whether the sweep holds. This
section is now enforced rather than merely stated — which is the only form that survives.

⚠️ **Every command spec must set the caller's role, including rejection specs.** Use
`.AsRole(MemberRole.Parent)` or `.AsMember(memberId, MemberRole.Child)` from
`Source/Varde/given/CommandScenarioExtensions.cs`. Omitting it is a **false green**: authorization
runs ahead of validation, so the caller is denied before the rule under test is ever reached; an
unauthorized result carries no validation errors, so `ShouldHaveValidationErrors()` fails for the
wrong reason while `ShouldNotBeSuccessful()` keeps passing. That combination reads exactly like a
spec that works. `.WithToday(date)` pins the household clock the same way, so a spec never depends
on the day it runs.

### Event assertions

```csharp
[Fact] async Task should_credit_the_child_rather_than_the_parent() =>
    await _scenario.EventSequence.ShouldHaveAppendedEvent<ChoreCompleted>(
        _emily,
        @event =>
            @event.ChoreId == _washTheCar &&
            @event.Kind == ChoreKind.Oppdrag &&
            @event.CompletedOn == _today &&
            @event.ExperienceAwarded.Value == 35 &&
            @event.RewardAwarded.Value == 15 &&
            @event.LevelAtCompletion.Value == 2);

[Fact] async Task should_append_nothing_besides_the_completion() =>
    await _scenario.EventSequence.ShouldHaveTailSequenceNumber(0);
```

- ⚠️ **Event-sequence assertions return `Task` and vanish silently if not awaited.** A
  `[Fact] void` that calls one without `await` discards the assertion; the spec passes no matter
  what the code does, and `CS4014` cannot see it. Always `[Fact] async Task should_…() => await …`.
- **Assert every appended event, and every meaningful property.** AND the properties into one
  predicate; a predicate that returns `true` asserts nothing.
- **Pin the tail.** `ShouldHaveTailSequenceNumber(n)` is what proves nothing _extra_ was appended.
  **Sequence numbers are zero-based** — one event means tail `0`, three events mean tail `2`.

### Seeding — three paths, and confusing them is a silent green

| Path                                                                           | What it does                                      | Use for                                             |
| ------------------------------------------------------------------------------ | ------------------------------------------------- | --------------------------------------------------- |
| `Scenario.Given.ForEventSource(id).ReadModel(instance)`                        | hands the pipeline a read-model instance directly | a backdrop the spec is _not_ about                  |
| `Scenario.Given.ForEventSource(id).Events(...)`                                | materializes the read models from real events     | anything that depends on the projection being right |
| `new EventScenario()` + `.Given…Events(...)` then `.EventSequence.Append(...)` | real appends against the kernel                   | constraint violations only                          |

⚠️ **A spec that hand-seeds its read models cannot tell you the projection works.** It asserts the
rule against a world you built by hand, so it stays green while the projection that has to build
that world in production produces nothing. That gap let a real defect survive here: the "already done
today" rule was covered by a spec that hand-seeded the completion history, while the projection
feeding it produced an empty collection, so one chore could be completed and paid out repeatedly in
a single day. `Chores/Complete/when_completing_a_chore/and_the_same_chore_is_completed_twice_in_one_day`
is the spec that closes it — same rule, driven from `Events(...)` — and it is deliberately kept
beside its hand-seeded sibling.

Use hand-seeding for backdrop, and drive from `Events(...)` for **anything the spec is actually
about**. A money-affecting rule gets the event-driven form, always.

⚠️ **`MemberStanding` has a narrow command-scenario compatibility seam on the current Cratis
versions.** `Cratis.Arc.Chronicle.Testing` constructs an uninitialized read model before projecting
command-scenario events. `MemberStanding` normalizes its absent concept totals through its getters,
so Chronicle's numeric add mapper receives a concept object and `Convert.ChangeType` throws
`Object must implement IConvertible`. A direct `ReadModelScenario<MemberStanding>` starts from the
schema and works, as does the live kernel. Use
`await scenario.WithStandingFromEvents(memberId, events)` from `Source/Varde/given/` in a command
spec: it projects the standing through the direct scenario, seeds the same raw events for every other
read model, and pins only that projected standing. Never replace it with totals written by hand — the
helper exists to preserve the event-driven money assertion, not weaken it.

### Projection specs

`ReadModelScenario<T>` with the events in `Because()`:

```csharp
void Establish() => _scenario = new();

async Task Because() =>
    await _scenario.Given.ForEventSource(_emily).Events(
        new MemberJoinedHousehold("Emily", "fox", MemberRole.Child, "hashed:1234"),
        new ChoreCompleted(...));

[Fact] void should_stand_on_the_members_own_id() => Assert.Equal(_emily, _scenario.Instance!.Id);
```

Assert **every** property, including `Id` and the `[SetValue]` flags, and add a spec that projects
the creating event _alone_ so the initial values are covered — that is the case a brand-new member
hits on their first load, and the one where a normalising `null` default is either right or a crash.

A child-only read model with no root scalar is the exception: Chronicle does not persist an untouched
empty child collection, so the creating event materializes **no instance**. Assert `Instance` is null
instead of inventing a shell document, and make production callers treat absence as empty history.
`MemberCompletionLog` and `ChoreCompletionLog` are the worked examples; both begin with their first
completion. Feed a projection only the events it subscribes to unless the spec is explicitly proving
that an unrelated creating event leaves no document.

### Constraint specs

Constraints are kernel-enforced at append time, so they need a real append — `CommandScenario.Given`
never reaches the log:

```csharp
readonly EventScenario _scenario = new();

async Task Establish() =>
    await _scenario.Given.ForEventSource(MemberId.New()).Events(new MemberJoinedHousehold(...));

async Task Because() =>
    _result = await _scenario.EventSequence.Append(MemberId.New(), new MemberJoinedHousehold(...));

[Fact] void should_violate_the_unique_member_name_constraint() =>
    _result.ShouldHaveConstraintViolationFor(UniqueMemberNameConstraint.Name);
```

Assert the constraint's `const string Name`, never its message — the message is localized and
changing a translation must not turn a spec red.

## Coverage worth having

For a State Change slice: the happy path with exhaustive event assertions and a pinned tail; one
rejection per validator rule; a constraint spec if there is a constraint; and the ownership rule
(someone acting on another member) if the command names a member.

For a State View slice: one spec per event the projection subscribes to, plus the creating-event-alone
spec.

For pure domain logic: the published values, the boundaries, and the shape of the curve — see
`Progression/for_Levelling/when_pricing_a_level/`, which pins the whole published curve as an array
rather than spot-checking a level.

## Frontend specs

Vitest, under `<Folder>/for_<Subject>/when_<behaviour>/and_<the case>.ts` — the same `for_`/`when_`
vocabulary as the backend, but ordinary `describe`/`it`/`expect` rather than the C# BDD shell. The
`describe` string restates the folder path as a sentence and each `it` is a `should_`-style phrase:

```ts
describe('when building the board and it holds due, done and locked chores', () => {
    const groups = buildBoard([due, done, locked]);

    it('should sink the finished chore rather than dropping it', () => {
        expect(groups.done.map((card) => card.id)).toEqual([choreIdOf(done)]);
    });
});
```

- **Spec the state module, not the component.** `boardState.ts`, `choresPageState.ts`,
  `payoutQueueState.ts` and the parsing half of `identityApi.ts` are pure, so they need no server,
  no DOM and no clock — and they hold the decisions worth pinning. A view that only renders its
  props does not need a spec; the logic it would have tested is next door.
- Shared builders live in `for_<Subject>/given/<name>.ts` and take a `Partial<T>` of overrides, so a
  spec states only the field it is about. A read model is data-only, so an object literal satisfies
  it structurally — do not construct one through the generated class.
- `.frontend/vite.config.ts` collects them by pattern and excludes `**/given/**`; the root
  `tsconfig.json` excludes `**/for_*/**` from the app build, so a spec never ships.
  ⚠️ **That exclusion keeps specs out of the bundle; it does not keep them out of the type check.**
  `yarn compile` does check them — verified by mutation: a `const x: number = 'not a number'` planted
  in a `for_*` spec makes it exit 1, and 0 again once reverted. An agent read the exclusion above and
  concluded its specs were unchecked, which would have made every type in them worthless; they are
  checked, and a type error in a spec is a red gate like any other.
- `Locales/for_localeKeyParity/when_comparing_en_and_no_locales.ts` is the other worked example — a
  structural gate rather than a unit spec.

## Proving a spec can fail

A passing spec proves the suite is green. It does not prove the spec _can_ go red, and a spec that
cannot fail is worse than none — it converts an unchecked area into a checked-looking one. Plant the
regression, watch the intended spec go red and check _which_ one did, then edit the code back by
hand. Never `git checkout`, `git stash` or `git reset` to undo it.

⚠️ **jsdom has no layout, and `checkVisibility()` answers `true` for everything** — including a
`display:none` subtree. Measured: a spec asserting that a hidden button is filtered out of a focus
ring passed while the filter did not exist. An assertion that rests on jsdom's answer to a layout
question holds whether the code is right or wrong, which is the most expensive kind of green. Assert
on the platform's answer only where the platform is the thing under test; otherwise construct the
case so the rule is decidable without layout.
