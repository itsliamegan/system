# Code Conventions

These apply in every language. Language files in this directory add to them.

## Design

Before writing code, ask:

- **Modeling:** What concept is this? Does a class for it already exist, or is
  it missing?
- **Ownership:** Which existing object should own this behavior? Is there a
  general path it can go through instead of a new special case?
- **Consistency:** Do sibling modules already solve this problem?
- **Public interfaces:** What will callers see and write?
- **Scope:** Did the plan or request ask for this?

### Modeling

- Give each concept its own class. When code identifies something with a
  meaning of its own (a parsed key, a set of rules, a SQL statement, a model's
  loaded relationships), model it as a named type with its own behavior. Do
  not pass dicts, tuples, or strings between functions to stand in for it.
  Classes are how a codebase builds its vocabulary.
- Put behavior on the concept it concerns, as a method, class method, or
  static method (`Condition.parse`, `Fragment.join`). Avoid module-level
  functions that take the concept as their first argument.
- Give a class only methods that apply to every one of its instances. When a
  method applies to only some of them, such as reordering a collection that is
  sometimes unordered, the class is the wrong home for the method.
- Keep data with the object it belongs to. Do not pass a value as a separate
  argument alongside an object that should carry it.
- When two attributes only make sense together and form a concept of their
  own, such as two halves of one ordering, give them a class instead of
  parallel names. A concept has a name in the domain, behavior, or a life
  beyond one object's internals. Data that is only colocated, such as a pair
  kept in one object's private state, can stay a tuple.
- Represent structure as data. Build objects (statements, clauses, trees) and
  turn them into output in one place. Do not assemble strings or nested
  formats piece by piece where they are used.
- Use composition for domain behavior. Extending a framework base class is
  fine. Avoid mixins and domain inheritance hierarchies.
- Do not extract generic helpers early. Write an operation inline where it is
  used. Extract a helper only once the operation is shared across several
  places and deserves a name. Inline a method, function, or local variable
  that has one use, whatever its length, unless its name states a concept the
  code would otherwise lack. Calls from tests do not count as uses.
- Wrap a library's type when the project should own its interface, whether to
  change the library's method names or to fix the ones it has now, so callers
  stay unaffected if the library changes or is replaced.

### Ownership

- Keep each object to its own layer. Do not reach into another object's
  private state; give it an accessor. Do not let a module take on a
  neighbor's concern.
- Check each rule once, in the layer that owns it. That layer refuses with a
  typed error, and the layers above translate the refusal rather than checking
  before they call.
- Keep an encoding that exists only to carry values across a boundary out of
  the domain. The code at that boundary writes and reads it in one place, and
  the domain keeps the values in their own types.
- Keep display order out of the model. A collection holds its items in no
  particular order, and the screen or output that lists them sorts them.
- Route variants through the general path. Express a variant in terms of the
  general operation (an existence check as a limited select) rather than
  adding a parallel method beside it. If the general path cannot express the
  variant, extend the general path.
- Decide at the top and pass down. The code that knows the context, such as a
  command or an entry point, constructs the objects and values that depend on
  it and hands them to what needs them. Nothing below is told which context
  it is in, looks up what it needs, or builds it through a hook.
- Pass a collaborator to the methods that use it. Hold it in a field only
  when a derived value reads it or the object's main work depends on it, such
  as a source the object fetches from.
- When a method's name carries another object's name, as in
  `refresh_subscriptions` or `add_show`, consider moving the method to that
  object, with its collaborators as parameters. When the method finds one of
  those objects or works across several, consider a class that holds them.

### Consistency

- Follow the codebase's names and patterns. When a sibling module already
  solves a similar problem, give the new code the same shape. Where the
  codebase's patterns contradict these conventions, follow the codebase in
  existing modules and these conventions in new ones.
- When several modules solve the same problem, solve it once in a shared
  place.
- Give equivalent operations the same name and shape everywhere.
- Before writing a concern inline, check whether the framework or the
  project's reference project has a mechanism for it, such as a guard, a
  component, or a command, and use it.

### Public interfaces

- Accept objects with named methods and declarative keys. Do not accept
  closures or lambdas, and do not expose combinators.
- Prefer explicit declarations to convention. Declarations name what they
  depend on. Do not infer names by pluralizing, suffixing, or pairing.
- Keep exports narrow. Export base types and entry points, and leave specific
  implementations in their own modules.

### Scope

- Build what the plan or request asks for. Do not add methods, exports, or
  conveniences that nothing uses.
- Do not restyle existing code outside the change.

### Machinery

- Lead with the design that has the least machinery. Do not encode behavior as
  data (enums, dispatch tables, callbacks) when control flow can express it.
- Minimal machinery means fewer structural indirections, not fewer lines.
  Prefer explicit cases over compact shortcuts.
- Least machinery counts concepts in this codebase, not dependencies avoided.
  Prefer an established library to a hand-written version of the same thing.
- When an approach turns out more complex than expected, weigh added concepts
  and visual noise as real costs alongside correctness and performance.
- Before adding a computed or derived value, check whether changing an
  upstream invariant or boundary condition removes the need for it.
- Do not extract a helper whose only shared content is a literal. Collapse
  near-duplicate functions only when their bodies are genuinely the same, not
  coincidentally similar.
- Do not add API surface to protect an invariant nobody declared. Ask whether
  the invariant is wanted before paying for it.
- Make only the part that varies pluggable, and give the extension point the
  narrowest interface that covers the known variants.
- Never model several shapes as one record with a kind field. Use a sum type
  over self-contained records, duplicating shared fields.
- Break refactors into small steps that each build and pass tests on their
  own, with no behavior change unless that is the step's point.

## Naming

- Avoid abbreviations. Use short, expressive, evocative names that make each
  value, function, type, or module's purpose clear.
- Spell out words in local and loop variable names too (`directory`, not
  `dir`).
- Name things by their role in the domain. Use the field's established
  vocabulary and the vocabulary of any reference frameworks the project
  names, including what they call variables and attributes, not only
  classes. Avoid words that mean something else in context.
- Name a class with a noun that has a meaning of its own, such as
  `Container` or `Router`. Do not turn the verb a class performs into a noun
  with "-er" (`Rescuer`), because the name only restates the verb.
- Before naming something, check what its siblings are called.
- Name a collection class for what it holds, in the plural (`Sessions`,
  `Migrations`).
- Avoid vague names such as `normalize`, `check`, `process`, `handle`,
  `entry`, `values`, or `problem`. If no precise name fits, the function is
  probably doing more than one thing.
- Do not add prefixes that restate context, such as `passed_props` or
  `declared_column`.
- Write boolean names as predicates (`is_collection`). An adjective that
  already reads as one (`invalid`) needs no prefix.
- Name a timestamp for the event it records, with a suffix for the kind of
  time it holds, such as `_at` for an instant (`published_at`) or `_on` for a
  date (`published_on`).
- Use one word per concept, consistently, whether the value is read or
  written. Reserve a different word for a genuinely different concept.
- Name a new member of an existing family (error variants, constants,
  handlers) along the axis the family already shares, not whatever is most
  locally obvious.
- When a new type mirrors an existing distinction, reuse the existing type's
  variant or case names rather than inventing synonyms.
- When each variant of a family lives in its own module, name the variant's
  types after the roles they fill (`Format`, `Compiled`) and let the module
  name carry the variant (`html`, `markdown`). Do not repeat the variant in
  the type name.
- Name a function for the narrowest question it answers. Do not let one
  function silently answer a wider question than its name says.
- During a rename, change only the sites that are genuinely the same concept,
  not ones that coincidentally share a name or shape.

## Code shape

- Indent with hard tabs at a tab width of 4 spaces, unless the language or
  format requires otherwise.
- Write control flow that reads as prose. When both branches are normal
  outcomes, use an explicit `else` instead of returning early and falling
  through. Guard clauses at the top of a function are fine.
- Handle errors first, then branch over the valid cases. Do not interleave
  error handling with case handling.
- Separate a function body into paragraphs with blank lines: after guard
  clauses, between groups of checks, and between phases.
- Prefer flat control flow. A single loop with an `if / else if / else break`
  chain beats a loop nested around another loop.
- Each conditional should ask one question about one thing. Separate
  conditions that belong to different concerns rather than fusing them into
  one guard or boolean expression.

## Ordering

- Treat a sum type's declaration order as canonical. Every match or switch
  over it, and every list of its cases, follows that order.
- When adding cases to a type with an existing grouping, place them by group
  in the declaration first, then write matches to follow it.
- When a declaration's order changes, fix every match over it in the same
  change, including rarely touched error paths.
- Keep argument and field order consistent across parallel types: the
  receiver first, and data fields before behavior fields.
- Order a class's fields as the data it owns, values derived from that data,
  work in progress, and collaborators. Within each group, put a parent concept
  before its children.
- Order a record's fields as its identity, its own data, its timestamps, then
  its references to other records.
- List collaborators in the order that the object composing them declares
  them, with sources from outside the system last.
- Give constructor parameters the order of the fields they set, and assign
  fields in declaration order.
- When a constructor links objects together, write it in two paragraphs. The
  first creates the linked objects as local variables, in the order they
  depend on each other. The second assigns every field in declaration order,
  creating any object that nothing else takes inline.
- When methods, tests, or other lists mirror a type's fields, keep them in
  the fields' order, as `script` before `style` follows `scripts` before
  `styles`.

## Comments

These rules say what to comment and where, in code, stylesheets, and
templates. `writing.md` covers how comments and docstrings are written.

- Scale comment density with intricacy: none for code that reads plainly,
  generous for intricate code that has settled.
- Write code bare while it is still churning. Explain in-flux code when you
  report the work instead.
- Do not cross-reference other functions in comments. Say what this code is
  and let the reader find its callers.
- Comment the line that can fail or depends on a hidden assumption, not the
  line that plainly does what it says.
- Do not head a block with a comment that says what it is or what it
  styles. Its names say that.
- Put a comment that explains one branch of a conditional inside that branch,
  not above the condition.
- Keep comments on enum variants or cases to one short line saying what the
  case is.
- Never leave uncertainty or TODOs in code comments. Raise them when
  you report the work instead.

## Files

- Give each domain concept its own file. A small type used only by one class
  can live beside it.
- Name a module for its main concept, in the singular.
- Order files and classes top-down: the highest-level concept first, then
  what it uses, breadth-first. Put module-level constants at the top, after
  the imports. Put supporting type aliases and helpers after the code that
  uses them.
- When adding to a file, place the new code and the declarations beside it in
  top-down order, even if that moves existing lines.

## Types and validation

- Let types carry correctness. Annotate parameters with what they actually
  accept. Do not accept `object` or `Any` and then check the type at runtime.
- Answer a question about a state or a variant with an explicit match that
  names each case, even when the match is longer or an arm looks redundant.
  Adding a case then fails the type check wherever a question does not handle
  it. Do not compare a case's stored value, or test a broader condition such
  as "not running" in place of the cases it covers.
- Validate only failures the type checker cannot catch and that would
  otherwise fail confusingly or silently. For each runtime check, be able to
  say which bug it prevents.
- Keep typing pragmatic. String keys checked at runtime against declarations
  are fine. Do not build typed wrappers or DSLs only to gain static checks.

## Errors

- Say what went wrong, plainly. Do not add usage examples or suggestions for
  how to fix it.
- Phrase errors for the same kind of failure the same way across modules.
- Have an error type take the values it names and word its own message, so
  every site that raises it is one line and cannot word it differently. Keep a
  value on the error only when something reads it.
- Release a resource in a `finally` that covers only the code after it was
  acquired.
