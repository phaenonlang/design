# Phaenon — Type checker (M2 design)

Status: **draft 0.1** · 2026-10-28 · companions: `generics.md` (M3 builds on this), `roadmap.md`

## 0. One paragraph

The checker is the product. M2 delivers a checker for the PHP subset of Phaenon — native types
plus the PHPStan docblock vocabulary — strong enough to replace PHPStan `level: max` on the first
Tequila libraries. It is local, bidirectional, flow-sensitive, and reads the rest of the program
(vendor `.php`, php-src stubs) through the same parser. Generics *syntax* is M3; the type
representation and the docblock `@template` inference are M2, because every vendor signature
already carries them.

## 1. Goals and non-goals

**Goals (M2)**

- `phn check` on `tequila/reflection` and `tequila/object-mapper` reports the same findings as
  PHPStan at level 10 — or better. Every disagreement becomes a test case.
- Type errors mean no output: `phn build` runs the checker first.
- Diagnostics are precise enough for an editor: file, line, column, span, code, fix-it where known.
- The vendor reader needs **no configuration**: Composer's autoload maps say where classes live;
  the compiler ships the php-src stubs.

**Non-goals (M2)**

- Generic syntax, variance, erasure, `reified`, `is`/`as` → M3.
- `list<T>` / `map<K, V>` as *first-class* types with literals → M4. M2 types them as PHPStan does
  (`list<T>` and `array<K, V>` are array types).
- Whole-program optimisation, dead-code elimination, incremental caching → M6.
- PHPStan's extension ecosystem (dynamic return type extensions). A handful of core functions get
  hand-written signatures instead (§5.4).

## 2. Architecture

```
internal/types      type representation, printing, subtyping, union/intersection normalisation
internal/docblock   PHPDoc parser: tags + the PHPStan type grammar → ast-free type syntax tree
internal/program    the program model: classes, functions, constants, their signatures;
                    loaders (project .phn, Composer vendor .php, embedded php-src stubs);
                    name resolution; hierarchy, trait flattening, method tables
internal/checker    binder + expression typing + flow analysis + diagnostics
stdlib/php-src/     copy of php-src *.stub.php (+ its LICENSE), embedded with go:embed
```

Pipeline for one `phn check`:

1. **Discover** project files: the paths given (`.phn`, walked) — the *checked set*. Since
   0.8.0 a plain `.php` file under a root is in it too, checked as PHP, for `phn check` and
   `phn build` alike (one collector feeds both, `phn watch` and the language server). Left out:
   the outputs, a `.php` that stands beside a `.phn` of the same name, and a file under an
   `exclude`d path, which the build copies without reading. An installed package's plain `.php`
   is read for what it declares and not reported on.
2. **Declare**: parse every checked file; collect declarations into `program.Program`. Nothing
   else is parsed yet.
3. **Resolve on demand**: a class, function or constant referenced from a checked file that is not
   in the checked set is looked up through the loader chain: project → Composer autoload maps →
   stubs. Each vendor file is parsed at most once; each declaration's signature is built lazily.
4. **Check** every checked file: bind names, type declarations, type bodies, emit diagnostics.
5. **Report**: sorted by file then position; exit code 1 on any error.

Vendor code is never *checked*, only *read*. The checked set is the unit of blame.

## 3. Types

### 3.1 The lattice

Set-theoretic, after PHPStan: a type is a set of runtime values; `mixed` is every value, `never`
is none; a union is a set union and an intersection a set intersection. Subtyping is set
inclusion. The representation (package `types`):

| Family | Types | Notes |
|---|---|---|
| top / bottom | `mixed`, `never` | `void` is `never`-like in value position and reported (P2) |
| null | `null` | `?T` is sugar for `T\|null` |
| bool | `bool`, `true`, `false` | `bool` = `true\|false` |
| int | `int`, literal `3`, range `int<0, max>` | ranges because `count()`, `strlen()`, `array-key` need them |
| float | `float`, literal `1.5` | `int` is a subtype of `float` in **parameter** position only (PHP widening) — §3.3 |
| string | `string`, literal `'a'`, `non-empty-string`, `numeric-string`, `class-string`, `class-string<T>`, `callable-string`, `literal-string` | |
| array | `array<K, V>`, `list<V>`, `non-empty-array`, `non-empty-list`, shapes `array{a: int, b?: string}`, `callable-array` | key type ⊆ `array-key` = `int\|string` |
| object | `object`, class `Foo`, `Foo<T, U>`, `static`, `self`, `$this`, enum case `Foo::Bar` | class types carry type arguments from M2 — vendor docblocks have them |
| callable | `callable`, `callable(A, B=): R`, `Closure(A): R`, `pure-callable` | |
| iterable | `iterable<K, V>` | = `array<K, V>\|Traversable<K, V>` |
| other | `resource`, `scalar` (= `int\|float\|string\|bool`), `array-key`, `numeric` | |
| generic | type parameter `T` (with bound), conditional types (`T is X ? A : B`) read but treated as their union | |

Representation rules: unions are flat, sorted, deduplicated and *simplified* (`int|3` → `int`;
`true|false` → `bool`; `A|B` where `A <: B` → `B` for object types). Intersections contain only
object types (`A&B`) or `callable&object`; an intersection of two unrelated final classes is
`never`. Literal types are kept until a union exceeds 8 members, then widened to the primitive
(PHPStan does the same).

### 3.2 Printing

Types print in PHPStan vocabulary (`array<string, Foo>`, `list<int>`, `'a'|'b'`, `Foo<T>`); a type
prints the same whether it came from native syntax or a docblock. This is also what M3's docblock
emitter prints. Native-printable types (`int|string`, `?Foo`, `Foo&Bar`) have a second printer
for the emitted PHP signature.

### 3.3 Subtyping

`IsSubtype(a, b)`, structural on the lattice, nominal on classes:

- class `A <: B` iff `B` is `A`, an ancestor of `A`, an interface `A` implements (transitively), or
  `object`. Enums and anonymous classes are classes. Every class `<: object`.
- `A<X> <: B<Y>` iff `A <: B` and the arguments compare according to the parameter's variance
  (`@template-covariant` / `out`, `@template-contravariant` / `in`, invariant by default). M2
  implements this because vendor docblocks declare variance; M3 adds the syntax.
- `callable(A): R <: callable(B): S` iff `B <: A` (contravariant parameters) and `R <: S`.
- shapes: `array{a: int} <: array{a: int|string}`; a shape is a subtype of `array<K, V>` when every
  key and value fits; optional keys are `?` and a missing key is not `null`. *2026-11-15 (§9, "A
  shape is held as PHPStan holds it"):* a key more than the expected shape names is fine, but for
  a tuple, which is exact (`collections.md` §2.4). An unsealed shape may hold any key it does not
  name, with any value: against a shape, an entry it does not name must be optional and take
  `mixed`; against an iterable it is iterated with what it does not name, so
  `array{a: int, ...}` is no `iterable<string, int>`; against `array<K, V>` only its named
  entries are compared, as PHPStan compares them. A general array is a shape only when the shape
  is unsealed and each entry is optional and takes the array's values where its keys reach it.
  `IsAcceptable` adds what PHPStan accepts of a general array that might be the shape.
- `int <: float` **only** in parameter and return positions under PHP's widening rule, exposed as
  `IsAcceptable(arg, param)` — never in `IsSubtype`. `strict_types=1` is the only mode.
- literals: `3 <: int`, `'a' <: string`, `'Foo' <: class-string` iff `Foo` is a known class.
- `static` and `$this` resolve against the current class (`$this <: static <: self`), and
  `static` in a return type of class `C` is `C` for the caller when the receiver is `C`.

### 3.4 Narrowing

A *predicate* is a boolean expression the checker understands; evaluating it yields two
environments (then/else). Predicates recognised in M2:

| Predicate | then | else |
|---|---|---|
| `$x instanceof Foo` / `$x instanceof $cls` | `$x & Foo` (or the class-string's class) | `$x \ Foo` |
| `is_int/is_float/is_string/is_bool/is_array/is_object/is_null/is_iterable/is_callable/is_scalar/is_numeric/is_countable/is_resource($x)` | intersect | subtract |
| `is_a($x, Foo::class[, true])`, `is_subclass_of` | `$x & Foo`, or `$x & (Foo\|class-string<Foo>)` when `$allow_string` (`is_subclass_of`'s default) | — |
| `$x === null`, `null === $x`, `$x !== null`, `isset($x)`, `empty($x)` | as expected | |
| `$x === 'lit'` / `$x === Foo::Bar` / `$x === true` | literal / enum case | subtract literal |
| `$x`, `!$x` (truthiness) | remove `null`, `false`, `0`, `''`, `'0'`, empty array | keep falsy |
| `$a && $b`, `$a \|\| $b`, `!$p`, `($p)` | combined | |
| `count($x) > 0` / `=== 0`, `$x !== []`, `array_key_exists('k', $x)`, `in_array($x, [...], true)` | non-empty / shape key / literal union | |
| `array_is_list($x)` | a list of what the array held | — |
| a call whose callee has `@phpstan-assert T $x`, `@phpstan-assert-if-true` or `@phpstan-assert-if-false` (`@psalm-` and `@assert` alike) | the argument as the tag says: after the call, or in the branch the tag names | the negation, where the tag says |
| `mb_check_encoding($b, 'UTF-8')` on a `bytes` operand (2026-11-09) | `string&bytes` (`strings.md` §6) | `bytes` |
| `assert($p)`, `if (!$p) throw/return/continue/break/exit` | narrowing continues after the statement | |
| `match (true) { $p => … }` arms, `switch` with `===` semantics on literal subjects | per arm | |

Narrowing applies to **paths**: `$x`, `$x->prop`, `$x['k']`, `$this->prop`, `Foo::$prop`. A
property path is invalidated by any call on the same object, any assignment to a prefix of the
path, and by `unset`. A variable path is invalidated by assignment and by reference capture
(`&$x`, `use (&$x)`, passing to a by-ref parameter, `global`).

*Since 2026-11-09 (roadmap D26, §9) these predicates are how a Phaenon program tests a type: `is`
and `as` are gone, and PHP's tests are the only ones.*

*2026-11-20 (§9, "A narrowed type parameter is the parameter still"): a value of a type parameter
is narrowed in its bound and stays the parameter, `T of int` or `T&Row`; the table's intersect and
subtract are then those of the bound, and the cases where the parameter is lost are listed there.*

*2026-11-27 (§9): an `-if-true` or `-if-false` tag also holds negated in the branch it does not
name, the exact `=T` form excepted; `$x::class === Foo::class`, and `get_class($x)` compared so,
is a predicate that makes `$x` a `Foo` where it holds and takes nothing away where it does not;
and no test narrows the result of a call whose side effects are certain.*

### 3.5 Flow analysis

Abstract interpretation over the AST with an environment `var → type` plus "definitely assigned"
bits. Rules:

- Branches merge by union of each variable's type; a variable assigned on only some branches is
  *maybe undefined* after the merge, and reading it is P2 (PHPStan: "might not be defined").
- `return`, `throw`, `exit`, `continue`, `break`, calls to `never` functions end a path.
- Loops: iterate the body with the environment joined from the entry and the back edge until a
  fixed point; after 3 iterations the changing variables are widened to their declared type, or
  to the union's primitive. An integer is generalised between passes as PHPStan generalises it,
  the bound that moved opening, and a `for` whose condition compares its counter with an integer
  literal leaves the counter what the failing comparison leaves of it (§9, "Arithmetic on int
  ranges computes a range that holds every value PHP gives"). `foreach` keys/values come from
  the iterable's key/value types; a `foreach` over a possibly-empty iterable may not assign its
  variables, and one over an array that holds nothing never runs its body: the body is checked,
  the state after the loop is the one before it (PHPStan's, for an array not iterable at least
  once), and `P2409` says so.
- `try`: catch blocks see the union of the environments at every statement of the body (any
  statement may throw); `finally` sees the union of all of them.
- Closures and arrow functions start from a fresh environment with their parameters, plus `use`
  variables (by-value copies, typed as at the capture point) — arrow functions capture the
  enclosing environment read-only by value.
- `static` locals start as their initialiser's type unioned with their declared docblock type.
- Variables assigned in `isset`-guarded expressions, `??=`, `list()`/`[...]` destructuring,
  `foreach`, `catch`, `global` (rejected, §7) and by-reference parameters are all definitions.

### 3.6 Inference

Bidirectional: `typeOf(expr, expected)`. The expected type comes from the assignment target's
declared type, a parameter type, a return type, an array literal's expected element type, or a
property's type. It is used to:

- give closure and arrow-function parameters their types from an expected `callable(...)` /
  `Closure(...)` type (`array_map(fn ($u) => $u->name, $users)` — the closure is typed *after* the
  other arguments, so `@template` inference from `$users` runs first);
- pick literal vs widened types for array literals (`['a' => 1]` is a shape unless the expected
  type is `array<string, int>`);
- infer docblock `@template` arguments on calls (unify argument types with parameter types, then
  the expected type with the return type), per `generics.md` §3.4.

Declared types win over inferred ones at assignment: a property or parameter keeps its declared
type after assignment, narrowed by the assigned value's type only until the next invalidation.
Local variables with no declaration are typed by their assignments (union over the flow). An
assignment to a local with a `@var` docblock on the statement uses the docblock type.

## 4. The program model

### 4.1 Declarations

`program.Program` owns every declaration ever loaded, keyed by lower-cased fully-qualified name:

| Decl | Fields (summary) |
|---|---|
| `Class` | kind, flags (abstract/final/readonly), parent, interfaces, traits (+ adaptations), type params (from `@template` in M2, syntax in M3), constants, properties (incl. hooks, asymmetric visibility, promoted), methods, enum cases + backing type, attributes, file + span, doc |
| `Function` | params, return type, by-ref, type params, attributes, `never`-ness, file + span |
| `Constant` | type, value if literal |
| `Param` | name, type, default (type + literal), by-ref, variadic, promoted, attributes |
| `Method`/`Property` | as above + visibility, static, abstract, final, readonly, declaring class, `@phpstan-*` overrides |

A declaration's **effective type** is: the docblock type when it is a subtype of the native type
(or the native type is absent); otherwise the native type plus P4 "docblock disagrees with
signature". `@phpstan-param` / `@phpstan-return` / `@phpstan-var` win over `@param` etc.; `@psalm-*`
are accepted as aliases. `@template` without a bound is `mixed`.

*2026-11-26: the docblock type and the native type are combined as PHPStan combines them
(`TypehintHelper::decideType`), for a parameter, a return type, a property, a promoted
constructor parameter and a constant. The docblock type is the type where it refines the native
one, and each member of a native union that shares no value with it is added back:
`@param list<string>` on `?array $xs` is `list<string>|null`, and `@param positive-int` on
`int|string $n` is `int<1, max>|string`. Until then the docblock stood alone, so a `null` the
declaration admits was refused (`return null`, a property's `null` default) and a use that
forgets the `null` passed (`count($xs)`). "Shares no value" is PHPStan's answer, member by
member of the docblock's type: two classes neither of which extends the other, neither being
an interface, share none (a class has one parent), so `@param Foo` on `Foo|Bar` keeps `Bar`; an
interface, which a subclass may implement, is not added back. Where the native type admits no
`null`, the docblock's `null` is left out and reported (`P4002`); a parameter whose default is
`null` is nullable first, as PHP reads `array $xs = null`. PHP's own declarations keep their
docblocks as written: the stubs and the overlay stand for PHPStan's function map, whose types
are whole. One branch of PHPStan's rule is not followed: an array docblock without a key on a
native `iterable` stays an array, where PHPStan reads an iterable of its values. That is
stricter (a `Traversable` passed for it is refused), and waits for an `iterable` narrowed by
`instanceof \Traversable` to leave the array PHPStan's leaves.*

### 4.2 Loaders

A `Loader` maps a fully-qualified name to a parsed declaration:

1. **Project**: the checked set, parsed in Phaenon mode.
2. **Composer**: `vendor/composer/autoload_psr4.php`, `autoload_classmap.php`, `autoload_files.php`
   (function and constant files) and `autoload_namespaces.php` (PSR-0), evaluated by walking their
   AST (string literals, `$vendorDir . '/…'`, `$baseDir`). The project's own PSR-4 roots are
   there too, which is how a `.php` file beside a `.phn` one is found. Looked-up `.php` files are
   parsed in PHP mode, `.phn` sources in Phaenon mode; a file is parsed once however many classes
   it declares. Composer's maps are found by walking up from the first checked path to the nearest
   `vendor/composer/`. The entries of `autoload_files.php` are read before the checked set
   (2026-11-17): one under an output directory of the project is read from its source, the `.phn`
   or the copied `.php`, as a class's file is, and one the run checks itself is left to it, so
   that a function a `"files"` entry loads from `.src/functions.php` is declared once and not
   again from its own output (`P2511` until then, at every build after the first).
3. **Stubs**: php-src `*.stub.php`, embedded. Quirks handled: `#if … #endif` lines lex as comments,
   so duplicate declarations appear — the first wins; `UNKNOWN` defaults mean "optional, no
   literal"; `@alias` copies the target's signature; `@tentative-return-type` and the other
   generator tags are ignored; the few `@param`/`@return` docblocks are honoured.

The stub set is overridden by a **signature overlay** (`stdlib/overlay/*.php`, Phaenon-maintained)
that adds the types PHP cannot express: `array_map` returning `list<R>` for a list, `array_filter`
keeping keys, `count` returning `int<0, max>`, `array_keys` → `list<K>`, `in_array`/`array_key_exists`
as predicates, `sprintf` → `string`, `preg_match` by-ref `$matches` shapes… The overlay is a plain
PHP file with docblocks; it is the M4 stdlib's ancestor.

### 4.3 Name resolution

PHP's rules, exactly: `namespace` scope, `use` / `use function` / `use const` with aliases and
group use, fully-qualified `\Foo`, relative `namespace\Foo`; unqualified **function and constant**
names fall back to the global namespace at runtime, so the checker resolves them to whichever
exists (namespaced first) and reports P2 when both exist with different signatures. Reserved
type names (`int`, `string`, … `mixed`, `never`, `iterable`, `self`, `static`, `parent`, `null`,
`false`, `true`) never resolve to classes. Case-insensitive for classes, functions and keywords;
case-sensitive for constants, properties and variables.

*2026-11-15 (roadmap D30):* the keywords meant here are PHP's. Phaenon's own words are written
in lower case: in a type position `map` and `bytes` are Phaenon's types, and `Map` or `Bytes` a
class name resolved as any other; a word that only Phaenon has in its place (`throws`, `type`,
`of`, `class<T>`, …) is read in any case there, and in another than lower case it is `P1006`.

### 4.4 Hierarchy

Built lazily per class, with cycle detection (P2 "circular inheritance"): the method table is the
class's own methods, then trait methods after adaptations (`insteadof`, `as`), then the parent's
table, then interface methods (abstract). Property and constant tables likewise. Signature
compatibility with the overridden member (parameter contravariance, return covariance, visibility,
static-ness, readonly) is checked for **checked** classes only — PHP fatals at runtime on the
same conditions, so the checker reports them as errors.

*2026-11-13: which declarations a method is compared with, and how Phaenon's types are held where
they say more than PHP's, are in §9 ("An override is held to every declaration it overrides").*

## 5. Checks

Every check has a stable code. Families: `P1` syntax and removed constructs, `P2` types and flow,
`P3` erasure/generics (M3), `P4` interop (vendor, docblocks). Numbers are allocated in the
implementation and listed in `checker-codes.md` (generated from the source, one line per code
with its message template). The M2 set, by area:

**Names** — undefined class / interface / trait / enum, function, constant, class constant,
property, static property, method, static method; `parent` without a parent; `self`/`static`
outside a class; unknown named argument; duplicate `use`; unused `use` (warning).

**Calls** — too few / too many arguments; argument type not acceptable; named argument after
unpacking; a named argument or placeholder for a parameter an argument or placeholder before it
fills (PHP's "Named parameter $x overwrites previous argument", `P2010` as for an unknown name,
`php-versions.md` §9); variadic/by-ref mismatches; call on `mixed`/`null`/non-object; calling a non-static
method statically and vice versa; instantiating an abstract class, interface, or enum; calling a
private/protected member from outside; `new` with wrong constructor arguments; invoking a
non-callable; first-class callable on an unknown function.

**Assignments and types** — assigned value not acceptable by the property/parameter/return
type; `void` function result used; missing `return` in a non-void function (flow-checked);
`return` with value in `void`; `never` function that returns; readonly property written outside
its declaring scope or twice; write to a `private(set)`/`protected(set)` property from outside;
property type and `@var` disagree; promoted property redeclared; uninitialised typed property
read before assignment in a constructor; `static` property access through an instance.

**Expressions** — binary operator on incompatible operands (`array + int`, `string * string`),
`.` on arrays/objects without `__toString`, offset access on non-arrays, `foreach` over a
non-iterable, `match` with no matching arm when the subject type is exhausted (error) or
non-exhaustive on an enum (warning, as PHPStan), comparison `===` between types with no overlap
(always false), `instanceof` always true/false, dead `?->` (left never null, or a property fetch
that `??`, `isset()` or `empty()` reads, which forgive the null themselves: `P2307` for both,
PHPStan's `nullsafe.neverNull`), `??` with a
left side that can't be null, `isset` on a never-null expression, casts that PHP rejects
(`(int) object`), `clone` of a non-object, string offset on non-string, `yield` outside a
generator-typed function, `$this` in a static context.

**Flow** — variable possibly undefined; variable certainly undefined; unreachable statement after
`return`/`throw`/`never` call (warning); always-true / always-false condition (warning);
catch block ordering (a wider exception first makes a later catch dead, warning); `foreach`
over an array that holds nothing (warning).

**Classes** — missing abstract method implementation in a concrete class; interface method
signature mismatch; override incompatible (LSP); a property redeclared against its parent's
static-ness, readonly-ness, visibility or native type (PHP's class-link rules, the first broken
reported in PHP's order); `#[\Override]` on a method, a property or a
constant that overrides nothing; missing `#[\Override]` is **not** reported (Tequila's cs-fixer
owns that); abstract method in a non-abstract class; final method overridden; trait conflict
without `insteadof`; enum with properties; enum case value type mismatch; interface
constants/properties rules; constructor promotion in an abstract constructor; readonly class with
static/untyped properties; property hooks: `get` returning the wrong type, `set` parameter
type, virtual property without backing used by reference.

**Removed from PHP (P1, §7)** — reported for checked files in Phaenon mode only.

**Interop (P4)** — docblock type unparsable (the native type is used); docblock type not a subtype
of the native type; `@template` referenced but undeclared; unknown class in a vendor docblock
(the type becomes `mixed` with a warning once per class); Composer autoload maps missing (then
only stubs are known — warning).

Severity: errors stop `phn build`; warnings do not. `phn check --strict` promotes warnings.

## 6. Diagnostics format

```
src/ObjectMapper.php:41:24: error P2104: argument 1 of Tequila\Reflection\ReflectorInterface::reflect() expects class-string<ClassType>, string given
    40 |         if (is_string($target)) {
    41 |             $target = $this->reflector->reflect($targetClassName)->newInstanceWithoutConstructor();
       |                                                ^^^^^^^^^^^^^^^^
```

Positions are 1-based line and column (bytes; the LSP layer converts to UTF-16 later). `phn check
--json` emits one object per diagnostic (`file`, `line`, `col`, `endLine`, `endCol`, `severity`,
`code`, `message`, and last `kind`, why the finding is reported: `"language"`, `"parity"` or
`"extra"`, §9). Messages name types in PHPStan vocabulary and members as `Class::member()`; they
never mention internal node names.

## 7. Removed constructs (P1)

Per `language-overview.md` §3, in Phaenon mode the checker rejects: `global`, `goto`/labels,
`eval`, `extract`/`compact`, `$$var`, `${expr}` in strings, alternative control syntax, `var`,
`(integer)`/`(boolean)`/`(double)`/`(real)`/`(binary)` casts and `(unset)`, `list()`,
`<?php`/`?>`/inline HTML (the parser already refuses these). Each P1 carries a fix-it.
*`include`/`require` inside functions stood in this list until 2026-11-17 and was never refused;
they stay (roadmap D32).* The **parser** keeps accepting them so the php-src
conformance corpus still parses; the checker is where "Phaenon mode" bites.

## 8. Testing

1. **Golden corpus** `internal/checker/testdata/*.phn` — one file per feature; expected
   diagnostics as trailing comments on the offending line: `// want P2104` (optionally with a
   message substring). A test runs every file and demands an exact match of the (line, code,
   kind) sets, the kind being whether the finding is an extra check, which its line marks after
   the code (`// want P2301 extra`, `// want P2103 extra "substring"`). It runs each file a
   second time with extra checks off, where the marked findings must be gone and every other
   one must stay, word for word and in its place.
   Vendor fixtures live under `testdata/vendor/` with a hand-written `autoload_psr4.php`.
2. **Type printing / subtyping tables** in `internal/types` — unit tests over pairs.
3. **Docblock grammar** — a corpus of PHPStan type strings → canonical printing, plus error cases.
4. **Stub loading** — every embedded stub parses; a few hundred well-known signatures are asserted
   (`strlen`, `array_map`, `ReflectionClass::newInstance`).
5. **PHPStan parity** (opt-in, `PHAENON_PHPSTAN=/path/to/phpstan`): for each golden file,
   compile it, run `phpstan analyse --level max --error-format json` on the output, its lines
   read through the line map, and assert that PHPStan's (line) set is covered by ours. *Until
   2026-11-19 a file of plain PHP was written as `.php` and read as it stood; a parity finding
   is one the output draws (roadmap D33), and the output is not the source read as PHP where the
   emitter rewrites plain PHP, as it does an overriding method's native types (generics.md
   §4.3).* Not the other way round: the checker may be stricter. Where PHPStan finds something
   we do not, the test fails and the case is either fixed or allowlisted with a reason. Since
   roadmap D33 the other direction is held too: a finding the corpus expects on a line PHPStan
   does not flag is a language rule (its code says so), or an extra check, which the corpus
   marks on its line (`// want P2301 extra`), or one of the findings the run's own table names,
   by file, code and line, with the reason it stands unmarked: an extra check by what it says,
   which the place that reports it cannot prove to be one (§9, §10), what PHP itself refuses,
   something of the source that the emitter rewrites, an artifact of PHPStan's line or version,
   a false finding waiting for its fix. Any other fails the run, and so do an entry of the table
   whose line has no such finding, and a line whose findings are all marked extra that PHPStan
   reports as well. Where PHPStan reports such a line only under an identifier the allow-list
   has, the line is named in a table of its own with that identifier, and one that is not named
   fails the run. That PHP refuses a line is not taken on the entry's word: the run loads the
   compiled file under php, again without each declaration php stopped at, and php has to refuse
   that file for that line, or throw there when code the table names is run. A line PHPStan
   reports only under an identifier the allow-list names for the file, or for that line of it,
   is PHPStan's in this direction. The files with syntax only Phaenon has, which the run
   otherwise leaves to the emitter's goldens, are compiled and held to the last rule where they
   carry marks. The second check of the corpus, with extra checks off, is item 1's.
6. **Dogfood**: `phn check` on `tequila/reflection` (`.phn`) and `tequila/object-mapper`
   (migrated on a branch) must report nothing; then a set of planted bugs must be caught.

## 9. Decisions made while building M2

Each of these came out of a disagreement with PHPStan on real code; the parity harness (§8.5)
turned it into a test.

- **Templates are per call.** A callee's type parameters get fresh identities at every call
  site, so the `T` of `first<T>()` is never confused with the `T` of the method calling it.
- **Foreign templates are inferred.** A type parameter that belongs to neither the callee nor
  the current scope — a constructor's `@template` kept on a promoted property, an interface's
  parameter on an unparameterised receiver — is inferred at the call, as PHPStan does. The
  promoted property keeps the constructor's templates rather than their bounds for that reason.
- **Generic first-class callables stay generic.** `array_map(self::make(...), $items)` resolves
  `make`'s templates from the array's element type, then the map's result from `make`'s return.
- **Conditional return types** (`$x is class-string<C> ? C : object`) are evaluated at the call
  site in M2 already; the design deferred them to M3, Symfony's container made them necessary.
- **Docblocks are inherited** by a method without its own from the method it overrides.
- **Property narrowings survive calls.** `$this->x` stays non-null across `$this->log()`; only
  an assignment to the path or a prefix of it invalidates. Sound it is not; PHPStan does the
  same and every codebase relies on it.
- **`switch` does not narrow scalars** (it compares loosely); enum cases and `null` do.
- **A bare `Closure` or `callable` is accepted for any signature.** The mismatch, if any, is
  reported at the call.
- **`class-string` is `class-string<object>`.**
- **One mistake, one diagnostic.** An expression already reported (undefined variable, unknown
  function) has the error type, which is accepted everywhere.
- **`@phpstan-ignore` is honoured** (next line, or the same line when trailing), so a migrated
  project keeps its existing suppressions: it silences every finding of its line whatever
  identifiers it names, and is never reported, since no table maps PHPStan's identifiers to
  Phaenon's codes. `@phaenon-ignore` is the native spelling, and it **names the codes it
  silences** (since 0.8.0): `@phaenon-ignore P2103, P2202 (reason)` silences those codes on
  its line, or on the next when it stands alone, and no other; the codes run to the first
  word that is none. `@phaenon-ignore-line` and `@phaenon-ignore-next-line` silence every
  finding of the line. A native comment that silences nothing is the warning `P4015`, as
  PHPStan reports its own (`ignore.unmatchedIdentifier`, `ignore.unmatchedLine`): once for
  each named code that is not reported on the line, once for a whole-line form on a line
  without findings, once for a comment that names no code. A comment is held only to the
  codes the run reports: `phn build`, which reports no deprecations, does not judge a comment
  for one, nor the whole-line forms; `phn check` judges every comment of a checked file.
  The extra checks a run leaves out are the exception: they are found in both modes and left
  out when the check ends, so a comment is held to them with the switch off too (below,
  *What off promises*).
  Nothing silences `P4015` itself, or a stale suppression could hide behind another. Nor does
  any comment silence Phaenon's syntax, `P1000` to `P1007` (since 0.8.0): a comment accepts a
  finding about what code does, and does not make other text Phaenon. Silenced, such a finding
  let the build fail on the file all the same with a less clear message, or write the text as
  it stood, `(integer)` or a construct the target cannot run. A native comment that names one
  of these codes is `P4015`; PHP's deprecations (`P1101`) stay silenceable, since the code
  runs. A tag counts where it starts the comment's text or follows a space or the comment's
  marks. Until 0.8.0 either spelling silenced its whole line and nothing reported a stale one.
  **Nor does any comment silence a finding about code PHP refuses as compiled** (2026-11-26):
  a compile error, or a fatal error when the file is loaded and its classes are declared or
  linked. Silenced, a method narrower than the one it overrides (`P2502`) was written into a
  class php refuses to link, and the compiled file did not run at all. The mark is made
  finding by finding, and only where the checker knows for certain that PHP refuses the code:
  a silenced finding about code php runs costs nothing, while a mark on one fails a build
  that loads. So a finding is compared as the compiled file writes both sides, a type
  parameter erased to its bound: `P2502` of a native signature is marked and that of a
  docblock alone is not, `P2204` under a native `void` and not under `@return void`. A rule
  PHP checks when it links a class is marked only for a class php links whenever it loads the
  file: one declared at the top of its file with nothing but declarations before it, whose
  parents, interfaces and traits are all known as the target's PHP declares them. A class
  after another top-level statement, one declared under a condition, an anonymous class and
  one with an ancestor the checker does not know are left to php, and their findings stay
  silenceable. An erased type parameter used as a value (`P3003`) is silenced by no comment
  either: `new T()`, `T::class` and `instanceof T` compile to PHP that never does what the
  source says. A native comment that names the code of such a finding on its line is `P4015`
  and says which of the two it is; `@phpstan-ignore` and the whole-line forms go on silencing
  the line's other findings. Every mark of the checker corpus is held to php, which must
  refuse the compiled code for the reason the code names (`TestRefusedByPHP`).
  **Nor a finding about an override the compiled file writes with another type than the
  source** (2026-11-26). Where the native type an override writes does not fit the method it
  overrides, the override-erasure rule (`generics.md` §4.3) compiles the type that fits, and
  `P2502` is all that says so: the body is checked against the type the source writes, which
  the compiled method does not have. Silenced, `(): iterable` over `(): array` compiled to
  `(): array`, a compile error in PHP under a body that yields, from a build that reported
  nothing; `(string $x)` over `(int $x)` compiled to `(int|string $x)`, whose body is handed
  an int; `(): float` under `Bounded<int>` compiled to `(): int|string`, which no float
  leaves. This is the second way code compiles to PHP doing something else than it reads,
  and its `P4015` is worded as `P3003`'s. The mark is on the slot the rule rewrote, in a
  static method and in a class declared when its code runs as anywhere else, since the
  emitter rewrites those too. What compiles as written stays a comment's to accept: a type
  that a docblock or Phaenon's syntax alone narrows, and a native type the erased
  declaration admits though its type argument does not (`get(): string` under `Box<int>`,
  whose compiled `get(): mixed` it fits).
  **Nor a finding about a line that throws whenever it runs** (2026-11-27; decided, and not
  built: §10). PHP compiles and loads such a file, so neither reason above holds. The reason
  is the checker's own: Phaenon is stricter than PHP by design, and a comment accepts what
  code does, which here is nothing but the throw, and a `throw` says that without a
  finding. That PHP runs the file up to the line is no reason to write it. The mark is made
  case by case, where all three hold:
  - *The line throws on every run that reaches it*, an `Error` of PHP's. A notice or a
    warning after which the code goes on is no throw.
  - *That is certain from the syntax and the declarations alone*, never from a type the
    checker inferred or a docblock states, which may be wrong where the code is right.
  - *The declaration is PHP's or the project's own.* A vendor package's is that of the
    version installed, and a library that supports two versions of a dependency rightly
    writes a call that only the other one runs.

  The first members, each as php answers it:
  - a constant that refers to itself, directly or through others (`P2016`);
  - a named argument that overwrites the argument before it, and a name no parameter has
    where the callee takes no variadic arguments (`P2010`);
  - a by-reference argument PHP refuses: a literal, a constant, an operator's result, an
    assignment, a cast, a `match`, a `clone` (`P2112`);
  - a piped value passed by reference (`P2114`).

  Not marked, and a comment's to accept as before: a call's result or a `new` passed by
  reference (`P2112` too), which PHP passes with a notice, as in `end(explode('.', $name))`;
  and each of the above where the callee is declared in a vendor package.

  Most findings about types say that a line throws when it runs, a `TypeError` under
  `strict_types`, and they stay silenceable: they rest on types, and a test that hands a
  wrong value to see it refused is valid code. So this is a list kept by judgment, and a
  member is added with the reason why no valid program writes it. Too few arguments to a
  function the checker knows is such a candidate, not taken yet.

  **The mark is an extra check** (below, *Extra checks are a kind of finding*). The finding
  is a parity finding and is reported in both modes. With `"extra-checks": false` a comment
  silences it as it silences PHPStan's finding of the same line. That is also the way out
  should the checker be wrong about a line: a false finding that nothing silences would
  stop a build with nothing to do about it. For the same reason a mark waits for the
  finding under it to be right: `$xs |> array_multisort(...)` was reported as `P2114` when
  this was decided, though PHP runs it.

  Every mark of the checker corpus is held to php by running the line, which must throw the
  `Error` the message names, as `TestRefusedByPHP` holds the others to php by loading the
  file. A native comment that names the code of such a finding on its line is `P4015`, in
  a third wording.
- **The overlay patches, it does not redeclare.** An overlay class merges into the stub or
  vendor class of the same name: its docblocks and the methods it lists win, the rest stays.
  That is how `ReflectionClass<T>` and PHPUnit's narrowing assertions are described.
- **Missing declared types are warnings** (`P2516`) until M4's collections make the
  replacement for untyped arrays available.
- **The rule set is Phaenon's own list, not a PHPStan level** (2026-10-29). The checks of §5
  are the specification; PHPStan is the oracle for what each one means on PHP code, not for
  which ones exist. The parity harness (§8) keeps running PHPStan at level max on the emitted
  goldens as a quality bar for generated code — cheap, because level 10 adds "no implicit
  `mixed`", which Phaenon forbids by language rule anyway. The reference profile for what
  Phaenon deliberately lacks is Tequila's: PHPStan 2.x, level 8 in most repositories, level 10 in
  the rest, `treatPhpDocTypesAsCertain: false` everywhere, no `phpstan-strict-rules`. Refinement types
  (`non-empty-string`, `positive-int`, `int<0, max>`, …) are inferred and narrowed —
  `$s !== ''` gives `non-empty-string` — but never required in source, since they cannot be
  written as native types (`generics.md` §11.2): where a declared `string` flows into a vendor
  `non-empty-string` parameter the finding stays, as in PHPStan, and the fix is a guard, not an
  annotation. Development must stay plausible for a person without an assistant; a rule that
  turns typing into a minefield is not adopted because PHPStan has it.
- **Docblock types are not certain** (2026-10-29, `tequila/mongodb-odm`). A docblock, an
  inherited generic or a `@var` tag refines what PHP declares; the refined type drives inference
  and narrowing, the PHP type is what the runtime guarantees. A diagnostic that calls a check
  impossible — an `instanceof` always true, a `=== null` always false, an `is` that could never
  hold (until D26) — requires both to agree. `normalize(object $value)` in a subclass of a
  generic normaliser is typed `UnitEnum`, and its `if (!$value instanceof UnitEnum) throw` is
  not dead code, since erasure lets any object in. This is PHPStan's
  `treatPhpDocTypesAsCertain: false`, Tequila's setting everywhere; the parity harness runs
  PHPStan with it. The type flow still uses the refined type: a ternary whose condition the
  refined types decide takes one branch, as in PHPStan.
  *Since 2026-11-27* that last sentence holds for a type test alone,
  `$x instanceof Foo ? 1 : 2` under `@param Foo $x`. A ternary on a test of truthiness has the
  types of both branches, as one on a comparison had, since the branch the refined type would
  rule out stays reachable (below); PHPStan's type is the one branch there.
  - *What PHP guarantees a call of its own function returns* (2026-11-27; `P2305`, `P2402`) is
    its declared type, unerased, and the range PHPStan's function map gives it. The checker
    took the type it inferred for such a call as certain whenever the function's declared and
    documented return types agreed, which made certain every result its own reading sharpens
    from the arguments: `max()` and `min()`, `abs()` of an int, a folded `intdiv()`. So
    `$n = max(1, $m); if ($n <= 0)` was "always false", and the body after it unreachable,
    though PHP declares `max()` to return `mixed` and PHPStan decides a comparison by the
    native types alone. A declared `true` or `false` stays one: `usort(…) === false`,
    `file_put_contents(…) === true` and `fgets(…) === true` are reported always false, as
    PHPStan reports them. PHPStan's function map is native to it, and where the overlay
    documents the declared `int` as a range or the declared `string` as a `class-string`, the
    map's, that is guaranteed too: `count()` and `strlen()` are `int<0, max>`, and
    `count($xs) < 0` is reported always false where it passed before; `abs()` is documented
    `int<0, max>|float` and `get_class()` a `class-string` in the overlay, as the map has
    them. Other refinements of the overlay, a list, `bytes`, a condition on the arguments,
    stay the checker's reading, and a function's `@return` range stays a docblock's, which
    decides nothing. A first-class callable or a partial application of the function is the
    `Closure` it is. Still more lenient than PHPStan: the map's ranges and refinements that
    the overlay does not document decide nothing, as before, those of `ord()`, `time()`,
    `strpos()` and the like, and `strtoupper()`'s `uppercase-string`; `mb_strlen()`'s
    `int<0, max>` is documented since 2026-12-05 ("PHP's own functions keep what their
    argument's type says", below). The corpus file is `comparison-of-inferred-range.phn`.
  - *A test of truthiness asks for the type PHP guarantees* (2026-11-27; `P2402`), as a
    comparison did. Under `@param int<1, max> $a` over `int $a`, `$a ? 1 : 2` and `if ($a)`
    were "always true", and so was `if ($xs)` under a documented non-empty list or shape;
    PHPStan decides the test by the native type, which leaves both open, since a PHP caller
    may pass 0 or `[]`. The rule holds wherever the test stands, an `if`, a ternary, `!`, an
    operand of `&&` or `||`, `?:`, a loop's condition, and of a parameter, a property or a
    method's result. An object, a literal array, a value assigned from a literal and an int
    a native comparison narrowed decide it as before. The last condition of an `if`/`elseif`
    chain, an `elseif` with no `else` or one that only throws, is not reported always true,
    as PHPStan does not report it; the code after the chain is still unreachable where the
    chain always returns.
  - *A test narrows the type PHP guarantees* (2026-11-27), as PHPStan narrows the native type,
    beside the type the flow holds. A comparison, a test of truthiness and `in_array()` over
    a list of values narrow it by the bound and the values as typed: under
    `@param int<0, max> $a` over `int $a`, `$a > 0` makes PHP's `int` an `int<1, max>`, and
    `if ($a)` after it stays reported, as PHPStan reports it; under `@param positive-int $a`,
    the outer test of `if ($a) { if ($a) … }` stays open and the inner one is reported. A
    property and an offset a docblock refines are narrowed the same way: after
    `if (!$this->ids) { return; }` with `@var non-empty-list<int>` over `array`,
    `if ($this->ids)` is reported. The narrowed PHP type is kept as a member of the path, so
    that a call that may change the object forgets it with the path; what a write and a
    join make of it is below.

    Every other test that changes what is known of a value's truthiness narrows PHP's type
    by the type it specifies: `isset()` and `empty()`, `if ($x = …)`, a comparison with `[]`
    loose or strict on either side, `count()` compared with `===` or ordered,
    `array_key_exists()`, `is_a()`, `gettype()` and `== null`. `count()` and
    `array_key_exists()` make a PHP type that is `mixed` what they leave of the documented
    type, as PHPStan computes the type they specify from it: a `list<int>` an inline `@var`
    declares is a `non-empty-list<int>` where `count()` is above 0, while a value documented
    as `mixed` stays `mixed`, `count($m) === 0` leaving it an empty array or a `Countable`,
    which is truthy. A value loosely unlike the empty array is found truthy only where every
    member of its types is an array, as PHPStan decides: `0`, `0.0`, `''` and `'0'` are
    unlike `[]` as well. A strict comparison with a value the documented type cannot hold
    takes nothing from PHP's type where it fails, `$a !== 0` of a documented `int<1, max>`,
    as PHPStan specifies nothing there; and `== null` of a value of a type parameter takes
    the falsy values from PHP's type where it does not hold, not the truthy ones where it
    holds, as PHPStan does. A verdict PHP's type decides names that type: after `$a !== []`
    on a documented `list<int>` the message says `non-empty-array`.

    `isset()` and `!empty()` of an offset narrow PHP's type of the variable or the static
    property holding it, unless its type is plain `mixed` or a type parameter without a
    bound, as PHPStan's `isset()` does: the holder is an array that has the key, an unsealed
    shape with that entry, as PHPStan's `hasOffset()` has it, so that an `unset()` of
    another key leaves it non-empty and one of that key may empty it. A PHP type that is
    `mixed` becomes an array with the key or an `ArrayAccess`, which is truthy, for a key
    that is no number; where the key may be a number the value may also be a string, `'0'`
    among them, and nothing is decided. An instance's property or an offset that holds the
    offset tested is left as it was, as PHPStan 2.3 leaves its native type. An ordering
    against an int takes
    from PHP's type of a variable a docblock refines, beside the ints out of range, the
    `null`, `false`, `true` and `0.0` that PHP's comparison with that int rules out, as
    PHPStan's does: `$a > 0` leaves a `bool` `true` and a `?int` an `int<1, max>`, and
    `$a >= 0` takes none of them. And a callable-string is never falsy, no function being
    named `''` or `'0'`: `is_string($c)` of a `?callable` decides `$c ? 1 : 2` after it.
  - *What a test of truthiness found is kept* (2026-11-27). A variable an inline
    `@var` declares holds what the tag says and nothing PHP guarantees, as PHPStan's native
    type of it is `mixed`: after `/** @var list<string> $errors */ $errors = [];`,
    `if ($errors)` is open. PHPStan narrows that `mixed` by the test, to `mixed~falsy`, and so
    decides the same test again; no type of the lattice spells that, nor a string that is
    not `'0'`. What a test of truthiness found of a variable or a path, truthy or falsy, is
    kept instead, beside PHP's type of it, through what PHPStan's narrowed native type goes
    through, a join, a loop or a write (below); a truthy one only where PHPStan's narrowed
    native type is truthy, not of a float or an iterable, from which it takes neither `0.0`
    nor the empty array. `if ($errors) { if ($errors) … }` and, under `@var non-empty-string`
    over `string`, `if ($this->name) { if ($this->name) … }` decide the inner test, as
    PHPStan decides it. So a test of truthiness repeated on an unchanged string or `mixed`
    value is reported now: `if ($s) { echo $s ? 1 : 2; }` is `P2402`.

    Where ways meet, a verdict stays where every way in holds the same one, whether a test
    found it there or PHP's type of the value written there decides it: after
    `if (!$xs) { $xs = ['a']; }`, `if ($xs)` is always true, as PHPStan's `mixed~falsy` joined
    with `array{'a'}` is truthy. A way that wrote a value PHP does not certify, or never
    tested the variable, leaves the test open. A loop's fixed point compares PHP's type of
    each variable and what a test found of it, as it compares their types, and what a
    `finally` block wrote or found holds after the `try`. Nothing is kept of a variable a
    closure holds by reference, and no verdict is given of a value on a way that cannot
    run.
  - *A write gives PHP's type as PHPStan's native type has it* (2026-11-27). An assignment
    gives a variable, a property, a static one however it is spelled, and an offset with a
    PHP type of its own the PHP type of the value written: `self::$map = []` makes it empty,
    `$this->queue[] = 1` non-empty, and the lazy initialisation
    `if (!self::$names) { self::$names = load(); if (!self::$names) … }` decides nothing, as
    no value does that a docblock alone calls non-empty. A step and a compound assignment
    give the result computed on PHP's types of the operands, member by member:
    `self::$count++` after `!self::$count` is 1, and `''` or `'0'` joined to `'x'` is
    `'x'|'0x'`. `??=` leaves as it was a value that is not null to PHP, or that a test found
    truthy. An offset written or appended makes an array, a `null` or a `false` holding it a
    non-empty array to PHP, and leaves a variable's `mixed` as it was unless a test found it
    falsy. A destructuring gives a path the PHP type of its element, and `unset()` takes
    the entry from PHP's type of the array it was in. A `foreach` by reference over a
    property or an offset forgets what a test found of it. A write into a value of a type
    parameter that a test narrowed to an array leaves the array, no longer `T` ("A narrowed
    type parameter is the parameter still", below): the false `P2302` on such a write is
    gone, and a `return` of the value where `T` is wanted is `P2202` with the line of the
    write, as PHPStan reports it.

    One of PHP's own array functions leaves in a by-reference argument what it leaves of
    the argument's PHP type, computed as what it leaves of the refined one ("What PHP's own
    functions write", below): a sort keeps a non-empty array non-empty, so that
    `if (self::$names) { sort(self::$names); if (self::$names) … }` decides the inner test;
    `array_push()` and `array_unshift()` make the array non-empty and with no value write
    nothing; `array_walk()` keeps an empty array empty. Where PHP's type is the `mixed` of
    an inline `@var`, the verdict is kept only through a sort that keeps the keys, as
    PHPStan has it: `asort($xs)` between two tests leaves the second decided, `sort($xs)`
    does not. `settype()` keeps a verdict where PHP's cast keeps it for every value PHP's
    type of the argument may hold, by a table taken from `php` over the edge values: a
    truthy int made a string is a truthy string, while a string made an int decides
    nothing, `'abc'` being 0.
  - *What PHP guarantees of a value holds where it is passed on* (2026-11-29; `P2402`,
    `P2305`). PHPStan computes the native type of an expression from the native types of its
    parts, and the checker took as certain a value it did not follow PHP's type through.
    Since 2026-11-27 a ternary, a short ternary or a `match` a branch of which is a value a
    docblock refines, an array literal that spreads one and an offset read have a PHP type
    of their own, their branches', an array, the entry's: `$ys = $c ? $xs : $xs; if ($ys)`
    and `[...$xs]` of a documented non-empty list had been "always true", which PHPStan,
    whose native type of them is an array, passes. Every other expression that carries a
    value on now has one too. Until then, under `@param positive-int $p` over `int $p`, a
    test of `$x > 0` was "always true" after `if (($x = $p) > 0)`, of `$a[0]` after
    `$a = [$p, 2]`, of `$p` in a closure that uses it, of `$f()` with `$f = fn (): int => $p`,
    and after `[$w, $h] = $img->size()` of a method documented
    `@return array{positive-int, positive-int}` and declared `array`; PHPStan reports none.
    - An array literal with an element a docblock refines is its own shape with what PHP
      guarantees of that element, under the keys its type has, a class constant, `true` or
      a numeric string among them, and an array of what PHP guarantees of its elements
      where its type is one or a key is refined. A literal with nothing refined is as
      certain as its type: `[self::TOTAL => count($items)]` decides what it decided.
    - An assignment used as a value is the value assigned.
    - The variables a destructuring binds, with `list()`, a nested pattern and a `foreach`'s
      pattern, are each the entry of what PHP guarantees of the value, and `mixed` where
      PHP's type gives none.
    - A variable a closure captures by value keeps its PHP type, with what a test found of
      it where the closure is created.
    - The call of a closure or an arrow function is what PHP guarantees of the values it
      returns, within the type it declares, and a test of the variable holding the closure
      keeps that.
    - `??` is the left side without `null`, or the right.
    - A function or a method with no PHP return type guarantees nothing, whatever its
      docblock says.

    A value of parts PHP guarantees, `count()`, `strlen()`, literals, is certain through
    the same expressions as before, and decides the same tests.

    Three tests narrow PHP's type where they did not. An `@phpstan-assert` tag narrows PHP's
    type of a variable a docblock refines as it narrows its type, as PHPStan narrows the
    native type by what the assertion specifies: `assertPositive($a); if ($a > 0)` under
    `@param int<0, max> $a` is always true. Where an identity with the int, string, float
    or enum case that the docblock's type gives fails, nothing of PHP's type is left, as
    PHPStan has it: under `@param 7 $d` over `int $d`, `$d` is 7 to PHP after
    `if ($d === 7) {}`. Of `true`, `false` and `null` PHPStan keeps the rest of the type
    there, and so does the checker. And a `match` arm is held to what PHP guarantees of the
    subject and of the arm, and a `match` narrows PHP's type of its subject by what PHP
    guarantees of each arm: `match ($p) { 0 => … }` under `@param positive-int $p` is no
    `P2305`, an arm a docblock alone calls a `positive-int` narrows nothing, and the arm a
    docblock alone rules out is still out of the flow.

    New findings a project will meet, each one PHPStan's too: a test of a `??` whose sides
    PHP guarantees, `$v >= 0` of `$v = $tmp ?? count($xs)` with `$tmp = $c ? count($xs) : null`;
    the subject of a `match` with no `default` compared afterwards with a value no arm has,
    `=== 4` of an `int<0, 3>`; a comparison after a failed identity with the literal a
    docblock gives, `$s === 'y'` after `if ($s === 'x') {}` under `@param 'x' $s`; and a
    test after an `@phpstan-assert` tag. On a matrix of every source of a value through
    every flow against every kind of test, 287 false findings made before are gone, 19
    findings are new, each of them PHPStan's too, and but for the two differences named
    below no other line differs. The corpus file is `php-type-through-every-flow.phn`,
    plain PHP held to PHPStan as written, each way of passing a value on both ways.
  - *Where the checker still differs* (2026-11-29). One finding that the checker made before
    the rule, and that PHPStan makes, is dropped and **accepted as a known difference**
    (2026-11-29): after `/** @var list<string> $xs */ $xs = json_decode($json, true);` the
    inner test of `if ($xs) { settype($xs, 'array'); if ($xs) … }` is open. PHPStan's
    `SetTypeFunctionTypeSpecifyingExtension` casts the refined type and overwrites the
    native type with the result, which takes the `@var` type for the truth, as the checker
    did. Both reported the same way where the value may be an object, as after
    `json_decode($json)`, which is untrue of PHP: an object without properties made an
    array is `[]`. The claim is true in the form above only because `json_decode()` returns
    no object where `$associative` is true, which neither tool knows of the call's PHP
    type. A verdict is kept through `settype()` where PHP's type of the value bears it out,
    and no exception is made for that one form; the parity run's list names the line.

    Other claims of PHPStan's that PHP does not bear out are not followed either, and the
    test after each stays open: `unset($m[$k])` after `isset($m['a'])`, where PHPStan keeps
    `hasOffset('a')` though `$k` may be `'a'`; `isset($a[0])` on a `T of array|string`, where
    PHPStan takes `string&hasOffset(0)` for truthy though `isset('0'[0])` holds and `'0'` is
    falsy; a variable a closure holds by reference, tested again after the closure ran,
    which may have emptied it; and a value a docblock refines returned through a `function`
    closure, `$f = function () use ($p): int { return $p; }; if ($f() > 0)` under
    `@param positive-int $p`, where PHPStan reads the call by the return type it infers for
    the closure, the docblock's type included, though a PHP caller may pass 0, and makes no
    such claim of the value outside a closure.

    The checker's type is wider in one place, the ternary above. It is stricter, and true, in
    two. The code after an "always false" that both report is `P2401`, unreachable, where
    PHPStan says nothing more. And after a `match` with no `default` the subject is one of the
    arms' values, so that `$x === 2` after `match ($x) { 0 => …, 1 => … }` is always false,
    where PHPStan does not narrow after a `match` that leaves values unhandled: any other value
    throws `UnhandledMatchError`. And it is more lenient, as before the rule, where the lattice
    cannot write what PHPStan's native type holds. A string found truthy and joined to another,
    `$s .= 'x'`, is no longer known truthy. An array found empty and sorted is no longer known
    empty. And `$n > 0` of a `?int $n` that no docblock refines leaves `if ($n)` open. Until
    2026-12-04 a range PHP's type was narrowed to was lost as well at a step, a sum or a
    product, so that `if ($a > 0) { $a++; if ($a) … }` under `@param int<0, max> $a` was open
    where PHPStan has it always true; the range is computed now and the test reported
    ("Arithmetic on int ranges computes a range that holds every value PHP gives", below).

    Measured on the 5,832 generated cases built for the rule on narrowed type parameters,
    920 of the false findings made before are gone, 19 findings are new, each of them
    PHPStan's too, and none that PHPStan makes is lost.
  The corpus file is `truthiness-of-a-documented-type.phn`, plain PHP held to PHPStan as
  written. The six dogfood trees report what they did.
- **`@var` narrows, never widens** (2026-10-29). Above an assignment, the tag's type must be a
  subtype of what PHP declares for the value (PHPStan's `varTag.nativeType`); a literal value must
  fit the tag instead. Above any other statement, `@var T $x` retypes `$x` for what follows; above
  a `return`, an unnamed `@var T` types the returned value. A `@var` on a promoted constructor
  parameter types the parameter and the property (`phn migrate` lifts it into the declaration).
  *Since 2026-11-27 (`P2212`)* the tag is held to the value as PHPStan's `VarTagTypeRuleHelper`
  holds it, in three ways, above an assignment and above a `return` alike. Until then `null`
  and a named constant, which the parser leaves as names, were values whose PHP type the tag
  must narrow, so that `/** @var string|null $last */ $last = null;` was reported; any other
  literal, a class's constant and `new` were held to the tag accepting them, which reported
  `[]` under `@var non-empty-list<int>`, a shape literal under a tag with a key more and
  `new Base()` under a narrowing `@var Child`, and passed an enum's case under its enum and a
  class's constant `[1, 2]` under `list<int>`.
  - *An array literal, a constant fetch (`null`, `true`, `false`, a named constant) and a
    scalar written out* only have to share a value with the tag. `[]` is any array. Another
    array literal is compared entry by entry with a shape, each key of it one the tag has
    and its value one that may hold the tag's, and with any other array by its keys and its
    values together, nested arrays the same way: `[1, 'a']` passes under `list<int>`,
    `['id' => '', 'name' => 0]` does not under `array{id: int, name: string}`, nor
    `['a' => ['x' => 1]]` under `array<string, list<int>>`. A key of the tag the literal
    lacks is no difference to PHPStan, so `['a' => 1]` passes under
    `array{a: int, b: string}`.
  - *`new`, its type arguments left out, and a class's constant* are held as PHPStan's
    widening check holds them. An iterable tag over an iterable value must name a class the
    value may be, one it is, extends or implements, or an interface it may come to
    implement, and the tag's values must be ones the value's hold: a final collection that
    implements `IteratorAggregate<int, User>` passes under `@var \IteratorAggregate<int, User>`,
    the bare `@var \IteratorAggregate`, whose values are `mixed`, does not, nor
    `@var \ArrayIterator` over `new \ArrayObject()`. A constant scalar only has to share a
    value with the tag. Anything else, an enum's case among them, must be narrowed by the
    tag.
  - *Any other value* is held to its PHP type, which the tag must narrow, as before. For a
    call of one of PHP's own functions that type is the one PHP guarantees ("Docblock types
    are not certain", above), its range included, as PHPStan holds the tag: `@var int` over
    `count()` or `strlen()` and `@var int|float` over `abs()` are reported. So are the tags
    over a ternary, a short ternary or a `match` of such calls and, since 2026-11-29, over
    an assignment used as a value, which have that PHP type ("Docblock types are not
    certain", *What PHP guarantees of a value holds where it is passed on*). A range only
    the checker infers, where PHP gives the value no type of its own, a docblock's range
    among them, is no guarantee the tag is held to, nor is a single integer, as before. The
    tag is not held yet through `??`, an offset of an array literal, a destructured
    variable or the call of a closure, where PHPStan holds it.
  - *New findings a project will meet*, each as PHPStan reports it: `@var Suit` over
    `Suit::Hearts`, `@var Base` over `new Child()`, `@var float` over `0`, `@var list<int>`
    over a class's constant `[1, 2]`, and the tags over `count()`, `strlen()` and `abs()`
    above.
  The corpus file is `var-tag-over-null.phn`, plain PHP held to PHPStan in both directions; no
  difference is known.
- **Extensions come from `php`** (2026-10-29). The embedded stubs are php-src's; the classes,
  functions and constants of every other extension the local `php` has loaded — ext-mongodb,
  redis, amqp, apcu — are generated from its reflection, once per extension version, PHP version
  and generator, and cached under the user's cache directory (`program.LoadExtensions`; `PHN_PHP`
  names another binary). *Since 2026-11-15* a cached file's name also carries a hash of the
  script that writes it, so that a fix to the generator reaches every machine with nothing to
  delete by hand: a `phn` whose script differs reads none of the files an older one wrote and
  writes its own. Those older files are left in place, since a machine may run two versions of
  `phn`, which would otherwise delete each other's. `php` is the oracle for what exists.
  Reflection carries no docblocks, so a generated stub has no generics; the overlay refines what
  matters. Without a `php` on `PATH` the checker warns once (`P4007`) and knows php-src only.
- **A trait sees its users.** A method the trait body calls on `$this`, `self` or `static` and
  the trait does not declare is looked up in the classes using the trait, as PHPStan does by
  analysing a trait in each user's context. *Properties too* (2026-11-06): a property the body
  uses on `$this` and does not declare is every user's declaration, not the first one's, since
  the body runs in each. A read has the union of the users' types and narrows as in a class's
  own body; a write must suit each user's type (`P2201` names the user it does not suit), and the
  readonly and set-visibility rules apply in the user's scope, so a trait's constructor
  initialises its user's readonly property. A user without the property is `P2005` naming that
  user; a property no user declares stays `P2005` on the trait. One reading of PHPStan's is not
  taken: a comparison that one user's type alone decides (`=== null` on a property only another
  user declares nullable) is not reported as impossible, because the trait's code serves both;
  PHPStan, analysing per user, reports it in that user's context. Static properties through
  `self::` and `static::` are not looked through yet (vault `open-items`).
  *`self`, `static` and `parent` name the class using the trait* (2026-11-27; `P2107`, `P2011`).
  PHP resolves them in a trait to the class that uses it, and PHPStan reads the trait's
  members in the context of each such class. Until then `new self()` in a trait's body was
  reported as instantiating the trait and every use of `parent` as the trait having no
  parent, and a trait's method, copied into the class that uses it, kept `self` as the
  trait: with `same(self $o): self` brought in by a trait, `$named->same($named)` was reported
  as passing a `Named` where the trait was expected.
  - *Seen from a caller*, a member copied into the class using the trait reads `self` as
    that class: a method's parameters, return and `@phpstan-self-out`, a property's type and
    a constant's, native or documented, with `self` inside a type argument, a callable's
    signature or a nullable type, and `static` and `$this`. A trait used by a trait passes
    the reading on, and an alias or `insteadof` takes the method as copied.
  - *The body*, checked once for all the classes using the trait (those whose own method
    replaces the one checked aside), reads `self`, `static`, `$this`, `self::class`,
    `static::class` and the type of `new self` as the trait's own type, as its signatures and
    properties read `self`, so that `return find(self::class, $id)` for `?self` and the
    singleton `self::$instance ??= new static()` hold.
  - *`new self` and `new static`* make the class using the trait: an abstract one is
    reported for `new self`, an enum for both, and the arguments are checked against its
    constructor, the first user's where they differ. A trait no class uses runs nowhere, and
    its `new self` is not judged. `__CLASS__` is some class's name, as PHPStan types it;
    `is_a()` and `is_subclass_of()` narrow by several names.
  - *`parent`* is the parents of the classes using the trait in `new parent`, calls,
    constants, static properties, `::class` and `instanceof`; such a class without a parent
    is reported by name, where PHPStan reports `class.noParent` in its context.
  - *A value of the trait's type* is accepted where a type that every class using the trait
    is, is expected, and is final where every one is: `$registry->add(new self())` into an
    interface each user implements passes. One way only: no class is the trait, so another
    user's object is not taken for `self`, and `instanceof` a trait is never true in plain
    code, as in PHP.
  - *A type test of the trait's own type is decided for no user*, as PHPStan decides none of
    `$this instanceof Loggable` in a trait. A strict comparison is decided where every user
    decides it alike: `self::class === Other::class` for an `Other` no user is stays always
    false. `static` and `$this` name the class or a subclass, so a `class-string` of either
    may be a subclass's name.
  - *Two wider readings were tried and withdrawn.* `self::class` as the using class inside
    the body, with the trait's own signatures left the trait, drew false findings in finder
    and `equals()` traits. A trait and its users standing for one another in the lattice
    reported `assert($this instanceof Model)` in traits and accepted too much.
  - *Left as it was.* `self::class` in the body is read as the trait's name where its value
    counts: an array keyed by the using classes' names and read with it, `$names[self::class]`,
    is a false `P2313`, and a `match (self::class)` over those names without a `default` a
    false `P2304`. And on a trait no class uses PHPStan reports `trait.unused`, a finding
    about unused code that the checker does not make.
  The corpus files are `trait-self-parent.phn` and `self-in-trait-signature.phn`, plain PHP
  held to PHPStan as written. The six dogfood trees report what they did.
- **A readonly property is initialised by its constructor** (2026-11-06, `P2515`, PHPStan's
  `property.uninitializedReadonly`, `MissingReadOnlyPropertyAssignRule`). A readonly property of
  a class — every property of a `readonly class`, and those a trait brings — that has no default
  and is not promoted must be assigned on every way out of the constructor; a way out by `throw`
  or a `never` call needs nothing, a constructor that always throws initialises nothing, and so
  does a class without a constructor of its own (none, or a parent's, which runs in the parent's
  scope). A method of the class the constructor calls on `$this`, `self` or `static`, and those
  it calls in turn, count, conditional or not, as PHPStan counts them: the property is
  initialised at run time, and the one mistake, the write outside the constructor, is `P2206`
  already. A read in the constructor before every way has assigned it is `P2515` as well (PHP
  throws), `isset()` and `??` included, as PHPStan has it. The finding sits on the declaration,
  in the trait for a trait's property, where PHPStan files it and where its ignore comments are.
  On PHP 8.6 a default is the initialisation; on 8.5 the default is `P1002` and not also
  `P2515`. Not matched yet: PHPStan's "already assigned" (`assign.readOnlyProperty`), a second
  assignment in the constructor or one in a loop.
- **A declared type names classes that exist** (2026-11-06, `P2001`, PHPStan's `class.notFound`).
  A class in a parameter, return, property or class constant type, of a function, a method, a
  closure or an arrow function, a member of a union, intersection or nullable type, and in the
  positions Phaenon's syntax adds and the emitter writes into docblocks (type arguments,
  `class<T>`, closure signatures, tuples), must exist; PHP resolves it when it checks a value,
  so every call fails otherwise. Names a class docblock declares or imports
  (`@phpstan-type`, `@phpstan-import-type`) are aliases, not classes. A bare `Closure` is
  Phaenon's name for `\Closure` where the type is erased (a type argument, a signature: the
  emitter writes `\Closure`), but where the type reaches PHP as written — a parameter, return,
  property or constant type — PHP resolves it in the namespace, so without `use Closure;` it is
  `P2001` naming the class PHP would look for (`App\Closure`). This narrows `generics.md` §11's
  "the checker accepts a bare `Closure` everywhere": the emitter passes plain PHP through, so
  the checker reads it as PHP does. A class newer than the target is `P4011`, not `P2001`.
- **A general array is accepted for a shape it may well be.** *(Superseded 2026-11-15 by "A shape
  is held as PHPStan holds it", below: PHPStan 2.2 and 2.3 report the call.)*
  `array<string, string>` passes for `array{spec: string, declared: string}` when its keys and
  values can be the shape's, as PHPStan accepts it; `array<string, mixed>` still fails against
  `array<string, int>`.
- **Static methods may use the class's type parameters** (`P3008` stays for static properties
  only): late static binding resolves them, which is how the `aggregateClass(): class<T>` idiom
  works (`generics.md` §11.2).
- Smaller parity points settled the same day: `$r = []; $r[$k] = $v` types `$r` from its first
  entry, and an empty literal is not widened in a loop; a `const array M = […]` is typed by its
  value; `Suit::Hearts->value` is the literal; `UnitEnum::$name` and `BackedEnum::$value` exist;
  `'strval'` is a callable; `new $class()` on a `class<T>` never fails on `T` being abstract;
  `null !== ($x = f())` narrows `$x`; a closure's by-reference uses write back; `new class (…)`
  passes its arguments to the constructor; `iterable<K, V>` is `array<K, V>|Traversable`; a
  conditional return type sees the defaults of omitted arguments (`explode()`, `microtime()`,
  `array_shift()`, `array_map()` preserving lists, `preg_replace()`).
- **What the `tequila/core` dogfood taught (2026-10-30**, first pass over the plain PHP sources,
  754 → 538 findings on 810 files, PHPStan parity kept): PHPStan's **object shapes**
  (`Logger&object{records: list<string>}`) are a type, matched against a class's declared
  properties; **a method call without arguments is a narrowable path** (`assertInstanceOf(…,
  $e->getPrevious())`), dropped as soon as another method is called on the same receiver;
  `match ($event::class) { Opened::class => … }` narrows `$event`; a **typed by-reference
  parameter retypes its argument** (`?Context &$seen`) and what it writes is not certain
  (checker.md's native rule) — so `is_string($out)` after an out parameter is not dead; `$x !==
  $y` with `$y` one of several values learns nothing in the else branch; `??` is reported as
  never-null only for a certain variable, never for a property or offset (uninitialised, missing:
  PHPStan's `isset` reading); a callable returning `mixed` takes a `void` closure; `(array)` is
  typed per member; a mixed array key is reported on write, as PHPStan does at level max; a
  spread argument binds to the variadic parameter and is checked as its elements; `[]` has no
  keys or values (`never`), so `array_push` and a loop over writes type the array by what was
  added. Overlay: `hrtime`, `parse_url`, `array_push`/`array_unshift`, `mb_substitute_character`,
  `STDIN`/`STDOUT`/`STDERR`, `PHP_INT_SIZE` as `4|8`.
- **Second pass the same day** (538 → 502 on the migrated `.phn` tree, 388 outside the PHPStan and
  Rector tooling directories): a **by-reference parameter follows PHPStan's functionMap
  distinction** — php-src's are read-write (`sort`, `end`, `ksort` leave the type) unless the
  overlay says `@param-out`, user code's are writes (the parameter's type, `mixed` when untyped);
  **passing a value as an argument drops the narrowed method-call paths** under it (`render($event)`
  may change `$event->getResponse()`); `is_array($callable)` is the callable array `array{0:
  object|string, 1: string}`, `is_string` the callable string; `'' !== $s` leaves
  `non-empty-string`; a range comparison (`$n < 1`) is dead only when both operands are certain
  (`@param positive-int` over `int` is not); `self<T>` and `static<T>` in a generic class check
  against its parameters; a tuple may start with a nullable element, `(?T, string)`; **`new Bag()`
  infers the class's type arguments from the expected type** (`$this->bag = new Bag()` with the
  property typed) and generalises inferred literals (`new ArrayObject(['a'])` is
  `ArrayObject<int, string>`, as PHPStan does); a `never` type argument fits any invariant
  parameter (`new ArrayObject([])`); a `foreach` over a non-empty array exits through a `continue`
  as well as through the body's end. Overlay `spl.php`: `Traversable`, `Iterator`,
  `IteratorAggregate`, `ArrayAccess`, `ArrayObject`, `ArrayIterator` and `Generator` with PHPStan's
  template parameters, so lifted `@implements IteratorAggregate<K, V>` is syntax that resolves.
- **Third pass** (502 → 363 on 775 files, the analyser fixture directories excluded with the new
  `--exclude`): a **typed constant keeps its literal** (`const int VERSION = 1` as a default is
  `1`, so `@param positive-int` accepts it); **`[$this, 'method']` is a callable** array where a
  `callable` is expected, as PHPStan accepts the shape; `match ($this)` in an enum is exhaustive
  over its cases; a property is found on any member of an intersection (`Refusal&UnitEnum`'s
  `$name`); a trait's body may use the protected members of its users' ancestors
  (`static::getContainer()` in a trait every user of which extends `KernelTestCase`); **`continue`
  in a `for` runs the step**, so `for ($i = 1; ; ++$i)` does not loop on `$i = 1`;
  `RecursiveIteratorIterator` forwards unknown methods to the inner iterator (`__call` in the
  overlay).
- **After the third pass (2026-10-31):** `json_encode()` with `JSON_THROW_ON_ERROR` among its
  flags (a `|` chain of constants, positional or named) cannot return `false`, as PHPStan's
  dynamic return type extension knows; `@phpstan-assert[-if-true|-if-false] =T $x` is the
  **exact** form (the variable becomes `T`, not the part of its type that is a `T`), which the
  docblock reader rejected with `P4001`; a union absorbs an intersection of one of its members
  (`T|(T&int)` is `T`, what `is_int($x) ? … : …` on a type parameter produced); `strcmp()` and
  `strncmp()` are binary-safe and take `string|bytes` (strings.md §6).
- **Fourth and fifth pass (2026-10-31, 175 → 11 on 774 files, with `main` at PHPStan level max):**
  every finding was traced to a rule PHPStan applies, and the fixtures `inference.phn` and
  `aliases.phn` pin them against PHPStan. **Closures:** a parameter's declared type is narrowed
  by what the caller passes (`fn (array $row)` over `list<array{id: int}>` reads an int) and a
  declared return type is refined by what the body returns; a callable string is the function it
  names; `array_map` over several arrays gives its callback one value of each; `array_filter`
  keeps what its callback's condition (or a predicate such as `is_string(...)`) narrows to.
  **Narrowing:** `is_string($data[$field] ?? null)` with `$field` one of a few literals narrows
  each offset (by its own type since 2026-12-04: "An offset a shape might lack",
  below); destructuring reads narrowed offsets; a method or static call with constant or
  variable arguments is a path (`assertNotNull($e->last(X::class))`), `$events[$i]` too, dropped
  when the variable is assigned; `assertTrue($cond)` applies the condition; a `/** @var */`
  before any statement retypes the variable; a by-reference closure use is also what the body
  assigns to it. **Types:** `mixed` is accepted for an unbounded type parameter; a class with
  `__invoke()` is callable; `new self()` satisfies `static` in a final class; `static` on a
  `class-string<T>` receiver is `T`; conditional types resolve however deep; a class yields what
  the `Traversable<K, V>` it inherits says; a shape with more keys than the parameter names is
  accepted; a shape `is_array()` made of a callable stays callable; `min()`/`max()` give ranges,
  `sprintf()` with text a non-empty string, `filter_var()` what its filter validates,
  `preg_match()` with `PREG_OFFSET_CAPTURE` pairs. **Type parameters:** a constructor's
  `@template T` kept on a promoted property stays open so a call through the property infers it
  (the odm's `ReflectorInterface<ClassType, UnitType> $reflector`), but is its bound when the
  property is passed on as a value, as PHPStan reads it; such foreign parameters get fresh
  identities per call so a caller's `T` and a constructor's `T` never meet by name; a signature
  inherited from a parent or an interface brings its templates into scope; a parameter left to
  its default binds its template to the default's type (`B $behavior = self::EXCEPTION` decides
  `B is 0|1`); `self::`/`static::`/`parent::` are told apart by what is written, so
  `parent::method()` maps the parent's parameters; `ReflectionClass` is covariant and
  `isSubclassOf(Foo::class)` makes it `ReflectionClass<Foo>`. **Program:** php-src's `UNKNOWN`
  constants carry the values PHP defines (`stdlib/constants.php`, the extension loader for the
  rest), the machine-dependent ones typed, not valued, as PHPStan's `dynamicConstantNames`;
  `class_alias()` at the top level makes the old name the class and the `if (false)` declaration
  is not checked; PSR-4 lazy loading finds `Foo.phn`; a type written with type arguments is not
  refined by a `@var` beside it; `?string $x = null` keeps its null under a `@param string`.
  **Deliberately not matched** (vault `open-items`): PHPStan's regex analysis (a `preg_match`
  subject becoming `non-empty-string`), `Closure::call()` rebinding `$this`, expression-level
  throw points in `try`, parameter unions over a union receiver, phpredis's `multi()` chain,
  `@template B of self::*_REFERENCE`.
- **A key whose type is known to be numeric is an int key** (2026-11-01, tq-cli's `Val::map()`).
  PHP stores a string that is a canonical decimal integer as an int key (`'123'`, `'-7'` become
  ints; `'0123'`, `'1.5'`, `' 1'`, `'1e3'`, `'-0'` and anything beyond `PHP_INT_MAX` stay
  strings: `ZEND_HANDLE_NUMERIC_STR`), and under `strict_types` such a key handed on to a
  `string` parameter throws `TypeError`. The checker applies the conversion wherever the key's
  type proves it: a literal (`$b['42'] = 1` is `array{42: 1}`, as in PHPStan); a
  `decimal-int-string`, PHPStan's name for a canonical integer string and what `(string)` of an
  `int` is typed (an `int` literal casts to its literal); the int part of a `numeric-string`
  key, `int|numeric-string`, as PHPStan has it. A `(string)` cast written as the key is looked
  through member by member, before a union absorbs the decimal string into `string`:
  `$out[(string) $k] = $v` with `$k: int|string` writes an `int|string` key, so a helper that
  declares `map<string, mixed>` while building its result that way gets the finding at its own
  `return`, where the declaration is untrue, not at its callers. Reads (`$a[(string) $id]`
  reads the int key), array literals with computed keys, and the array types built by
  substituting a template into a key position (`array_combine`, `array_fill_keys`,
  `array_flip` over decimal strings) follow the same rule. PHPStan applies it to constants
  and to `decimal-int-string` keys it writes, but loses the int part of `(string) (int|string)`
  and keeps a `decimal-int-string` key after template substitution: there the checker is
  stricter. **A general `string` key stays a `string` key** — the residual hole, kept on
  purpose: full soundness would make every `$out[$name] = …` produce `int|string` keys, so a
  `map<string, …>` could hardly be built from anything but literals. Hack closed the hole with
  a `dict` that never converts its keys, which PHP's arrays cannot be; TypeScript documents a
  hole of the same kind for index access. A string key read back from an array (`foreach`,
  `array_keys`) is never a decimal integer, so the common re-keying loops are sound as they
  are; a later analysis rule (M6) may flag string keys that come from input if the hole bites.
- **A string literal's type holds the value PHP gives it** (2026-11-27; `P2305`). A
  double-quoted string decoded `\n`, `\t`, `\r`, `\\`, `\"` and `\$` alone, so `"\x41"` was
  typed `'\x41'`, and comparing it with `'A'` was reported as always false, where PHP holds
  `"A"` and PHPStan types the literal `'A'`. A literal is decoded as PHP's scanner decodes it
  (`zend_scan_escape_string`): `\v`, `\e` and `\f`, one or two hex digits after `\x`, one to
  three octal digits and `\u{…}` as well, an unknown escape kept as written, a `b` prefix
  dropped.
  - *A heredoc or a nowdoc of text alone*, which PHP's parser takes for a constant string, is
    typed as the literal it holds, as PHPStan types it, where it was a `non-empty-string`:
    its lines lose the closing marker's indentation, and a heredoc's escapes are decoded but
    `\"`, which it keeps. A comparison such a literal decides is reported now, as PHPStan
    reports it.
  - *Whatever reads a literal's value reads it through the one decoder*: types, array keys
    and offsets, `match` arms, class and callable names, and the pattern `preg_match()` reads
    ("What PHP's own functions write", below).
  - *A quoted string of a docblock*, a literal type or a shape's key, is read as phpdoc-parser
    reads it: a double-quoted one decodes the escapes of PHP's strings but `\$`, a
    single-quoted one `\\` and `\'` alone. Before, `\"` was decoded in a single-quoted string
    too, and a shape's key not at all. A docblock shape that writes one key twice, `'A'` and
    `"\x41"`, has one entry with the last type, as PHPStan reads it.
  - *In a message* a literal that holds a control character is printed in double quotes with
    its escapes, `"a\tb"`, as PHPStan describes it, instead of with the raw character, which
    an emitted docblock cannot hold. A literal is cut as PHPStan's
    `ConstantStringType::describe()` cuts it, at 20 characters and the end of a word, with an
    ellipsis, so that a heredoc of a hundred kilobytes compared with `'x'` is not written out
    whole; one shaped as a namespaced class's name stays whole, as PHPStan keeps a
    class-string literal. Types compared, keyed or written into code are printed whole.
  The corpus file is `string-escapes.phn`, each case held to PHPStan, and 47 decoded values
  were compared with `php` itself; no difference is known. The six dogfood trees report what
  they did.
- **`++` and `--` take the operands PHPStan's rule allows** (2026-11-27; `P2301`, PHPStan's
  `InvalidIncDecOperationRule` on PHP 8.5). `++` and `--` were refused on any operand with
  `null` among its members, so `$n++` with `?int $n` was reported, where PHP makes `null` 1
  and PHPStan allows it. The operands are an `int`, a `float`, a numeric string, a `GMP`, a
  `SimpleXMLElement` or a `BcMath\Number`, and `null` for `++`; a `SimpleXMLElement` and a
  `BcMath\Number` were refused before as well. A step is typed as PHPStan types it, as the
  sum or the difference with 1 where `null` counts as 0: a nullable int stepped either way is
  an `int`, a nullable float incremented is `1|float`, and `null` decremented stays `null`.
  - *New strictness.* A decrement of `null`, alone or in a nullable type, leaves it `null`,
    which PHP warns of and PHPStan refuses: it is reported, `null` alone included, which
    passed before, and the message names the decrement, "cannot decrement int|null: a
    decrement of null has no effect". `mixed` is refused either way, as PHPStan refuses it,
    where it passed. Stepped, it is PHPStan's benevolent `(int|float)`, which an `int`
    parameter takes, where it stayed `mixed` and was reported there. `bool`, an array and an
    object are refused either way.
  - *Two findings stayed.* A ranged int stepped was a plain `int`, as the lattice did no
    arithmetic on ranges: under `@param non-negative-int|null $count`,
    `$count++; return $count;` for a `non-negative-int|null` return was refused at the step and
    was `P2202` at the `return`, where PHPStan has `int<1, max>`; the form without `null` was
    `P2202` there too, and a property documented `non-negative-int|null` was `P2201` at its
    step. Since 2026-12-04 the step is the range PHPStan computes, `int<1, max>`, and the three
    pass ("Arithmetic on int ranges computes a range that holds every value PHP gives", below).
    And a constant, a property or a static call of an unknown class is typed `mixed`, not as the
    error a reported expression gives ("One mistake, one diagnostic", above), so
    `$x = \Nope\Thing::CONST; $x++;` draws "cannot increment or decrement mixed" beside the
    unknown class, as `$x . 'a'` drew "mixed cannot be converted to string" before.
  The corpus file is `steps.phn`, beside `string-steps.phn` for the steps of a string, each
  case held to PHPStan. The six dogfood trees report what they did.
- **Offsets and iteration on what may have neither** (2026-11-02, tq-cli's tests). An offset
  read, write, append or `unset` on `mixed`, and an offset read on `object`, `iterable` or a
  type parameter bounded by nothing, `mixed` or `object`, is `P2302`; destructuring `mixed` is
  `P2302`; a `foreach` over `mixed`, `object` or such a type parameter is `P2303`. PHPStan
  reports each at level max (`offsetAccess.nonOffsetAccessible`, `offsetAccess.nonArray`,
  `foreach.nonIterable`; the `object` and `iterable` reads already at level 7), inside
  `isset()`, `??` and `empty()` too: those forgive a missing key, not a value without keys. A
  narrowed path is never reported — `is_array($m)`, `isset($m['k'])` for that same offset,
  `array_key_exists('k', $m)` (which narrows `mixed` to an array with the key), and `$a[$k]`
  with `$k` one of a few literals after a check narrowed those offsets one by one — nor is an
  undefined variable under `isset()` or on the left of a nested write, where PHP creates the
  array. A chain reports every level that may be refused: `$m['a']['b']` is two findings, as in
  PHPStan and as `$x = $m['a']; $x['b']` is, because guarding `$m` leaves `$m['a']` mixed.
  Not matched: PHPStan reports `$r = []; $r['a']['b'] = 1` (the offset of `array{}` read as
  mixed), which PHP runs without complaint. (An append to an `object` that seemed to be a
  PHPStan silence on the first probe is reported by it too; the probe had written an offset of
  the same variable before, which PHPStan then trusts.)
- **A variadic is a map inside its function** (2026-11-02). `T ...$xs` holds
  `array<int<0, max>|string, T>`, not `list<T>`: since PHP 8.0 named arguments collect under
  their names (`f(a: 'x')` hands the body `['a' => 'x']`), and PHPStan types the parameter so
  on PHP ≥ 8.0 (2.2 and 2.3; `list<T>` with `phpVersion` below 8.0; 2.1 says
  `array<int|string, T>`). Handing it to a `list<…>` parameter is a finding; `array_values($xs)`
  is the list, and method syntax on a variadic is `Map`'s (`$xs->values()`). What a caller
  passes is unchanged — `T` values, or a spread of any iterable of `T` — and the same holds in
  closures, including a closure literal checked against `Closure(T...)`.
- **The rest of the family: members, spreads, destructuring, `unset`** (2026-11-02, PHPStan
  2.2.5 at level max). A method call, a property (read, write, under `isset()` and `??` too) or
  a static member through `$x::` on `mixed` is `P2105` (`method.nonObject`,
  `property.nonObject`, `staticMethod.nonObject`, `classConstant.nonObject`,
  `staticProperty.nonObject`); a method or property of `object` is `P2006` / `P2005`
  (`method.notFound`, `property.notFound`; outside `isset()` and `??`, where PHPStan is silent
  on `object`), unless `method_exists()` / `property_exists()` on the same path proved the
  member (PHPStan's `hasMethod` / `hasProperty`). Spreading `mixed`, `object` or an open type
  parameter is `P2303` (`arrayUnpacking.nonIterable`, `argument.unpackNonIterable`), and the
  spread's elements are then not checked again. Destructuring anything but an array or an
  `ArrayAccess` is `P2302` with the whole type in the message — a scalar, a string, `null`,
  `array|false`, `?array`, `iterable`, `Traversable`, `object` (`offsetAccess.nonArray`).
  `unset()` of an offset reports what reading it would on an object type, and on a type made
  only of scalars, strings and `null`, where PHP throws, says so (`unset.offset`); PHPStan stays
  silent on `int|string`, the checker does not. An offset on an interface or abstract class that
  is no `ArrayAccess` is `P2302` like any other class — the exemption of 2026-10-30 believed
  PHPStan silent there; 2.2.5 reports it — and on any class under `isset()`, `??` and `empty()`
  too (scalars stay silent there, as in PHPStan); an intersection with one `ArrayAccess` member
  has offsets. A member or offset of a value already reported (an unknown property, `$this` in
  a static context) has the error type, so a chain reports its first mistake only.
- **A static variable is what its `@var` says, `mixed` without one** (2026-11-02), as PHPStan
  types it. Its value outlives the call, so the initialiser describes the first call only:
  `static $cache = []` then `$cache[$k] = …` holds entries on every later call, which the
  initialiser's `array{}` denied (the checker used it until now). Inferring the union of the
  initialiser and every value the body leaves behind would be sound and more precise, but needs a
  fixpoint over the whole body for a construct none of the 1,800 dogfood files uses; PHP leaves
  a static variable no native type, so the `@var` tag is its declaration, in line with the rule
  that declarations carry types (`P2516`). The findings an undeclared static variable then gets
  where it is used say that its declaration is missing, which is true; PHPStan's are the same.
- **What PHPStan infers and core relied on** (2026-11-05, core's last eleven findings). Each is
  PHPStan's reading, taken from its source, because the code it accepts must check here too:
  - *A successful `preg_match()` narrows its subject* to a `non-empty-string` when the constant
    pattern's every match consumes a character (`RegexGroupParser`). The pattern is read for its
    least match length; a conditional, recursion, free spacing or `\K` narrows nothing.
  - *A method on a union receiver is one merged method* (`UnionTypeMethodReflection`): each
    parameter takes the union of the members' types, the result the union of their results, when
    the members' methods line up. Otherwise each member is checked.
  - *A benevolent result* (PHPStan's function map, `__benevolent<…>`: phpredis, DOM's factories,
    `Closure::bind()`) takes a method call on its object members. Only directly: kept in a
    variable, it is an ordinary union, which is stricter.
  - *`Closure::call($o)` binds `$this`* to `$o` and its class's scope (`enterClosureCall`).
  - *A nested call infers its own templates*: contextual typing of its result leaves out an
    expected type that mentions a template the enclosing call is still inferring, so a
    constructor's template kept on a property resolves in `$m->a($m->b($x))` as in `$m->b($x)`.
  - *A constant wildcard matches as a glob*: `Foo::*_SUFFIX` and `Foo::*PART*` as well as
    `Foo::PREFIX_*`.
  - *A catch starts from where the try body can first throw*: after the leading statements that
    throw nothing, with the variables the first throwing statement binds by reference before it
    calls anything.
  - *An assertion on a call decides the call's remembered result*: a docblock assertion is not
    certain, so a later `assertFalse()` of a call an earlier `assertTrue()` fixed is not
    impossible, and what follows is reachable.
  - *`is_subclass_of()` takes a class name unless told not to*
    (`IsSubclassOfFunctionTypeSpecifyingExtension`): `$allow_string` defaults to true there and
    to false for `is_a()`, so a string it answers true for is `class-string<Foo>`. Read as
    `is_a()`, the string narrowed to `never`, and an array keyed by it held nothing.
- **`is_callable()` meets a string or an array as PHPStan does** (2026-11-27; `P2402`). The
  lattice met a string, an array, a shape and an iterable with `callable` as types of different
  kinds, which is `never`: `is_callable($handler)` on a `string` was "always false", and the
  code it guarded went unchecked. A string may name a function and an array may be
  `[$object, 'method']`, so the meet is now PHPStan's. The code in such a branch is checked
  from now on, and what it holds may be reported where nothing was before.
  - *What the true branch holds.* A string is a `callable-string` the test proved, never empty
    and never a number. A `class-string` is that `class-string` marked a callable, as PHPStan
    has `callable&class-string`: only the test sets the mark, and it goes with the class the
    string names. `array<K, V>` is the array form of a callable, a list of an object or a
    string and of a string, each entry met with `V`, and nothing where `V` holds no string. A
    shape whose keys are 0 and 1 is that list, marked callable, and any other shape nothing.
    An iterable is the array form or a `Traversable` that is callable. An object of a class
    final by its keyword and without `__invoke()` is no callable, and a case of an enum with
    `__invoke()` is one; a class marked `@final` in its docblock may have a subclass that is
    callable, as PHPStan has it. A `Closure` is no iterable, string or array.
  - *Where a form is taken.* A `callable-string` is taken where a callable of any signature is
    expected, and so is a `class-string` the test proved, which is taken for a
    `callable-string` too; none of them where a `Closure` is. A `class-string` no test proved
    is not taken where a `callable-string` is expected, which PHPStan refuses as well. A
    two-entry list is still taken where a callable is expected.
  - *What a docblock's `callable-string` proves* is nothing to a comparison, through a join
    too, as PHPStan does not take the docblock as certain ("Docblock types are not certain",
    above); one that `is_callable()` proved is never `''` and never a number.
  - *The false branch* keeps a two-entry list unless it is known to be a callable: the method
    a literal names exists on the object's class, or the class's name answers as the next
    item says. A method a final class lacks, with no magic method to answer for it, makes the
    test always false, a class final by its docblock included, as PHPStan's
    `ObjectType::hasMethod()` has it. A test is always true only where its false branch is
    left with nothing, and an array of an object written in the call, `is_callable([$o,
    'm'])`, is never always true, as PHPStan reads that one as a test of the method.
  - *An array that names a class's method* (2026-11-28, 2026-12-04), the class written as a
    literal, `self::class`, `static::class`, `$this::class` or held as a `class-string<C>`,
    is answered as PHP answers it (`zend_is_callable_check_class()`), by the scope the test
    is made in. A static method that is not abstract is a callable from anywhere, through a
    `class-string` too. An abstract static one is none by the class's own name, which PHP
    cannot call, and a callable by `static::class` in a body with `$this`, which names an
    object's class. A method that is not static is a callable in a body with `$this`, by the
    name of the body's class or of a class it extends, since PHP binds it `$this` there; it is
    none in a body without `$this` and by an unrelated class's name, and uncertain by a
    `class-string` that may name a subclass. A method the class lacks is a callable where PHP
    calls a magic method for it: `__call()` for an object, and for the class's name in a body
    with `$this` that runs in the class named or in a subclass of it, and `__callStatic()` for
    the class's name; a subclass inherits both, so that holds of a class that is not final. A
    union of method names is a callable where each is one, none where none is, and uncertain
    otherwise. A `class-string` decides no test false: `class-string<C>` comes from a docblock
    as a rule, and a finding drawn from it alone would be one PHPStan does not make. In a
    trait's body the test is answered in the scope of each class that uses the trait ("A trait
    sees its users") and decided where every one answers alike; where one user lacks the
    method it is uncertain, and a trait no class uses decides nothing.
  - *`$f(...)`* of a callable is a `Closure` with the callable's signature; of a string or an
    array that names a function or a method the checker knows, a `Closure` with that one's
    signature, the receiver's type arguments applied; of a `'Class::method'` string that names
    a method that is not static, or of another callable-string or callable array, a `Closure`.
    It was typed as `$f` itself, so returning it where a `Closure` is declared was `P2202`.
  - *Where the checker differs*, each place named in the parity run's lists. In four it says
    what PHP does, and PHPStan's claim is untrue of PHP. `is_callable([$m, 'anything'])` on a
    class that lacks the method and has `__call()`, and `[C::class, 'anything']` on one with
    `__callStatic()`, are always true, where PHPStan, which counts neither, has the test
    always false of a final class. `[self::class, 'm']` of a method that is not static, in a
    body with `$this`, is always true, where PHPStan has it always false. An abstract static
    method by `static::class` in a static body is left uncertain, where PHPStan has it always
    true though the body may run through the abstract class. And `[self::class, $b ? 'make' :
    'inst']` in a static body, one name static and one not, is left uncertain, where PHPStan
    has it always true. It is more lenient than PHPStan in two. A method that is not static,
    named through a `class-string` or an object's class from outside any object, is left
    uncertain by the rule on class-strings, where PHPStan has the test always false. And a
    `callable-string` a test proved is taken where a `non-falsy-string` is expected, which the
    checker reads as a `non-empty-string`, where PHPStan refuses it: `'0'` names no function.
    It reports one kind of line PHPStan passes: a `callable-string` a docblock declares is not
    taken where a `non-empty-string` is expected, as before the rule, since the lattice holds
    no non-emptiness of one it was not shown, so that the docblock decides no comparison.
    Two things are shared with PHPStan and untrue of PHP. Visibility is not asked: a private
    or protected method named from a scope that cannot reach it is taken for a callable,
    which PHPStan refuses only of a private method that is not static. And
    `is_callable($s, true)`, the check of syntax alone, is taken as proof, as the
    three-argument form is.
  The corpus file is `is-callable.phn`, each case held to PHPStan in both directions. The six
  dogfood trees report what they did.
- **Type tests are PHP's own** (2026-11-09, roadmap D26, `generics.md` §11.5). With `is` and `as`
  gone, the predicates of §3.4 are the only type tests, and the checker narrows through them as
  PHPStan does. A guard of the programmer's own is a function or method with `@phpstan-assert`,
  `@phpstan-assert-if-true` or `@phpstan-assert-if-false`, honoured since M2 on functions,
  methods and static methods (the exact `=T` form above, PHPUnit's assertions through the
  overlay); nothing is added for it. One predicate is Phaenon's reading of a PHP call:
  `mb_check_encoding($b, 'UTF-8')`, with the encoding written as a literal naming UTF-8, narrows a
  `bytes` operand to `string&bytes` in its then-branch and leaves it `bytes` in the else-branch
  (`strings.md` §6); without the literal it narrows nothing, since `mb_internal_encoding()` decides
  at run time. PHPStan has no `bytes`, so parity is not at stake there. A leftover `is` or `as` is
  `P1001`, and `P3011` and `P3012` are retired.
- **A conditional guard tag holds negated in the other branch** (2026-11-27). A call's
  `@phpstan-assert-if-true` tag narrowed the branch where the call answers true and left the
  other one as it was, where PHPStan takes the asserted type away
  (`Assertions::getAssertsIfFalse()`), and takes an `-if-false` tag's type away where the call
  answers true. So `if (isInt($a)) { return [$a]; } return $a;` under `list<int>|int` was
  `P2202` at the second `return`, which PHPStan passes.
  - *Each `-if-true` tag holds negated where its call answers false, and each `-if-false` tag
    where it answers true*, on a function, a method, a static method and `$this` alike; a
    negated tag (`!T`) leaves the part that is a `T` there. Several tags hold together, each
    negated, as PHPStan joins them. A branch is narrowed from what it holds already, so that
    a tag and the other branch's negated one on the same argument meet.
  - *Not negated* are the exact `=T` form, which PHPStan never negates, and the overlay's tags
    of PHP's own functions, which stand in for PHPStan's extensions: `class_exists()` and its
    kin narrow nothing where they answer false.
  - *The type is taken away as PHPStan takes it*, member by member, with two exceptions that
    keep the checker from narrowing further than PHPStan does. A union of arrays one of which
    is a general array is one array to PHPStan, which the asserted type takes away whole or
    not at all, so such arrays stay together. And where nothing would be left, the call
    always answers as the tag names, which PHPStan reports at the call: the argument keeps
    its type rather than become `never`.
  - *Through `?->`* a call answers false where it ran and answered false and where its
    receiver was null, which it does not tell apart. PHPStan narrows the branch where it
    answers true, by the `-if-true` tags and the negated `-if-false` ones, the receiver there
    one that ran it, and leaves the other as it was, the `-if-false` tags' own branch
    included, and so does the checker.
  - *A call made as a statement answers nothing.* It applied its `-if-true` tags as if it had
    answered true; it now applies its unconditional tags alone, as PHPStan does there, and a
    use that relied on such a tag after the call is reported.
  - *The bare spellings* `@assert`, `@assert-if-true` and `@assert-if-false`, which PHPStan
    passes over, are read like the prefixed ones (§3.4) and negated alike: for a bare tag the
    checker narrows where PHPStan does not.
  The cases are in `guards.phn`, each held to PHPStan: every form of tag, several tags,
  members and `$this`, `?->` and a call as a statement. The six dogfood trees report what
  they did.
- **An object whose class equals `Dog::class` is a `Dog`** (2026-11-27). A comparison of
  `$x::class` or `get_class($x)` with a class written `Dog::class` (`self::class` and
  `parent::class` too), with `===` or `==`, on either side, narrows `$x` to that class where
  they are equal, the other branch with `!=` and `!==`; so do a `switch` case and `in_array()`
  over such classes with its strict flag. PHPStan narrows the object so. Until then the
  comparison narrowed nothing but in a `match` arm, and
  `if ($a::class === Dog::class) { $a->bark(); }` on an `Animal $a` was `P2006`, a method
  `Animal` lacks.
  - *Where they differ nothing is taken away*, as PHPStan takes nothing away: an object that
    is not exactly a `Cat` may be a subclass of `Cat`. A `match` arm no longer takes its class
    away from the arms after it either, which wrongly removed a subclass of a class that is
    not final.
  - *What narrows nothing*, as in PHPStan: a class name in a string, another object's class,
    a `class-string` value and `static::class`. Nor does a class not known, whose name is the
    one finding (`P2001`): `$b::class === Missing::class` is no longer reported as always
    false beside it, as the name PHPStan reads there may be any class's. A call on the object
    under such a comparison is judged against the declared class, where PHPStan narrows to
    the class not known and reports the call on it, on the same line.
  - *In a trait's body* `self::class` narrows to the trait's own type, the `self` of its
    signatures.
  - *Two comparisons are no longer always false.* `static::class` and `$this::class` may be
    any subclass's name, so their comparison with a subclass written `Kid::class` is not. And
    `$x::class` of an `$x` a docblock refines is the class PHP holds `$x` to: `@param Dog $a`
    over a native `Animal` does not make `$a::class === Cat::class` always false, as PHPStan
    with `treatPhpDocTypesAsCertain` off does not report it ("Docblock types are not
    certain", above).
  The corpus file is `class-identity-narrows.phn`, plain PHP held to PHPStan as written; no
  line is known that one reports and the other passes.
- **The result of a call with certain side effects is not remembered** (2026-11-27; `P2103`).
  A test of `$lexer->next()`, a method tagged `@phpstan-impure`, was remembered as a test of
  any method's result is, so that the next call read as narrowed: in
  `if (is_int($lexer->next())) { takesNumber($lexer->next()); }` the second call was taken for
  an `int` and passed, where PHPStan reports `int|string given`. PHPStan remembers no value of
  a call whose side effects are certain (`DefaultNarrowingHelper::isSubjectValueRemembered()`),
  and remembers that of a call that only may have them. A path that reads the result of a
  method with certain side effects is no longer narrowed, by a test of PHP's or by a guard's
  tag, nor is a member or an offset of such a result. A narrowed result of such a call, used
  again, is reported now, as PHPStan reports it.
  - *Such a method* is one tagged `@phpstan-impure`, or one of PHP's own that PHPStan lists
    with side effects though it returns a value (`SplFileObject::fgetc()`). A method whose
    docblock says nothing of purity, `{@inheritDoc}` or a `@return` alone, or that has none,
    takes it from the one declaration PHPStan merges its docblock with
    (`ResolvedPhpDocBlock::mergePureTags()`), read the same way: the parent's method where it
    resolves a docblock, else the first interface's that does, so that a parent's `@return`
    alone keeps an interface's `@phpstan-impure` out. A `@phpstan-pure` of its own says no.
  - *On a union receiver* the side effects are certain only where the method of every class
    has them.
  - *Remembered as before* are an untagged method's result, and a call made with `?->`, which
    PHPStan narrows through its plain twin.
  The cases are in `call-invalidation.phn`, each held to PHPStan; no difference is known.
- **A value a reported test made `never` draws no second finding** (2026-11-27). A test
  reported as always true, `$item instanceof Item` for an `Item`, leaves its other branch
  with a value that cannot be. The test is reported there (`P2306`, `P2402`), and the checker
  reported what that branch did with the value as well: an offset read or written (`P2302`),
  a `foreach` over it and an unpacking (`P2303`), a call (`P2109`), a clone (`P2310`) and a
  property written (`P2105`), a second finding of the one mistake ("One mistake, one
  diagnostic", above), where PHPStan reports none.
  - *The mark.* Where a test is reported as always true or always false, the variables and
    paths it narrowed to `never` in a branch are marked there, and a closure created in the
    branch keeps the mark on what it captures. Such a value draws none of those findings. Its
    offset, a property and a call's result still read as `mixed`, as PHPStan reads them, so
    that echoing one is reported as PHPStan reports it, and a destructuring or a `foreach`
    over it gives `never`.
  - *Only the test's own finding marks anything, and only what that test made `never`.* A
    value another test of the condition made `never`, `$x !== null` in
    `is_int($n) && $x !== null`, keeps its findings, and a test reported in a closure within
    the condition marks nothing outside it. So does any value that is `never` where no test
    was reported so, which the checker's own reading may have made so (a reference kept in
    an array, which it does not follow): they may be the only findings on a real mistake.
  The rule removes findings only, and only in branches already reported as unable to run.
  The corpus file is `never-values.phn`, each case held to PHPStan, the reference kept in an
  array among them; no difference is known.
- **An override is held to every declaration it overrides, and to Phaenon's types** (2026-11-13,
  completed 2026-11-15; `P2502`, PHPStan's `method.childParameterType` and
  `method.childReturnType`). A method is compared with the nearest declaration up its parent
  classes, even where an interface sits nearer, and with every interface's declaration of it; the
  first one it breaks is the one reported, so a method that breaks its parent and an interface
  the parent implements is one finding, against the parent. A parent class's private method is
  overridden by nothing, and a farther parent's method is the business of the nearer class that
  overrides it, but for a constructor's signature.

  A constructor is free of a concrete parent's signature, as PHP leaves it, and is held to the
  abstract constructor that parent implements, the nearest one up the parent classes however far
  up it sits, and to every interface's. PHP holds it to the top-most abstract constructor, its
  prototype; the two differ only where a nearer abstract constructor widened a farther one, and
  there the override is held to the nearer, as PHPStan holds it to the nearest constructor's
  signature. A constructor's `final` and its visibility are compared with the nearest
  constructor's, as any method's are.

  PHP's rule is applied to the written types erased, docblock types included, not to the native
  types PHP sees, and stays as `main` had it: an override whose erased written type does not fit
  the overridden one's is an error. Beyond it an override is an error where its written types are
  certainly apart from the overridden member's. So `foo(list<string> $x)` under
  `foo(list<int> $x)` is an error, while `map<string, mixed>` or a shape where a vendor parent has
  a bare `array`, `class<User>` for its `class-string` and a method type parameter the override
  renames all pass. A written type that may fit and does not erase to a fit is an error all the
  same: `User|null` for `User`, or `iterable<int>` for `list<int>`, both under a native `mixed`,
  is `P2502`, where PHPStan, which reports the "no" of its three-valued comparison and lets the
  "maybe" pass unless `reportMaybesInMethodSignatures` is on, is silent. Two types are apart part
  by part:
  - a type parameter stands for its bound, and a union is apart from a type when each of its
    members is;
  - arrays, shapes and iterables are compared by key and value, entry by entry where a shape
    names them;
  - two classes neither of which extends the other are apart, unless one is an interface that a
    subclass of the other could add;
  - a type argument follows its variance, and an invariant one must be the same type, except
    `int|string`, which cannot be told from PHPStan's benevolent `array-key`, and one with a
    member the comparison cannot decide (`mixed`, `never`, `static`), which goes with any;
  - two different enum cases are apart, of one enum or of two; an alias constant of a case is
    that case (`const Red = self::Hearts` makes `Suit::Red` a `Suit::Hearts`); a case meets a
    class as its enum does;
  - a class is compared with a generic ancestor by the arguments it passes up its `@extends` and
    `@implements` (`ArrayIterator<int, Cat>` is no `Iterator<int, Dog>`). An ancestor given no
    arguments decides nothing. A generic class written without its arguments is the class with
    its bounds, and an argument left out takes its bound with the arguments before it: the
    `TIterator` of a `LimitIterator<int, Dog>` is an `Iterator<int, Dog>`;
  - a Traversable class is compared with an iterable by the key and value its Traversable
    ancestor is given (`Generator<int, Cat>` is no `iterable<Dog>`), read from its `@implements`
    and `@extends`, where PHPStan reads its `getIterator()`'s declared type. The two part in both
    directions: a class declaring `@implements IteratorAggregate<int, Open>` whose
    `getIterator()` returns a bare `Iterator` is reported against an `iterable<string, Open>`,
    and PHPStan is silent; a class passing `IteratorAggregate` no arguments whose `getIterator()`
    declares an `Iterator<int, Cat>` passes against an `iterable<Dog>`, which PHPStan reports.
    `IteratorAggregate::getIterator()` is declared `Traversable`, as PHP and PHPStan declare it;
  - callables are compared by signature.

  Static methods are held to the same rule, as PHP holds their signatures to their parent's.
  PHPStan reports a static method whose native types break its parent's and lets its docblock
  types pass; the checker holds them to the docblock rule as well, stricter than PHPStan, as the
  parity rule allows. Why: a list, a map, a tuple and a shape all erase to `array`, so the erased
  comparison alone passed overrides whose compiled docblocks PHPStan rejects, and the checker may
  not be more lenient than PHPStan. The rule on the erased written types is kept, though it is
  stricter than PHPStan: comparing the native types instead, with the test of two types being
  apart for the rest, would lose real findings, such as a `Repository<User>` whose `find()` says
  `?User` where its parent's promises the `T` that is `User` there, and that test does not decide
  every kind PHPStan's "no" covers (a class that is not Traversable against an iterable), which
  the erased rule does. Its known rough edge is `?T` for `T`: it passes where `T` is unbounded,
  both erasing to `mixed`, and is reported where `T` is bounded or closed, so an override of
  PHP's own `current()` or `key()`, or of an `offsetGet()` declared without null, that adds
  `null` is an error under a closed argument (`ArrayIterator<int, User>`). The nearest class
  method comes first because it is the one PHP links the class against, the method its parent
  holds under the name, wherever an interface sits; every interface's follows because PHP links
  the class against each of them, and a class whose two interfaces disagree fits one at best. What
  the check does not reach yet is in §10.
- **A shape is held as PHPStan holds it** (2026-11-15; `P2103`, `P2201`, `P2202`, PHPStan's
  `argument.type`, `assign.propertyType`, `return.type`). Building named shapes found the checker
  more lenient than PHPStan about what a shape accepts, in two places no suite could see: the
  parity run reads no file with a `type` declaration, and none it reads passed a general or an
  unsealed array for a shape (`collections.md` §6.8). The rules are PHPStan's, established by
  probes of what it reports at level max and by its source (`ConstantArrayType::accepts()`, and
  `inferTemplateTypes()` for `generics.md` §3.4); PHPStan 2.2 and 2.3 give the same answers.
  PHPStan asks the value it is given whether it has each key the shape names, yes, maybe or no;
  it lets a maybe pass for an optional entry only, and then holds the value that would be there
  to the entry's type with no maybe allowed:
  - *A general array* might have any key of its key type. An entry its keys can reach must be
    optional, but offset 0 of a list that is not empty, and must accept the array's value type
    outright: `array<string, mixed>` and `array<string, int|string>` fail an `int` entry. An
    entry its keys cannot reach is passed over when optional. So `array<string, int>` fails
    `array{a: int}` and passes for `array{a?: int}`, `array{a?: int, ...}` and `array{}`, and
    `non-empty-list<int>` passes for `list{int}`. The rule of 2026-10-29 above accepted any
    general array whose keys and values could be the shape's; no parity run held it to PHPStan.
  - *An unsealed shape* may hold any key it does not name, with any value: PHPStan's answer for
    such a key is maybe, and the value `mixed`. So `array{id: int, ...}` fails
    `array{id: int, name?: string}` and passes for `array{id: int}` and
    `array{id: int, name?: mixed}`. A sealed shape with more keys than the expected one passes,
    as before.
  - *A list shape takes a list*, as `list<V>` does. Here the checker is stricter than PHPStan,
    which holds a general array to the entries alone: an `array<int, int>` may be `[5 => 1]`,
    which no list is.
  - *A shape unpacked into an array literal keeps its entries*, as PHP spreads them and PHPStan
    types them: integer keys numbered anew from where the literal stands, string keys kept and a
    later one winning, an optional string entry joined with what the literal held under its key.
    `[...$pair]` of a tuple is the tuple; it had been a general array that the old rule happened
    to accept.
  - *`intval()` of a bool or of null is `int<0, 1>`*, PHPStan's `0|1`. mongodb-odm caches a pair
    under the int of a flag, `$cache[$class][intval($allowAbstract)] = …`; under the stub's `int`
    the write made a general array of the pair, which the stricter rule refused, four findings
    PHPStan does not make on the compiled factories.

  Why PHPStan's rules, which the parity rule would let be stricter: they are its reading of
  "might have the key", which is sound, and code PHPStan passes at level max should pass here.
  The one acceptance that may fail at run time, an unsealed shape for `array<K, V>`, was already
  the checker's and is PHPStan's; it stays. The six dogfood trees give the same findings, and the
  same compiled output, before and after. `shapes-held.phn` holds every case to PHPStan in the
  docblock spelling, `shapes.phn` the same cases in the syntax of a named shape, wrong programs
  among them, which the emitter's goldens, being correct programs, could not.
- **The long casts are refused where they stand** (2026-11-16; `P1001`). §7 removes them, but
  the lexer reads `(integer)` as the token of `(int)`, and the cast's typing returned for that
  token before the report behind it ran: all five compiled as written, and `(real)` reached an
  output PHP 8.5 refuses to parse. The report now sits in the file-level pass of the withdrawn
  spellings, since a cast in an array key is typed on another path and one in dead code on
  none. It is made once per cast, in any letter case and with the blanks PHP's scanner admits,
  and names the cast normalised. `(unset)` is refused with them: PHP 8.0 removed it, and the
  message says what to write, `null` for its value or `unset()` as a statement. `phn fmt` and
  `phn migrate` write the canonical cast for a long one; `(unset)` has no certain rewrite and
  stays as written.
- **A null for a built-in's omitted argument is refused** (2026-11-16; `P2103`, PHPStan's
  `argument.type`). php-src's stubs declare `implode(string|array $separator, ?array $array =
  null)` and `strtr(string $string, string|array $from, ?string $to = null)`: the null stands
  for the argument left out, the one-argument `implode()` and the two-argument `strtr()`.
  Reading the stub as written accepted `implode(',', $nullable)`, which PHP throws a TypeError
  for and PHPStan reports, its function map giving each call form a signature of its own. An
  argument given for such a parameter is now held to the type without null. The parameters
  are a table in the checker, found by running PHPStan 2.3 on a nullable argument for every
  function and method its map gives several signatures and the stubs a `?T $x = null`:
  `implode()` and `join()`'s `$array`, `strtr()`'s `$to`, `phpversion()`'s `$extension`,
  `strtok()`'s `$token`, `stream_context_set_option()`'s `$option_name`, `PDO::query()`'s
  `$fetchMode`, `XSLTProcessor::setParameter()`'s `$value` and `ReflectionMethod`'s `$method`.
  It holds for the stubs' symbols only: a function of the same name in user code is read as
  declared. PHPStan's other refusals by call form (a separator that is no string before an
  array, a string alone) are not modelled yet. The lowering that showed the gap is in
  `php-versions.md` §5.3.
- **A callback of PHP's own functions is typed from the call** (2026-11-27; `P2103`, PHPStan's
  `argument.type`). Three functions hand their callback what the call's other arguments
  decide, and the overlay's one signature for each refused code that PHP runs and PHPStan
  passes. Each is read as PHPStan's extension for the function reads it.
  - *`array_walk()` passes its third argument on*, after the value and the key. The overlay
    typed the callback `callable(V, K): mixed`, so a closure that takes the argument was
    refused: `array_walk($xs, function (int &$v, string $k, int $add): void { … }, 3)` was
    `P2103`. The callback is `callable(V, K): mixed`, and `callable(V, K, A): mixed` where the
    call gives the argument, by position or by its name, `A` the argument's type. A third
    parameter is held to the argument, and an untyped one takes its type; a callback that
    needs a third parameter where the argument is not given stays refused, as PHP throws an
    `ArgumentCountError` there. `V` and `K` are what iterating the walked value gives, read
    from it and not inferred. They were type parameters the callback's own parameters could
    choose, so that walking an object that is no `Traversable` accepted a callback that wants
    a `string` key, where PHPStan has `mixed` for both and refuses it: that call is reported
    now. A `Traversable` gives its key and value types, and an array or object given as a
    union gives what its arrays give. An unpacked argument leaves the call as the overlay
    declares it. `array_walk_recursive()` passes the argument on as well; its stub's
    `callable` says nothing of what the callback receives, and nothing is held of it, as in
    PHPStan.
  - *`array_map()` takes `null` for its callback.* PHP declares the callback `?callable`:
    `array_map(null, $a, $b)` zips its arrays and `array_map(null, $a)` gives the array back.
    The overlay typed it `callable(V): R` without the null, so every call that passes `null`
    was `P2103`, and what it returned was a list of `mixed`. The callback is
    `(callable(V): R)|null`, and what a call with a `null` callback returns follows PHPStan's
    extension: the array itself where one is given, and where several are, a list of tuples
    that hold a value of each array by position, each of which may be `null`, PHP's filler
    where an array is shorter than another, unless every array is known to be as long as the
    others (sealed shapes of one size, or one variable given each time). The list is
    non-empty where the first array is. A callback that may be `null` maps the values or gives
    the array back, and PHPStan, sure of neither, has the values `mixed`, the keys and the
    list kept: so does the checker, which read the mapped values before. Whether the callback
    may be `null` is read from the type the call gave it, whatever expression it is. In one
    place the checker is stricter: for a sealed shape or a constant array PHPStan maps the
    values through such a callback all the same, `list{int, int}` to `array{string, string}`,
    where the checker keeps them `mixed`, which is what PHP may return.
  - *`preg_replace_callback()` hands a closure the offsets.* Under `PREG_OFFSET_CAPTURE` the
    callback receives each match paired with its offset, and the overlay typed it
    `array<int|string, string>` whatever the flags: in a closure written at the call
    `$m[0][1]` read as a string, and `is_array($m[0])` was `P2402`, "always false". Where the
    call's flags are known and have `PREG_OFFSET_CAPTURE`, and the pattern is a string
    written at the call, a closure given as the callback receives the matches as
    `preg_match()` fills `$matches` under the flag ("What PHP's own functions write", below):
    each a pair of the match and its offset, a list where the pattern names no group, and
    under `PREG_UNMATCHED_AS_NULL` as well a value that may be null, the whole match's
    included, as PHPStan's `PregReplaceCallbackClosureTypeExtension` types the closure. A
    first-class callable or a callable string is held to the declared type, as PHPStan holds
    it, and `preg_replace_callback_array()`'s callbacks are typed by nothing but the closures'
    own parameters, as in PHPStan. One false finding stays: `PREG_UNMATCHED_AS_NULL` alone
    makes `null` the groups that may take no part in a match, which PHPStan reads from the
    pattern and the checker cannot yet, so the callback keeps the declared type there, and a
    test of a group against `null` is still reported as always false.
  - *A callable among the members of a union is written in parentheses* in a message, as the
    docblocks the emitter writes and PHPStan's messages have it: `(callable(int): string)|null`,
    where `callable(int): string|null` read as a callable that may return null.
  The cases are in `array-walk-argument.phn`, `arrays-functions.phn` and `inference.phn`, each
  held to PHPStan. The six dogfood trees report what they did, two messages of tq-cli in the
  new spelling.
- **An offset of a list that a test of `count()` proves is there** (2026-11-28; `P2202`,
  `P2201`). `for ($i = 0; $i < count($rows); $i++) { $rows[$i]['n'] = 1; }` left `$rows` an
  array of int keys and no list, so returning it as the list it was declared was `P2202` and
  a property holding it `P2201`, where PHPStan passes: the flow did not know that the offset
  is there. The checker records the offsets PHPStan proves as it records the offset of
  `isset()`, a path that holds the list's value type, and a write at such an offset keeps the
  list. Nothing changes at an offset no test proved.
  - *The offsets* are PHPStan's (`BinaryOpHandler`, `AssignHandler`,
    `ForHandler::inferForLoopExpressions`): where `$i < count($list)` or `count($list) > $i`
    holds, `$list` a list and `$i` an int that is not negative and no constant, the guard that
    returns where it fails included (`if ($i < 0 || $i >= count($list)) { return; }`); where
    `$i < count($list) - $n` or `$i <= count($list) - $n` holds, `$n` at least 1; after
    `$k = count($list) - 1` as a statement, `$list` a list that cannot be empty; and in the
    body of `for ($i = 0; $i < count($a); $i++)`, `$a` a variable holding a list, from the
    loop's syntax alone. `sizeof()` counts as `count()`. A count kept in a variable before
    the loop proves nothing, as in PHPStan. A `count()` given a mode proves nothing either,
    where PHPStan's first rule takes one: such a write is reported as before.
  - *What forgets one*: a write of the list (`array_pop()`, `array_shift()`,
    `array_splice()`, `unset()`, a reassignment, a by-reference argument) or of the index
    (`$i++`, `$i--`, a reassignment, a reference). A narrowing of the list that gives the
    offset another value type forgets it too, since the narrowed list says what the entry
    is; one that leaves the value type as it was, a second `count()` check, `is_array()`,
    the list not empty, keeps it. PHPStan keeps the older type of the entry there and
    refuses what that type refuses, `$sum += $xs[$i]` after an assertion that `$xs` is a
    `list<int>`, which is not true of what PHP holds; the parity run's lists name those
    lines.
  - *Left as it was*: a `for` from 1, whose counter is known not to be negative only through its
    range, which PHPStan passes (§10, "A write through an entry of a list"); a list of nullable
    values, where a write at a proved offset still loses the list. A `while` with `$i = 0`
    before it and a `for` over `count($this->rows)` lost the list as well until loop counters
    had ranges (2026-12-04, "Arithmetic on int ranges computes a range that holds every value
    PHP gives", below), and keep it now, as PHPStan does.
  The corpus file is `offset-proved-by-count.phn`, both directions, with the list, the index
  and both changed between the test and the write. The six dogfood trees report what they
  did; they hold no write of this kind.
- **`unset()` of an offset types the array as PHPStan does** (2026-11-16; `P2103`, `P2201`,
  `P2206`, `P2313`). `collections.md` §2.2 has a list become a map at `unset($xs[$i])`; the
  compiler left it a list, so the list went on to a `list<T>` parameter where PHPStan reports
  `argument.type`. The statement had reused the narrowing of a failed `array_key_exists()`,
  which also made `never` of a shape whose required key was unset, and after that anything was
  accepted. The array now takes PHPStan 2.3's type: a list is an `array<int<0, max>, T>`; no
  array is known to be non-empty afterwards; a shape loses the entry a constant key names, or
  has optional every entry a key that is not constant may name, and is no list afterwards. An
  offset inside another array writes each array above it. Where the root is a property the
  unset is an assignment to it and checked as one; a property holding an `ArrayAccess` object
  is not written. One place is stricter than PHPStan, as the parity rule allows: where an
  array's values are shapes, PHPStan writes back only the entries the shape still has and so
  keeps the entry removed (`unset($rows[$k]['name'])`), and the checker gives the rows the
  shape without it.
- **An offset a shape might lack is `P2321`** (2026-11-16; PHPStan's `offsetAccess.notFound`,
  "might not exist"). Reading an optional entry, a key an unsealed shape does not name, a
  destructuring of either and a by-reference argument that reads the offset all checked clean.
  `P2321` stands beside `P2313` as `P2009` "might not be defined" stands beside `P2008`: `P2313`
  is the offset no value of the type has, `P2321` one that some value may lack. It is reported
  where PHPStan reports: a constant key or a key of a few literals, every array the type may
  be a shape, and one of them with the key optional, unsealed without it, or without it beside
  others that have it (that last case was `P2313` on the shape that lacks it). It is not
  reported where a general array is among the types, for an offset another variable names
  unless its type is a union of literals, for a key taken from the array itself, inside
  `isset()` and `empty()`, on a write, or for a reference that creates the key. The read is
  typed as the entry, so the missing guard is the one finding. *Since 2026-11-17:* a type parameter bounded by a shape is
  read as its bound, and a write into such a variable makes it the written shape, no longer
  the parameter; an `ArrayAccess` beside the shapes is read by the key its `offsetSet()` takes
  (it may hold any such key, so the shapes decide, and a key it does not take it has not),
  while any other object beside them is `P2302` alone; a reference to an offset,
  `$x = &$r['tags'][0]`, writes that offset only, and the arrays it is in are read.
  - *A test narrows the array, not a path.* A test of a constant offset, `isset()`,
    `!empty()`, `?? throw`, `!== null` or a type test, gives the array holding it the entry as
    present, its value narrowed, and so each array above it up to the variable or property,
    as PHPStan's `HasOffsetValueType` does. Until then a test narrowed the path `$r['name']`
    alone, and the first write to another key, an increment or a copy forgot it: a false
    `P2202` on `main`, and a false `P2321` had the new code been built on it. This is the
    reading §10 set aside on 2026-11-15, taken up for shapes only, where the narrowed type is a
    shape and needs no typed rest; `unset()` takes the key out again, under any spelling. What
    §10 held against it, a write through a reference to the array that the checker did not
    see, is seen since 2026-11-17 (below).
  - *A write through a reference to a variable writes both* (2026-11-17; `P2313`, `P2321`).
    After `$alias = &$r`, an assignment to either variable, a write to an offset of it or an
    `unset()` of one is applied to the other, through a chain of references as well, so that
    `unset($alias['name'])` takes the key from `$r`. The reach is PHPStan's
    (`IntertwinedVariableByReferenceWithExpr`): a reference to an offset (`$x = &$r['k']`) and
    one a closure takes with `use (&$r)` are not followed, and a link made on one way into a
    join only is gone after it. PHPStan keeps the link after `unset($a)` and after
    `$a = &$c`, where PHP breaks it; the checker keeps it too, since following PHP there would
    leave it more lenient than PHPStan on those lines.
  - *An offset is keyed by the key PHP stores.* `$a['1']`, `$a[1]` and `$a[0x1]` are one key,
    and so are `$a['name']` and `$a[self::NAME]`; a constant read through `static::` is one
    only in a final class.
  - *Other tests PHPStan understands narrow as well*, each found as a false finding on guarded
    code: a remembered test (`$has = array_key_exists('k', $a)`, `$n = $a['k'] ?? null` where
    `$n` is then not null), `match` and `switch` over a test or over `count()`, `count()`
    covering every entry of a positional shape, a non-empty shape whose one entry is optional,
    what a closure captures and what `array_filter()`'s callback proved.
  - *A key of a few literals reads the entries it may name* (2026-11-17). `$r[$k]` with `$k`
    typed `'a'|'c'` is `P2321` where one of the entries may be missing and `P2313` where none
    exists, as for a single key; `true`, `false` and a float literal are the int PHP stores
    them under. A key taken from the array itself is one it has, in the forms PHPStan follows:
    `foreach (array_keys($r) as $k)` with the call written as the iterable,
    `$k = array_key_first($r)` or `array_key_last($r)` (at once where the array cannot be empty,
    else where `$k` is not null), `array_search()` where the result is not false,
    `array_find_key()` where it is not null, `array_rand()` on an array that cannot be empty,
    and `$r[array_key_first($r)]` on a variable that cannot be empty. A variable holding
    `array_keys()` is not followed, nor an assignment a condition compares with null, as
    PHPStan follows neither. `array_key_exists($k, $r)` with such a key says the array has
    one of the keys, and `isset($r[$k])` narrows the offset as written as well as each
    literal's (each by its own type since 2026-12-04: below).
  - *A test of an offset a variable names narrows each offset by its own type* (2026-12-04).
    A test of `$row[$field]`, with `$field` one of a few literal keys, gave every offset
    `$field` may name what the test leaves of the union of their types: in
    `foreach (['name', 'age'] as $field) { if ($row[$field] === null) … }` the string under
    `name` became `int|string`, the `int` taken from `age`, and `return $row['name']` after
    the loop was a false `P2202`. PHPStan, which runs a `foreach` over a few literals once for
    each of them, has `string` and `int` there. Each offset the key may name is narrowed by
    what the test leaves of its own type: the offset's type met with what the test leaves of
    the union, so that past the guard `name` is a `string` and `age` an `int`. The offset as
    written, `$row[$field]`, is narrowed as before, and a key that is one literal narrows its
    one offset, as if written. This holds for every test that narrows a path (`=== null`,
    `!== null`, `isset()`, `empty()`, truthiness, `is_*()`, `instanceof`, comparisons,
    `in_array()`, `??`) and every holder of one: a variable, a property, a static property,
    an offset of an offset.

    Three cases keep the union's result, each offset getting what the test leaves of the
    union. Where that result, or the offset's own type, is `mixed`, holds `mixed` or mentions
    a type parameter, the test took nothing from it (no `null` from `mixed`), and the meet
    would keep in the offset the `null` the test ruled out. Where the meet is one value
    (`null`, a literal, an enum case), a later identity test of the offset would make PHP's
    type of it that value and decide the tests after it, where the union's result decides
    none. And where the meet is empty (`is_string()` of an `int|null`), the offset's
    documented type has no value the test lets through, and the value that got past it is
    not one the docblock describes.

    Every offset the key may name is taken as tested, which is what lets the ordinary
    validation loop pass: the iteration that made the test is not followed. This is the
    lenient reading. A read of an offset the key need not have named passes with it, where
    PHPStan reports it and PHP gets `null`, as it passed before wherever the offsets had one
    type; following the loop key by key is open (§10). A read in the loop's body under a test
    of the key, `if ($field === 'email') { … $row['email'] … }` past the guard, passes, where
    PHPStan reports it and PHP never reaches it with `null`. The cases are in
    `offset-tested-keys.phn`, held to PHPStan in both directions; the parity run's allow-list
    names the lines PHPStan reports and the checker passes.
  - *A change takes out of a remembered test what it makes stale, and no more* (2026-11-17).
    `$ok = isset($a['k']) && $x !== null;` followed by `sort($a)`, `$a['j'] = 5`,
    `unset($a['j'])` or `unset($a)` dropped everything `$ok` implied, so `$x->m()` under
    `if ($ok)` was a false `P2105`. The change removes the paths and variables it changes from
    the test and keeps what the test says of the others; a join keeps what both sides still
    say. This holds for every narrowing remembered through a variable, not only offsets.
  - *An array a loop, a spread, `array_merge()` or a write under a key of a few literals builds
    keeps its shapes* (2026-11-17). A loop keeps every key a shape of the array has. A spread
    and `array_merge()` collapse an argument that is a union of shapes into one, its keys
    optional where a shape lacks them. PHP numbers integer keys anew: a spread without a
    string key is a list, its last entries optional, and `array_merge()` is a list where
    every argument has integer keys alone. `+` and `array_replace()` keep the keys, and are
    a list where every operand is one (a shape whose keys number its entries from 0 is, with
    at most its last entry optional): the longer list's numbers follow the shorter's. An
    append after optional integer keys may land at each number they leave open
    (`list{0: 1, 1?: 2}` and 3 is `list{0: 1, 1: 2|3, 2?: 3}`). A
    write under a key of several literals outside a loop adds each as an optional key of
    every shape. A join keeps the union, which `P2321` reads as PHPStan reads the shape it
    merges them into.

    Joins double the shapes of an array. Below 4096 entries in all, sixteen times PHPStan's
    `ARRAY_COUNT_LIMIT`, they stay as they are. Past it, a write, an `unset()` of an offset
    and an array `+` first merge two shapes one key tells apart into one where the key is
    optional, which loses nothing and is what
    PHPStan's joins do as they go: ten independent `if ($c) { $o['k'] = …; }` are one shape
    with ten optional keys. Past it still, as after ten if/else that each write one of two
    keys, these steps follow in turn: shapes with the same keys and the same tags merge; each
    tag's shapes collapse into one; all of them collapse into one; and only a shape past the
    limit itself becomes a general array. A tag is a key every shape has as one constant
    (`kind: 'a'`), and shapes of different tags stay apart until the last two steps. Those
    two lose what values of different keys said together; PHPStan has a general array there
    already, from 256 entries, and reads its offsets as benevolent unions, which the checker
    has not. `+` pairs each shape of one operand with each of the other, so it bounds the
    pairs as well: where they would pass the limit, each operand's shapes one key tells
    apart merge first, and then each operand collapses into one shape, after which a tag no
    longer tells an operand's shapes apart in the result (PHPStan loses it there too).
  - *A by-reference argument* reads the offset as PHPStan has it. A parameter of user code
    reads it where its declared PHP type takes no null, which is what PHP creates the missing
    key as: `int`, `array`, and not `mixed`, `?array` or no type. One of PHP's own reads it
    where PHPStan's function map has it read and written (`sort()`, `reset()`) or not by
    reference at all (`array_multisort()`); every other creates the key (`preg_match()`'s
    `$matches`, `parse_str()`'s `$result`). The table is derived from the function map.
  - *Where PHPStan reports and the checker is still silent*: a `foreach` over a literal list
    writing under its value as key, which PHPStan runs once for each entry; a key the lattice
    holds as an integer range (`$c ? 1 : 2` is `int<1, 2>`); a key whose union holds a member
    that is no literal (`'a'|'c'|int`); an enum's backing value as a key; a positional item
    after the spread of a shape with optional integer entries (`[...$a, 9]`). (`extract()` is
    a removed construct, `P1001`, and a reference between two variables is followed since
    2026-11-17, above.)

  `offset-might-not-exist.phn` and `unset-offsets.phn` hold each case to PHPStan line by line.
  The six dogfood trees give the same findings before and after both.

- **Extra checks are a kind of finding, with a switch** (2026-11-17, roadmap D33). The checker
  reports three kinds of finding: language rules, parity findings and extra checks. The first
  two are always reported. A parity finding is one the compiled output draws without Phaenon:
  PHP refuses the code, or PHPStan reports it. An extra check is a finding PHPStan does not
  make at level max with `treatPhpDocTypesAsCertain: false`, on by default, off with
  `"extra-checks": false` in `phaenon.json` or `--no-extra-checks` on `phn check`,
  `phn build` and `phn watch`.

  - *What may be one.* A finding that is true and that PHPStan leaves out by choice or by
    imprecision: the code can fail when it runs, or a declared type promises less than the code
    relies on. It is a finding PHPStan does not make of that code, which is not the same as a
    line PHPStan is silent on: a rule of PHPStan's that the checker deliberately lacks (the
    allow-list of §8) may speak on the line of an extra check about something else, as
    `return.unusedType` does on a static method whose documented return type the extra check is
    about. The parity run names each such line with the identifier. The members, each tagged
    where it is reported, with the rule PHPStan judges the place by:
    - `**` on a string, which throws for a string that is no number; PHPStan reports the other
      arithmetic operators on `string`, and this one (`binaryOp.invalid`) only on a string it
      knows the value of, an array, a class or a `mixed`. The string is an untouched parameter
      typed by PHP alone (below), a `string` with or without int, float and null beside it,
      and the other operand is a number written out, an untouched parameter declared an int
      or a float, or another such string: PHPStan reports the expression once for both
      operands;
    - a static method held to the docblock rule of overrides, where the native types the
      source writes fit as PHP compares them: `false` and `true` apart from `bool`, a parameter
      nullable by its default of `null`, a missing return type fitting no declared one.
      PHPStan's `method.childParameterType` and `method.childReturnType` are not applied to the
      documented types of static methods at level max;
    - a list shape that takes no general array, and a tuple that takes no longer one, where a
      value is held to a declared type and PHPStan judges the place by the acceptance of the
      value's type: an argument (`argument.type`), a return (`return.type`), a yield
      (`generator.keyType`, `generator.valueType`), an assignment to a property
      (`assign.propertyType`), the default of a property (`property.defaultValue`) and of a
      parameter (`parameter.defaultValue`), a constant (`classConstant.value`), and the body of
      an arrow function, which PHPStan holds to the function's own return type or, without
      one, to the place the closure is given. The value is an untouched parameter or a
      literal, and the two rules are told by comparing a second time as PHPStan compares
      array shapes. The assignment of an offset is no such place: PHPStan has a rule of its
      own there (`offsetAssign.valueType`), which refuses the general array that an argument
      takes for the same list shape, and the finding stays a parity finding;
    - a power or a sum of integers given directly as an argument, or returned, where the
      value the checker computes does not fit the declared type and PHPStan's wider type does
      (a float where an int is declared): PHPStan types a power of two ints as a benevolent
      union of int and float and a sum as an int, and computes the value only where both
      operands are known values. One operand is an untouched parameter typed by PHP alone, of
      which PHPStan knows no value, and the other an int written out or an untouched
      parameter. An inline `@var` over a returned expression gives the type itself, and the
      expression under it tags nothing.

    Of the other places this section calls stricter than PHPStan, the rows of
    `unset($rows[$k]['name'])` are an extra check by what they say that cannot be marked yet
    (§10), and the array an `is_int($a['id'])` did not narrow is none: that call cannot fail,
    so the finding is a false one. A finding that claims something false is a defect and is
    fixed, not classified. An extra check ends nothing that could find a parity finding: a
    static method that draws one against its parent class is still compared with its
    interfaces, and native types that are apart there are reported beside it.
  - *What proves one* (2026-11-19). An extra check is a claim that PHPStan makes no such
    finding of the code and php runs it, and the place that reports it has to prove the claim.
    Where the checker cannot, the finding is a parity finding and stays with the switch off: a
    doubt costs a line in the parity run's table (§8), never a finding the switch hides. Two
    things are no proof. The checker's type of a value, because PHPStan knows more wherever
    the lattice has let go: it folds a call on constants (`strtolower('ABC')` is `'abc'`,
    `count([1, 2, 3])` is 3), reads a constant's value (`PHP_EOL`, `__FUNCTION__`), and keeps
    forty literals apart where the lattice has an `int` or a `string`. **A range never counts
    by its type**: the lattice writes a union of consecutive values as a range, and PHPStan
    computes with each of a hundred and thirty of them. And what the checker has followed of
    a variable through its function. A mark carried from the function's entry and dropped at
    a write, a narrowing, a condition, a call was built first, and each review found one more
    way by which PHPStan learns of a value that the flow did not model (an assertion tag an
    interface declares for the method called, a condition kept with another variable, an
    assignment under an inline `@var`, a variable written through `$$name`), while comparing
    the marks at a loop's head made nested loops with `continue` exponential. A list of
    positions in which the function may read the parameter, however often, was built second,
    and failed on what such a list cannot see: PHPStan remembers what it was told of an
    *expression* as it does of a variable, so that after `assert(is_float($i ** -1))`, or
    `$ok = is_float($i ** -1); if ($ok)`, a second `$i ** -1` is a float to it and no
    benevolent union. Every one of these needs a second place where the variable, or an
    expression that holds it, is seen. The proof is therefore **the only occurrence**, by the
    syntax of the function alone, computed once and conservative by construction:
    - a declaration compared with a declaration, where no value is involved: the static
      method's rule;
    - a literal, which both read alike;
    - an **untouched parameter**: the read the finding is about is its only occurrence in the
      body of its function. Three things hold then. *The type comes from this one
      declaration*: a method that any class, interface or trait of its hierarchy also declares
      is left out, a constructor included, and so is a trait's own method, because PHPStan
      inherits a docblock by more routes than the checker follows (a trait's abstract method,
      an interface where the body comes from a trait, a parent's constructor) and the rule
      does not chase them; a closure's or an arrow function's parameter, which PHPStan types
      from where the closure is passed; a promoted, a variadic and a by-reference parameter;
      one the docblock names more than once (`@param` beside `@phpstan-param`). *The text of
      the body holds `$name` once*, and that occurrence is a read in one of the places below:
      a docblock above a statement, a comment, a closure's `use` and a nested parameter of
      the name are occurrences too. *The body has nothing that writes a variable without
      naming it*: `$$name`, `extract()`, `compact()`, `get_defined_vars()`, `parse_str()`,
      `eval`, `include` and `require`, `goto`. Where the claim is that PHPStan knows no value,
      the parameter is also **typed by PHP alone**: its docblock does not so much as name it,
      since a native type names no set of values and a docblock may list them. A default
      changes nothing: PHPStan does not take it for the value. A finding over two variables
      (`$i ** $j`, `$s ** $t`) needs each to be untouched, so `$s ** $s` is none.

    *Where the one occurrence may stand.* The list is default-deny: a place is on it because
    PHPStan was given the function with the finding there and was silent on the line.
    - An operand of an arithmetic operator (`+ - * / % **`, unary `+` and `-`) or of `.`, and
      a part of an interpolated string, wherever the result stands that is no condition: an
      argument (of a callee with an assertion tag too), the right-hand side of an assignment,
      the value of a compound assignment, an element of an array literal.
    - What a `return`, an `echo` or a `print` gives, and the body of an arrow function, the
      variable alone or as an element of an array literal there; what a `yield` gives, the
      variable alone.
    - The whole right-hand side of a plain assignment to a property, instance or static.
    - An argument of a call, the variable alone, **outside every loop**. PHPStan judges an
      argument before it applies the callee's assertion tags and before the type a parameter
      taken by reference leaves in the variable, so the one occurrence is judged by its
      declared type. In a loop PHPStan's second pass sees what the parameter by reference
      left, and reports the argument; the checker cannot know from the call that there is
      such a parameter.
    - Around any of these: a statement under a condition that does not hold the variable, a
      loop, a `try` with its `catch` and `finally`, a branch of a ternary, an arm of a
      `match`, a generator.

    Off the list: a target of any assignment, `++`, a reference, `unset`, `global`, `static`,
    a `foreach`, a `catch`; the variable in an array literal that is an argument; any place in
    a condition or in what narrows (`if`, `while`, `for`, `switch`, the subject and the
    conditions of a `match`, the condition of `?:`, `??`, `&&`, `||`, a comparison,
    `instanceof`, `isset`, `empty`, `assert`); the right-hand side of an assignment to a
    variable; an offset or a member of it, a cast, a bitwise operator; a closure. Some of
    these were run and PHPStan was silent (a cast, a condition); they stay off, since no
    finding the checker makes needs them.

    The rule costs every function that names the parameter twice: `echo $s ** 2; echo $s **
    3;` are two parity findings, which the parity run's table names. A wider rule would have
    to keep apart, by syntax, every two occurrences that stand in structurally equal
    expressions or one inside the other, and to show by runs that PHPStan remembers nothing
    else; it is not built.

    The places that may report an extra check are listed in the compiler, each with the proof
    it rests on and the PHPStan rule above, and a test fails for a place that is not listed.
    A place PHPStan judges by a rule of its own is no place for an extra check until that
    rule has been run with the values in question.
  - *An override whose native types are apart* (2026-11-19) is a parity finding, static or
    not, and no extra check. PHP would refuse the types as written. Compiled, they are
    rewritten until they fit where one type can (generics.md §4.3: `(): iterable` over
    `(): array` to `array`, `array $x` under `iterable $x` to `iterable`, under a parameter
    without a type to `mixed`), so the output has no such signature for php or PHPStan to
    refuse; where no rewriting helps (a missing return type, `bool` for `false`), both refuse
    it still. What PHPStan reports of a rewritten one is the body the new signature refuses,
    on the line of its `return`, or nothing where the body happens to fit both. The checker
    holds the body to the types the source writes, so the finding is all that stands before a
    compiled method whose signature its body breaks, and nothing at the report proves that
    the body fits. It is a finding about the source: reported in both modes, and named by its
    line in the parity run's table where PHPStan passes the output. `#[\Override]` on a
    constant or an enum case that no parent declares is the same kind of finding: compiled for
    8.5, which knows the attribute on methods and properties only, the emitter leaves it out
    there and php loads the file; compiled for 8.6 it is PHP's compile error.
  - *How a finding gets its kind.* By its code where the whole code is a language rule: the
    `P1xxx`, `P3xxx` and `P4xxx` codes, and of the `P2xxx` an unused import (PHPStan sees the
    import and has no rule for it, and nothing can fail: a warning of Phaenon's own), a type
    alias that mentions itself, the codes of `throws` and `nothrow`, the missing declared
    types, a map key that is no int or string, bytes used as text. A table beside the codes
    lists them, and a test holds it complete. At the place it is reported otherwise, through
    one entry point for a parity finding and another for an extra check: the same code, `P2301`
    or `P2103`, is a parity finding in one place and an extra check in another. A finding only
    Phaenon's source can draw under such a code, as bytes given for text under `P2103`, is a
    parity finding by kind, which changes nothing about when it is reported. `--format=json`
    carries the kind as its last member, `"kind"`, a JSON string: `"language"`, `"parity"` or
    `"extra"`. The language server gives each diagnostic the same word as `data.kind`. The
    text, GitHub and Checkstyle formats do not carry it.
  - *What off promises.* That the findings marked extra are silent, and nothing about the
    rest: the allow-list of PHPStan rules the checker lacks stays as it is, and a finding
    PHPStan gains or loses in a later version moves between the kinds when the parity run
    says so. Silent is whole: no line, no count, no part in the exit status, and a file whose
    only findings they were is built. The extra checks are found in both modes and left out
    when the check ends, not where they are found, so that a check with the switch off is the
    check with it on, less its extra checks. An ignore comment is therefore held to them in
    both modes: a `@phaenon-ignore` that silences an extra check has something to silence, and
    is no unused comment (`P4015`) while they are off; one that names a code nothing draws on
    its line is `P4015` either way. This is where the extra checks differ from the
    deprecations a run leaves out: those the run does not look for, and holds no comment to
    them.
  - *Who reads the switch.* `--no-extra-checks` is taken by `phn check`, `phn build` and
    `phn watch`, and wins over the file for the run. `phn lsp`, `phn fix` and `phn fmt` go by
    the project file; they and the commands that report no findings refuse the flag, as
    `phn build --vendor` does. `phn migrate` checks with the defaults, and the playground,
    which has no project file, has the extra checks on.
  - *Releases.* A new extra check is a feature and comes in a minor release; closing a gap
    against PHPStan stays a fix (roadmap D31).
  - *An installed package* is checked with its own project file's setting; its findings are
    warnings either way.

- **A constant read through `static::` is its declared type** (2026-11-17). `static::X`,
  `$this::X` and `$object::X` name the constant of the class the value has when the code runs,
  which a subclass may override. Outside a final class (an enum is one) such a constant is its
  declared type, the native one or its `@var`, and mixed without one, as PHPStan types it;
  a final constant, an interface's included, `self::X` and `ClassName::X` are the value
  written. Until then the value written in the class where the expression stood was read, so
  `(static::FLAGS | 4) === 15` was "always false" in a class whose subclass made it true. A
  private constant read through `static::` is mixed too: php gives a subclass's own value
  there, or an error, and PHPStan reports the access itself
  (`staticClassAccess.privateConstant`), a rule the checker does not have yet.
- **A docblock's word for a type is a class name in a declaration** (2026-11-16 for
  `integer`, `double` and `boolean`; 2026-11-17 for `scalar`, `numeric`, `number`, `noreturn`
  and `resource`). Where a type reaches PHP as written (a parameter, a return, a property, a
  constant), PHP reads these words as the names of classes, and every value fails the type.
  There the word is the class or the type alias of that name that an import or the namespace
  gives, in any letter case, and `P2001` where none does, with PHP's spelling of the type in
  the message (`int|float|string|bool` for `scalar`, `never` for `noreturn`; PHP declares no
  type for a resource). PHPStan reports the same as a class that does not exist. Where the
  emitter writes the type into a docblock (a type argument, a closure's signature, a tuple,
  an alias's right-hand side) the words are the types they mean, as PHPStan reads a docblock,
  unless an alias or a class of the name is in scope, which wins there too (roadmap D29).
- **A generic closure is refused until it is designed** (2026-11-17; `P1007`, design issue
  #28). The parser reads `fn<T>(T $x): T => $x` and `function<T>(…)`, and `generics.md` gives
  the closure's type parameters no meaning yet: the checker read the signature in the
  enclosing scope, where `T` was a class of the namespace, and the body in the closure's own.
  Such a closure is one finding at its type parameters, in every form the parser reads, and
  nothing else follows from the parameters, in a type position or as a class's name
  (`instanceof T`, `T::class`, `new T()`). `P1007` is a code for syntax whose meaning is not
  designed yet; `P1001` stays the code of what was removed. A generic function or method, or
  the closure with concrete types, says what such a closure could.
- **A narrowed type parameter is the parameter still** (2026-11-20; `generics.md` §3.2; not
  built yet, §10). A test does not change a value, so a value of `T` that a test narrowed is a
  value of `T`. Before this rule the checker made an intersection of it, `T&int`, `T&Row`,
  `T&null`, which was no `T`
  where one was expected: a false `P2202` at a `return $a` and a false `P2103` at an argument
  after `is_int($a)`, `$a instanceof Row` or `$a === null`. It took nothing away from a
  parameter either: after `!is_int($a)` under `T of list<int>|int` the value was the whole `T`,
  so an append to it was `P2302`, and a member after `$a !== null` under `T of ?Row` was
  `P2105`. Truthiness read a parameter as an object: `if ($a)` was `P2402`, "always true", under
  any `T`. PHPStan has none of these findings. An attempt to mend it in the lattice, with `X&T`
  a subtype of `T` and what is taken away written `T&rest`, was withdrawn: the first made the
  checker more lenient than PHPStan wherever it builds an intersection with a parameter and
  PHPStan has none, the second lost the parameter in every invariant position. The rule below is
  PHPStan's own, read from probes of PHPStan 2.3.4 (some 2,000 functions: a bound, a test, a
  branch, a place that holds the value to `T`), and it is decided where a value is narrowed, not
  where two types are compared.
  - *Three forms.* A value of a type parameter is the parameter as declared, `T`; the
    parameter with a narrower bound, `T of int`; or a meet, `T&Row`, the values of `T` that
    are a `Row`. The type says which, and its bound is in each form what the value is known
    to be. Whatever reads a parameter reads that bound: members, offsets, iteration, `?->`,
    truthiness, operators. So `$a->id` after `$a !== null` reads a `Row`, `?->` on a
    `T of ?Row` is no `P2307`, and `if ($a)` under `T of ?int` has two branches. A fourth
    outcome is no form: the test leaves a type without the parameter.
  - *Which test gives which* depends on the bound, and on whether the test takes a part of
    the bound away or meets it with a type.

    | The bound is | A part taken away: the false branch of a type test, `!== null`, `!== []`, `!== 'x'`, a truthy value, `> 0` | Met with a type: `is_*()`, `instanceof`, `=== null`, `=== 5`, `=== Suit::Hearts`, `in_array(…, true)`, a falsy value, an assert tag |
    |---|---|---|
    | several types: `list<int>\|int`, `?Row`, `int\|string` | `T of` the rest | `T of` the members met, each with the type: `T of int`, `T of Row`, `T of 5` |
    | one type: none, `mixed`, `object`, a class, an enum, `int`, `string`, `bool`, a list | `T of` the rest where the lattice can write it (`T of non-empty-list<int>`, `T of int<1, max>`), `T` where it cannot (`mixed` without `int`, a class without a subclass, an enum without a case) | `T&X`: `T&Row`, `T&int`, `T&5`, `T&Suit::Hearts` |
    | one array that is no list, a shape, `iterable` | the same | the array met, without `T`, where it is another array: `=== []`, `=== ['id' => 1]`, a falsy value, `array_is_list()`, `is_array()` on an iterable |

    A test that refines the one type a bound is, and names no other, is a meet:
    `count($a) > 0`, and a key found present by `array_key_exists()` or `isset()`, give
    `T&non-empty-array<K, V>` on a general array or a list. On a shape an entry found present
    is a narrower bound, `T of array{id: int, name: string}`, and a test of an entry's value
    leaves the shape without `T`. A value already narrowed is narrowed again by the form it
    has: `T of Animal`, what `!== null` leaves of `T of ?Animal`, has one type, so
    `instanceof Dog` makes it `T&Dog`, and a meet stays a meet. The other operand of an
    identity is narrowed by the same rule: `$x === $a` makes an `int $x` a `T of int` under
    `T of int|string`, leaves `$x = ['a' => 1]` what it was under `T of array<string, int>`,
    and makes a value that was written and is then found identical to a `T` a `T` again. A
    `switch` on the value and an identity of two values of `T` narrow nothing, and `==`
    narrows what it did (`== null`), by the same rule. A test spelled another way is the
    same test: `assert()`, an early return, `match (true)`, a ternary, `?? throw`,
    `@phpstan-assert`, a property or an offset as the path tested.
  - *Where PHPStan loses the parameter, the checker loses it too.* Each such case is a
    finding PHPStan draws on the compiled file, and the checker is never more lenient than
    PHPStan there (roadmap D33). Beside the arrays of the table there are two. Identity with
    `true`, also through `in_array($a, [true], true)`, under a bound of several types leaves
    `true`, where `false` keeps `T`. And a bound of several types narrowed to a callable, a
    `class-string` or a float literal alone is one PHPStan has no template type for: it
    forgets the bound, and the value is `T of mixed`, refused where `T` is expected
    (`return $a` after `$a !== null` under `T of callable|null`) and taken in an invariant
    position. None of this is true of the value, which is the one that was tested; it is
    what PHPStan 2.3.4 does, and the corpus holds each case. When a PHPStan release keeps the
    parameter there, the parity run names the line as the checker's alone, and the case goes.
  - *Subtyping.* A narrowed form is a `T` where the declared `T` is expected: returned,
    given as an argument, in `list<T>` or a covariant argument. But for the forgotten bound,
    that holds by how the form was made and asks nothing of the bounds. Against a narrowed
    form the bounds decide: `T` is no `T of int`, and `T of int` is a `T&int`. Against any
    other type a parameter is its bound, as before. In an invariant position, `Box<T>`, the
    parameter with a narrower bound is the parameter, whatever the bound, and a meet is not:
    `new Box($a)` is a `Box<T>` after `is_int($a)` under `T of list<int>|int`, and after
    `$a instanceof Row` under `T of object` it is a `Box<T&Row>`, which is none. That is
    PHPStan's rule, where two template types of one name and scope are one argument of an
    invariant parameter and an intersection is another type. Both halves are needed: the
    first is what the withdrawn attempt broke, the second is a finding PHPStan draws. Two
    narrowed forms are equal when they are the same form with equal bounds. The declared
    parameter is equal by its name alone, as before, so a bound that names its own parameter
    is never walked.
  - *Joins.* Where branches meet, each form is a member of the union, and the declared `T`
    absorbs the forms of its own parameter. After `if ($a instanceof Row) { … }` under
    `T of object` the value is `T`. After `if (is_int($a)) { … } else { … }` under
    `T of list<int>|int` it is `T of int|T of list<int>`: a `T` where one is expected, and
    no `T` in `Box<T>`, as in PHPStan. The ways a condition fails or holds are not branches:
    after `!(A && B)` and after `A || B`, a value that was the parameter with a bound of
    several types is the parameter with the union of the bounds its ways left, since PHPStan
    narrows it by the whole condition (`T of ''|null` after `!(is_string($a) && $a !== '')`
    under `T of ?string`).
  - *Inference.* A type argument inferred from a narrowed value is the form, with the one
    exception PHPStan makes where it generalizes a literal: `T of 5` gives `Box<int>`, the
    parameter lost.
  - *`class-string<T>`* follows its parameter: found a subclass by
    `is_a($c, Dog::class, true)` or `is_subclass_of()`, it is `class-string<T&Dog>`, and
    `new $c()` a `T&Dog`; found identical to `Dog::class` it is that literal, without `T`;
    and `$a::class === Dog::class` narrows `$a` as `instanceof` does.
  - *Printing.* In a message and in the editor's hover a form prints as what it is:
    `T of int`, `T&Row`, `T of int|T of list<int>`. The declared parameter prints `T`, as
    before. In a docblock the compiler writes from an inferred type (the `@var` of a lowered
    closure, `php-versions.md` §5.3) the narrower bound has no spelling and is written `T`,
    which is how PHPStan compares it there; a meet is written `T&\App\Row`, which PHPStan
    reads as the intersection it inferred itself. No declaration holds a narrowed form, so
    signatures, `@template` tags and erasure (`generics.md` §4.1) are untouched.
  - *Writes.* A write into a narrowed value is a write into what it is known to be, and the
    variable holds the array written afterwards, no longer `T`, as after a write into any
    value of a type parameter (`generics.md` §3.2). `$a[] = 1` after `!is_int($a)` under
    `T of list<int>|int` appends to a `list<int>`, and `return $a` is then `P2202` with the
    write named, where PHPStan reports it too. A write into `T&array`, what `is_array($a)`
    makes of an unbounded `T`, is the same. A property written on a narrowed object leaves
    the value the form it had.
  - *Stricter than PHPStan, as before the rule.* A general array declared non-empty and
    found identical to a constant array, where PHPStan keeps `array{a: 1}&T` and drops the
    parameter for the same bound once a test made it non-empty. Until 2026-12-05 a meet with
    a literal in an invariant position was one more: `new Box($a)` after `$a === 5` under
    `T of int` was a `Box<T&5>`, no `Box<T>`. An inferred type argument is generalised since
    ("An inferred type argument is generalised as PHPStan generalises it", below), and the
    meet `T&int` under `T of int` is `T`.
  - *Built in this order.* The rule on writes comes first: without it a narrowed value that
    is written stays `T`, and `return $a` after the write would pass where PHPStan reports
    it. The meet of `string` with `callable` is mended before the rest, since a bound is
    narrowed by the lattice's own meet and that one was `never` (`is_callable($s)` on a
    string was `P2402`, "always false") until 2026-11-27 ("`is_callable()` meets a string or
    an array as PHPStan does", above). Then the forms, with nothing producing them; what is
    taken away; what is met; the refinements, the readers of a bound, and `class-string<T>`.
    The corpus files are `narrowed-params.phn` (bounds, tests, and the places that hold a
    value to `T`), `narrowed-params-joins.phn` and `narrowed-params-writes.phn`, each branch
    holding a finding that would be missing were the branch dead, and each file held to
    PHPStan in both directions.
  - *Measured* on a prototype of the lattice change, since discarded, with the rule on
    writes under it. Two expectations of the checker corpus change, the two false findings
    that rule's table names: an append after `!is_int()`, and a written value found
    identical to a `T`. Of the probe lines that draw a false finding without the rule, over
    500 draw none; no line that PHPStan reports and the checker reported is passed; and the
    one finding added on a line PHPStan passes came from a reader the prototype had not
    adapted, a method looked up on each class of a bound that is an intersection. The six
    Tequila trees report what they did.
- **A division and a power are typed as PHPStan types them** (2026-11-26). A division or a
  power with a float operand is a float, as PHP computes it: `$f / 2` and `(float) $a / $b`
  were `int|float`, refused wherever an int is not coerced to a float. Of two plain ints,
  `$a / $b` and `$a ** $b` are PHPStan's *benevolent* `int|float`, which the lattice now marks
  and messages write `(int|float)`. Until then `$a ** $b` was an `int`, which no float the
  power may be was held against, and `$a / $b` an ordinary `int|float`, refused where an int
  is declared though PHPStan passes it.
  - *Accepted where one of its members is*: as an argument, a return, a property, and among
    the values of an array or a shape, each such union decided where the comparison reaches
    it. Not inside a class's type argument, which PHPStan holds as a template. *Held as an
    ordinary union where a type is held*, as a `@param-out` is.
  - *Where the mark goes* is PHPStan's. It stays through `+`, `-`, `*`, `**`, unary minus
    and the steps, beside a literal, a range or another such union; a division of it by a
    plain int, or of a plain int by it, is ordinary (`$total / $users / $days`). Where two
    ways meet and one holds an ordinary `int|float`, the union is ordinary. It stays through
    a template, a callback's return and a read through a reference, and a type parameter
    bounded by `int` or `float` is inferred as the member its bound takes.
  - *Written to a property PHP declares `int` or `float`*, the value is remembered as that
    member, as PHPStan remembers it. So that this draws no "always false", a type test of a
    property or an offset the function itself wrote or narrowed reports nothing until a call
    may have changed it, which is PHPStan's rule for any expression whose type its scope
    holds (`ImpossibleCheckTypeHelper::isSpecified`), and not about arithmetic alone.
  - *`abs()`, `pow()` and `array_sum()`* follow: the absolute value of the argument's type;
    a power as `**`; the sum of the values of an array written out, with `0` for one that may
    be empty.
  - *Where the checker differs.* It computes with no range, so a plain int divided by a
    literal or a range is an ordinary union here and benevolent in PHPStan (stricter). The
    other way it is more lenient, and known: where both operands are plain ints to the
    checker and ranges to PHPStan, as two results of `time()` are, the division is benevolent
    here and ordinary there; the way out is the ranges in the overlay, which `mb_strlen()`
    has since 2026-12-05 ("PHP's own functions keep what their argument's type says",
    below): `mb_strlen($a) / mb_strlen($b)` is the ordinary union to both, and
    `$n / mb_strlen($s)` of an `int $n` the stricter case above.
    A power with an exponent certainly below zero, and an int to a float exponent, stay the
    float PHP computes.
- **Arithmetic on int ranges computes a range that holds every value PHP gives** (2026-12-04;
  `P2202`, `P2201`, `P2402`, `P2305`). The lattice computed with a value it knew and with no
  range: a literal stepped was the next one, and a range stepped, added to or multiplied was a
  plain `int`. So a value a docblock gives a range lost it at the first operation: under
  `@param non-negative-int $count` over `int $count`, `$count++; return $count;` for a
  `non-negative-int` return was `P2202`, where PHPStan types the step `int<1, max>` and passes
  the return. The same held under `non-negative-int|null`, and the step of a property
  documented so was `P2201`. In the other direction, a range PHP guarantees decided nothing
  after an operation: `$n = count($xs) + 1; if ($n > 0)` passed, where PHPStan reports it
  always true.

  `+`, `-`, `*`, `%`, unary `-` and `+`, the steps and the compound assignments `+=`, `-=`, `*=`
  and `%=` over integers give the range PHPStan computes (`InitializerExprTypeResolver`, its
  `integerRangeMath` and `getModType`), case by case, and no range where PHPStan computes none:
  a range narrower than PHPStan's decides comparisons PHPStan leaves open, and the checker's
  type is no proof of an extra check (*What proves one*, above). One case is widened, the
  difference, where PHPStan's range leaves out values PHP gives: a type that leaves out a value
  PHP gives makes claims PHP does not bear out, whoever else makes them.
  - *A sum* is that of the bounds: `int<1, 5> + int<10, 20>` is `int<11, 25>`. An open bound
    stays open, `int<0, max> + 1` being `int<1, max>`, and a bound that passes the integers
    opens: `int<0, 100> + 9223372036854775800` is `int<9223372036854775800, max>`.
  - *A difference* holds both PHPStan's range and PHP's interval, from the least of the left
    operand less the greatest of the right to the greatest less the least, open where a bound
    is: `int<10, 20> - int<1, 5>` is `int<5, 19>` to both. PHPStan reads a single integer less a
    range with an open end as everything up to that integer, whichever end is open. That is
    PHP's interval for `5 - int<0, max>`, which stays `int<min, 5>`, and short of it otherwise:
    `5 - int<min, 0>` is 5 or more to PHP and `5 - int<-3, max>` reaches 8, so the union is
    `int` for the one and `int<min, 8>` for the other. After `$d = -count($xs); $e = 5 - $d;`,
    PHPStan reports `$e > 5` always false, where `php` gives 8 for three entries; here it is
    open. Where the left operand is one integer, PHP's interval reads an open end of the range
    as the platform's bound wherever the difference then stays inside the integers:
    `PHP_INT_MIN - int<min, 0>` is `int<min, 0>`, where the reading of everything up to
    `PHP_INT_MIN` had collapsed to `PHP_INT_MIN` alone, and `$min - $e <= 0` of
    `$min = PHP_INT_MIN` and `$e = -count($xs)` is still always true, as PHPStan has it. The
    union decides what PHPStan's range decides and PHP bears out, and nothing else.
  - *A product* multiplies the bounds, an open one counted as an infinity:
    `int<1, 5> * int<10, 20>` is `int<10, 100>`, and `int<0, max> * -2` is `int<min, 0>`. A
    product with 0, `null` or `false` is 0 whatever the other integer is.
  - *A remainder* has the sign of the dividend and stays below the largest divisor: `$i % 7` is
    `int<-6, 6>` for any int, and `count($xs) % 4` is `int<0, 3>`. Where the divisor has no
    bounds the result has the dividend's, `int<1, 5> % $i` being `int<0, 5>`. Two literals give
    what PHP computes, `-7 % 3` being -1.
  - *Unary `-`* is the product with -1, `-count($xs)` being `int<min, 0>`, and unary `+` is the
    range itself.
  - *A step and a compound assignment* are the operation they stand for: `int<0, 5>` stepped is
    `int<1, 6>`, and an `int<0, max>` is `int<2, max>` after `+= 2` and `int<0, 4>` after
    `%= 5`.
  - *`true`, `false` and `null`* are the 1, 0 and 0 PHP reads them as, and a `bool` is the two
    of them: `$b - 1` is `int<-1, 0>`. Where PHPStan keeps literals apart the lattice may write
    their range, the same values: `1|3` and 1 make `2|4` in both, `1|2` and 1 make PHPStan's
    `2|3`, written `int<2, 3>`.
  - *What stays `int`.* A sum, a difference or a product with a plain `int` on either side,
    member by member of a union (`int<1, 5> + $i`, `?int + 1`): PHPStan computes nothing with
    its `IntegerType`. A remainder by a divisor that may be 0 as one of a few values: 0 itself,
    a `bool`, `null` and `0|1` are an error to PHPStan, and since the lattice does not tell the
    literals `0|1` from the range `int<0, 1>`, a short range that holds 0 stays `int` with them,
    `int<0, 3>`; by a long one, `count()`'s `int<0, max>`, the remainder is a range to both. The
    negation of a union of two ranges. And a sum, a difference or a product with `PHP_INT_MAX`
    or `PHP_INT_MIN` written as an operand: PHPStan reads each constant as either of two values,
    the 32-bit one and the 64-bit one (`2147483647|9223372036854775807`), so that
    `PHP_INT_MAX - count($xs) % 4` is two ranges to it, and a range computed from the one value
    the checker reads would be narrower than PHPStan's. Held in a variable, a constant or the
    target of a compound assignment, the constant is its 64-bit value: after
    `$m = PHP_INT_MAX; $d = $m - count($xs) % 4;`, `$d` is
    `int<9223372036854775804, max>`, and `$d > 2147483647` is reported always true, which
    PHPStan leaves open and which holds of a 64-bit PHP alone (§10, "Whether the checker
    assumes a 64-bit PHP").
  - *What PHP guarantees of the result* is the same arithmetic on what PHP guarantees of the
    operands, as PHPStan computes the native type of an expression from the native types of its
    operands ("Docblock types are not certain", above, and its *What PHP guarantees of a value
    holds where it is passed on*). `count($xs) + 1`, `strlen($s) * 2` and `$i % 7` of an
    `int $i` are certain, and a comparison or a test of truthiness of each is decided.
    Arithmetic on a docblock's range gives a docblock's range, which decides nothing there or
    where it is passed on: under `@param int<0, max> $a` over `int $a`, `$d = $a + 1` is
    `int<1, max>`, and `$d > 0` is open, since a PHP caller may pass -1. A comparison of
    integers is decided by what PHP guarantees of both operands: `count($xs) + 1 > $a` is open,
    and `count($xs) + 1 > $i % 2 - 1` always true. What the operation alone settles is certain
    of a documented operand too, since PHP computes it of any int: `$a % 7` is below 7, and
    `$a * 0` is 0. A test narrows PHP's type of the result as it narrows the type ("A test
    narrows the type PHP guarantees", above), so that `if ($a > 0) { $a++; if ($a) … }` reports
    the inner test, as PHPStan does. A step and a compound assignment give the variable, the
    property, the static property or the offset the range computed member by member on PHP's
    types of the operands, `%=` included: after `$this->n = count($xs); $this->n++;`,
    `$this->n > 0` is always true.
  - *A nullable range.* `++` makes the `null` 1 beside the range's step: `int<5, max>|null`
    incremented is `1|int<6, max>`. `--` of a value that may be `null` is reported, as before
    (`P2301`), and its type keeps PHPStan's -1 beside the range decremented, PHPStan's range
    arithmetic reading the `null` as 0: `int<5, max>|null` decremented is `-1|int<4, max>`. PHP
    leaves the `null` as it is (`$v = null; $v--;` leaves `null`, with a warning), so PHP's type
    keeps it beside the rest decremented, and a test of `null` after the decrement decides
    nothing, however many there are. A test of null that fails takes the `null` from PHP's type
    of the value, a variable, a property, a static property or an offset alike, where that type
    holds a `null` the checker's does not: after `$this->n--;` on a `?int`, a second
    `$this->n === null` was called impossible, which `php` contradicts. Within a test that found
    the value not null, a test of null is still decided. PHPStan calls every test of null after
    the decrement impossible, which is untrue of PHP.
  - *Loops.* A loop's integers are generalised between passes as PHPStan generalises its back
    edges (`MutatingScope::generalizeType`): a bound that moved past the previous pass's opens,
    and the other one stays. `$i++` from 0 is `int<0, max>` in the loop and after it. The body
    of `for ($j = 0; $j < 10; $j++)` sees `int<0, 9>`, and a counter stepped down from 10
    `while ($k > 0)` is `int<1, 10>` at the top of the body. Where both bounds move, the counter
    is `int`. PHP's type of a variable is generalised beside its type, so that a counter that
    starts from a docblock's range, or is stepped by such a range, decides nothing. After a
    `while` the counter is what PHPStan has there: 10 after `while ($c < 10) { $c++; }`, and 0
    after the loop on `$k`. A loop is still left through its condition, whatever the ranges of
    the body say: after `while ($j < 3) { if ($j === 2) { return; } $j++; }` the code is
    reachable and `$j` is `int<3, max>`.

    After a `for` the integers are what PHPStan has there, the end of the body generalised with
    the step and the condition failing on it: `$j` above is `int<10, max>`, not the 10 of the
    last pass. Where the loop may not run at all, the value the counter started with is joined
    to that. PHPStan joins it as it is, unnarrowed by the condition that failed on it, so that
    after `for ($y = count($xs) - 1; $y >= 0; $y--)` the counter is `int` to it, though the
    loop is left only by its condition failing and `php` gives -1 for every list. The checker
    narrows the first value by the failing condition in one shape alone: a condition that is a
    single comparison by `<`, `<=`, `>` or `>=`, either way round, of a local variable to
    which no reference is taken with an integer literal, under a unary minus or not. Such a
    loop is left only where that comparison fails, and the comparison needs the type of no
    other expression, so `$y` is `int<min, -1>` after the loop above, and `$y >= 0` there is
    always false; the same holds of `for ($t = count($xs); $t > 0; $t--)` and of an inner
    `for ($c = $a; $c > 0; $c--)`. After a `break` the comparison did not fail, and nothing is
    claimed. Every other `for` is left as PHPStan leaves it, its counter's first value joined
    as it is: a bound that is a variable, a constant, a property, a call or arithmetic, whose
    range may be a docblock's or rest on a narrowing a docblock's range made; an identity
    (`!==`, `!=`); `in_array()`; an assignment in the condition; `&&`, `||` or a comma. Under
    `@param positive-int $n`, `for ($i = 0; $i < $n; $i++)` leaves `$i` `int<0, max>`, here
    and to PHPStan, and `$i > 0` after it open, since a PHP caller may pass 0. The shape is
    narrow on purpose: a bound of any other kind would need a proof that no docblock reaches
    its range, and none is at hand. The finding after such a loop is true and above PHPStan,
    and the loop's flow is no proof an extra check can rest on, so it stands in both modes and
    the parity run's table names its lines.
  - *New findings a project will meet*, each one PHPStan's too but for those on `PHP_INT_MAX`
    held in a variable and on the counter of a `for` counting down to a literal, above: a
    comparison or a test of truthiness of arithmetic on values PHP guarantees,
    `count($xs) + 1 > 0`, and of a variable stepped from one,
    `$c = count($xs); $c++; if ($c > 0)`, a nullable one too, after
    `$k = count($xs) ?: null; $k++;`; a test of a loop's counter that its range decides,
    `$j < 10` after the `for` above and `$c > 10` after the `while`; a test of a documented
    range that a comparison narrowed and an operation then moved, `if ($a) …` after
    `if ($a > 0) { $a++;`; the code after a condition so decided, which is `P2401`; and
    messages that name the range where they named `int`: a property documented `int<1, 5>`
    and stepped `does not accept int<2, 6>`. A static property's message names the type it
    is declared, as an instance property's does, and not the one a step left it. The findings
    that go away are those of a documented range stepped, added to or multiplied and then
    returned, passed or written where the range is declared.
  - *Where the checker still differs.* It types more widely than PHPStan what the rule does not
    compute: `/` and `**` of a range (`int<1, 5> ** 2` is `int`, and `int<1, 25>` to PHPStan),
    the shifts, the bitwise operators and `~`; an operand that holds a float or a numeric string
    beside the integers (of an `int<1, 5> $a`, `$a + ($c ? 1 : 2.5)` is `int|float`, and
    `2.5|int<2, 6>` to PHPStan); a remainder by a short range that holds 0 (`$i % int<0, 3>` is
    `int`, and `int<-2, 2>` to PHPStan), by a nullable range, by a float or by a numeric string;
    a range open below taken from a range (`int<1, 5> - int<min, 0>` is `int`, and `int<1, max>`
    to PHPStan); and a range with an open end taken from literals the lattice writes as a range
    (`1|2` less an `int<0, max>` is `int`, and `int<min, 2>` to PHPStan). Operands whose result
    may pass the integers are computed pair by pair, as before: `int|float` where some results
    pass (`int<1, 5> + 9223372036854775805`, which PHPStan opens to
    `int<9223372036854775806, max>`), and the float PHP computes where all do
    (`int<1, 5> + 9223372036854775807`, an `int` to PHPStan). A remainder, or a `%=`, by 0, a
    `bool`, `null` or `0|1` is PHPStan's error type and a finding of its own there
    (`binaryOp.invalid`, `assignOp.invalid`), and an `int` with no finding here. The `@var` tag
    is not held to a range computed from PHP's own functions, `@var int` over `count($xs) + 1`,
    where PHPStan reports it (`varTag.nativeType`). The negation of a union of two ranges is
    `int` here and the union unchanged to PHPStan, which is no negation: passed where a
    `positive-int` is wanted it is reported here alone, as before. In a loop, a counter that
    moves at both bounds is `int`, where PHPStan may keep a pass's range: of one that starts at
    1 or -1 and is stepped up or down by 1 in each of nine passes it has `int<-5, 5>`, which
    `php` does not bear out. One stepped by more than 1 is the range from its start, `int<0, 9>`
    in `for ($e = 0; $e < 10; $e += 3)`, where PHPStan keeps the start apart, `0|int<3, 9>`. A
    `foreach` over a literal array is not unrolled: a counter stepped in it is `int<1, max>`
    after the loop, and the number of entries to PHPStan. The other way, a counter held below an
    int by the loop's condition, `while ($i < $n)`, is `int<0, 9223372036854775806>` in the body
    and `int<0, max>` to PHPStan; and after the `while` that returns at 2 above, PHPStan's type
    of `$j` is `never`, though it reports nothing there.

    Three differences are PHPStan's claims that PHP does not bear out, which the parity run's
    list names on their lines (`allowAt`): `$e > 5` and `$e <= 5` of the difference above,
    always false and always true to PHPStan; `5 - (count($xs) - 3) > 5`, always false to
    PHPStan, where `php` gives 8 for an empty list; and a test of null after the decrement of
    a nullable property or static property, impossible to PHPStan. The checker leaves each
    open. A fourth is the checker's and true: the counter after a `for` counting down to a
    literal, above.

    Three claims untrue of PHP are still made, as PHPStan makes them (§10, "Arithmetic on an int
    range"). A test of null after `if ($this->n !== null) { … }`, following the decrement of a
    `?int` property, is called impossible, where `php` finds the property null. After
    `$i = 20; while ($i > $n) { $i--; }` under `@param int<5, 10> $n`, `$i <= 10` is always
    true, here and to PHPStan, which narrows the native type by the docblock's range; `php`
    gives 12 for `$n = 12`. So is a test of a certain value inside `if ($i >= $n)`.

    And the union gives up a family of true claims that PHPStan makes: a comparison of a
    difference whose left operand is the platform's least integer, or a literal beside it, held
    in a variable, a constant or the target of `-=`, less a range with an open end. Of
    `$min = PHP_INT_MIN;` and `$e = -count($xs)`, `$min - $e < 0`, `=== 0` and `>= 0` are open,
    and so are `$min - (3 - count($xs)) < 0`, `$min - (count($xs) + 3) < 0` and
    `$w = PHP_INT_MIN + 1; $w -= -count($xs); $w < 1`, and the same through
    `const LMIN = -9223372036854775807 - 1;`. Following PHPStan's reading of a difference, the
    checker made them through the single value that everything up to `PHP_INT_MIN` collapsed to,
    a type that leaves out what `php` gives in other cases (`PHP_INT_MIN - $d` of a `$d` that is
    `int<min, 0>` is 0 for `$d = PHP_INT_MIN`); PHPStan makes them through its reading of the
    constant as `-9223372036854775808|-2147483648`, which leaves the result
    `int<min, -2147483648>`. Here the result holds PHP's interval, `int<min, 0>` and wider, and
    `-count($xs)` is `int<min, 0>`, as PHPStan has it, `PHP_INT_MIN` among its values, so none
    is decided.
  Measured on a generated table of 3,784 rows, `+`, `-`, `*` and `%` as an expression and as a
  compound assignment, unary `-` and `+`, `++` and `--`, over every pair of operand kinds, each
  from a docblock's range and from one PHP guarantees, against the least and greatest int `php`
  computes: no type the checker prints leaves out an int `php` gives, where 72 did with
  PHPStan's reading of a difference and 76 of PHPStan's do. The corpus file is
  `int-range-arithmetic.phn`, plain PHP held to PHPStan as written, both ways; `steps.phn` no
  longer lists three false findings, and the parity run's table no longer names them. The six
  dogfood trees report what they did.
- **PHP's own functions keep what their argument's type says** (2026-12-05; `P2202`, `P2103`,
  `P2402`). A call of one of PHP's string, length, count and random functions was typed by its
  signature, so what its argument's type said was lost at the call: under
  `@param non-empty-list<string> $names`, `return count($names);` for an `int<1, max>` return
  was `P2202`, where PHPStan's return type extensions type the call `int<1, max>` and pass the
  return. The same held of `random_int(1, 6)` returned as an `int<1, 6>`, of `strlen()` of a
  non-empty string and of `strtolower($s)` returned as a `lowercase-string`. Such a call keeps
  what its argument's type says, read from the types the call was checked with, under three
  rules.
  - *`php` is the oracle over PHPStan.* A rule is PHPStan's extension where `php` bears its
    claim out, and the narrower one where it does not: a type that leaves out a value PHP gives
    makes claims PHP does not bear out, whoever else makes them, as for a difference of ranges
    (above). PHPStan calls non-empty what PHP may give as `''`: `substr($s, -1, $length)` of a
    non-empty string (`substr('a', -1, 0)`), `str_replace(['a', 'b'], ['x'], $s)`, which
    replaces with `''` where the replacements run out, `implode(',', $parts)` of a non-empty
    list (`implode(',', [''])`), `escapeshellcmd("\x80")`,
    `htmlspecialchars("\x80", ENT_IGNORE | ENT_SUBSTITUTE)` and `preg_replace()` of a non-empty
    subject and replacement (`preg_replace('/(x?)a/', '$1', 'a')`). It calls numeric what is no
    number (`trim('1', ' ..~')` is `''`, `str_repeat(' 1', 2)` is `' 1 1'`,
    `mb_convert_kana('1', 'N')` is `'１'`) and lowercase what is not (`sprintf('%e', '1e400')`
    is `'INF'`; `md5($s, true)` may hold any byte). Each of these keeps what it kept before the
    rule, and the `mb_` functions are held the same way (below).
  - *For now, never more than PHPStan gives for the same call.* This is a limit of the rule as
    it is built and no principle of the checker: what the checker knows of a value is held to
    `php` alone, and the two mechanisms that make the limit necessary are to be changed at
    their root (roadmap D35; "PHPStan is the output's analyser, and no ceiling on the checker",
    below). Until then, a type narrower than PHPStan's is taken where PHPStan refuses its
    own, which makes the checker more lenient than PHPStan there, and inferred as the type
    argument of a `new` or a generic call it is held invariant, which makes it stricter
    elsewhere: a call typed
    `non-empty-string` where PHPStan has `string` makes `new Box(…)` of it a
    `Box<non-empty-string>`, refused where a `Box<string>` is declared and PHPStan passes the
    `Box<string>` it infers. Where PHPStan prints a
    call's values one by one, `sprintf('%d', 5)` or `strval($i)` of an `int<1, 3>`, the checker
    prints them too, so that a type argument inferred of them generalises to the string
    PHPStan's does. Where PHPStan's claim is untrue, nothing is kept in its place:
    `mb_substr('Hello World', 0, 1, 'UTF-8')` is `'Hello World'` to PHPStan, which reads the
    length of a call of three arguments alone, `'H'` to `php`, and `string` here.
  - *A result is non-empty, or numeric, only where `php` never returns `'0'`*: two bytes at
    least, a byte other than `'0'` written into it, a range of ints that holds no 0, or where
    the call was typed non-empty before the rule. The lattice reads a declared
    `non-falsy-string` as a `non-empty-string` ("`is_callable()` meets a string or an array as
    PHPStan does", above), so a rule that typed `strtolower($s)` of a non-empty string
    non-empty would take it where a `non-falsy-string` is declared, which PHPStan refuses and
    PHP does not bear out: `strtolower('0')` is `'0'`, and falsy. The case functions,
    `strrev()`, `substr()` from the end, the replacements, the escapes and the decoders, `%s`
    and `%d` formats, `strval()`, `chr()` and `json_encode()` may each give `'0'`
    (`substr('10', -1)`, `urldecode('%30')`, `sprintf('%d', 0)`, `chr(48)`, `json_encode(0)`),
    and keep no non-emptiness of an argument that is no literal until `non-falsy-string` is a
    type of its own (§10): returned where a `non-empty-string` is declared, `strtolower($s)` of
    a non-empty string is `P2202` as before, now as a `lowercase-string`. PHPStan's claim of
    non-emptiness is true there; `'0'` among the values is what the lattice cannot tell apart.

  What each family keeps, in short; the conditions are in `internal/checker/keeps.go`, and the
  cases, both ways, in the corpus file named at the end:

  | Functions | What the result keeps |
  |---|---|
  | `strlen()`, `count()`, `sizeof()` | `int<1, max>` of a non-empty string or array; `count()` of a shape its entries |
  | `random_int()`, `mt_rand()`, `rand()` | the range between the arguments' bounds; `mt_rand()` and `rand()` of no argument `int<0, max>` |
  | `array_sum()`; `array_key_first()`, `array_key_last()` | `int<1, max>` of a non-empty array of positive ints, `int<min, 0>` where none is positive; `int<0, max>` of a list |
  | `strtolower()` | a `lowercase-string` of any string |
  | `lcfirst()`, the trims, `substr()`, `strrev()`, `str_shuffle()`, `str_repeat()`, `str_pad()`, the replacements, `implode()`, `sprintf()` | a `lowercase-string` where all that goes into the result is one; `str_pad()` and `str_repeat()` a `literal-string` of literals |
  | `str_repeat()`, `str_pad()`, the replacements | non-empty where the result has two bytes or more, or a byte written in that is no `'0'` |
  | `sprintf()`, `vsprintf()` of a format known at the call | read as PHP reads it (below); non-empty where it prints text other than `'0'`, or pads to a width of 2 or more; one `%d` or `%u` a `numeric-string` of a range that holds no 0 |
  | `base64_encode()`, `bin2hex()`, `escapeshellarg()` | non-empty of a non-empty string: two bytes at least |
  | the escapes and encodings, the case functions, the decoders, `dirname()` | non-empty of a literal from which no `'0'` can come |
  | `date()` | non-empty of a format of two characters or more |
  | `chr()`, `json_encode()` | non-empty by an allow-list (below) |
  | `strval()`, `intval()` | a string's refinements but non-emptiness; an int as `(string)` writes it, where its range holds no 0 |
  | the `mb_` functions | where the call names UTF-8 alone (below) |
  | `mb_strlen()`, `uniqid()`, `md5()`, `sha1()`, `hash()` | the overlay declares what PHPStan's function map has: `int<0, max>`; non-empty; a hexadecimal digest a `non-empty-lowercase-string` |

  - *`chr()` and `json_encode()` by an allow-list.* PHPStan calls both non-empty of any argument,
    and each may give `'0'`: `chr()` takes its argument modulo 256, deprecated outside 0 to 255
    since PHP 8.5 and wrapped still, so `chr(-208)` and `chr(304)` are `'0'` as `chr(48)` is; and
    a flag may make a string a number, `json_encode('0', JSON_NUMERIC_CHECK)` being `'0'`. A
    list of what is known to give no `'0'`, and not of what gives it, leaves a flag or a value
    nobody ran keeping nothing. `chr()` is non-empty of ranges whose bounds are written, each of
    fewer than 256 values, none of them 48 modulo 256. `json_encode()` is non-empty, or
    `false`, of a string, an array, a bool, `null` or an int that is not 0, where its arguments
    come in order, its flags are 0 or written out, joined by `|`, from those run under `php`
    (the `JSON_HEX_*` flags, `JSON_FORCE_OBJECT`, `JSON_PRETTY_PRINT`, the `JSON_UNESCAPED_*`
    flags, `JSON_PRESERVE_ZERO_FRACTION`, the `JSON_INVALID_UTF8_*` flags and
    `JSON_THROW_ON_ERROR`), and its depth is a positive number written out.
  - *A printf format is read as PHP reads it*: an argument number and `$`, the flags `-`, `+`,
    space, `0` and `'` with the padding character after it, a width or `*`, a precision or `*`,
    an `l`, the conversion. The `x` of `"%'xs"` pads, and `sprintf("%'xs", '')` is `''`, which
    was read as text around a conversion and so as a non-empty result; `%c` takes no width,
    and `sprintf('%2c', 48)` is `'0'`. A format of one `%s` and no flag, `'%5s'`, is the
    value's type, as PHPStan reads it; a format PHP refuses is read as before.
  - *A literal is folded where PHPStan folds it, byte for byte as PHP does*: `strrev()`,
    `str_repeat()` to a result of fewer than 100 bytes and `strlen()` of any bytes; the case
    functions, `ucwords()`, `substr()` of literal bounds and the trims of a literal of valid
    UTF-8, as PHPStan folds them only then; `sprintf()` of values known one by one, literals
    and ranges of 129 ints at most, and `strval()` of such a range, printed as `php` prints
    them. A conversion that gives `'0'`, `strtolower('0')`, is the signature's `string`. A
    call with a named or a spread argument, and a function passed as a callable, is typed by
    its signature.
  - *An `mb_` function keeps something only where the call names UTF-8* (`'UTF-8'` or
    `'UTF8'`, in any case), and then of a literal: one of ASCII is converted as the function
    without `mb_` converts it, `mb_substr()` with no length or a `null` one, and `mb_strlen()`
    counts the characters of a literal of valid UTF-8 and is `int<1, max>` of a non-empty
    string. Nothing is kept of a call that names no encoding, `null` or another one, nor of a
    string that is no literal. mbstring's default encoding is whatever the program sets
    (`mb_internal_encoding()`, `mbstring.internal_encoding`, `default_charset`), and each
    encoding it lists may be set: `mb_strtolower('+')` is `''` in UTF-7, `mb_strlen('a')` is 0
    in UCS-4, `mb_strtolower('AB')` is `'AB'` in UTF-16. In UTF-8 a byte that is no UTF-8
    becomes what `mb_substitute_character()` says, another setting of the program: after
    `mb_substitute_character('none')`, `mb_strtolower("\x80", 'UTF-8')` is `''`, and after
    `mb_substitute_character(0x41)` it is `'A'`. A literal of valid UTF-8 holds no such byte.
    PHPStan reads every such call in UTF-8 with the default substitute.
  - *A `lowercase-string` is one PHP's `strtolower()` leaves as it is*, which since PHP 8.2
    changes `A` to `Z` alone: `'Énergie'` is one, as PHPStan reads the type. The lattice tested
    a literal by Unicode lower case before, and with `strtolower()` giving a `lowercase-string`,
    `$l === 'Énergie'` would have narrowed `$l` to nothing and passed whatever its branch did.
  - *What PHP guarantees of the call* is its declared type, the overlay's range where it
    documents one ("Docblock types are not certain", *What PHP guarantees a call of its own
    function returns*, above). A refinement kept here is the checker's reading of the call, as
    a docblock's is, and decides no comparison or test: `strtolower($s) === ''` of a non-empty
    string and `strlen('abc') === 3` are open, as to PHPStan, which types the call natively by
    its signature. `mb_strlen()`'s `int<0, max>` is a range of the overlay and decides.
  - *A string type prints each refinement it has*, joined as PHPStan joins them:
    `str_pad('x', $n)` is `literal-string&lowercase-string&non-empty-string`, where a message
    named one of them.
  - *The arguments are read as the call was checked with them*, not typed again at each call
    around them, so that a chain of such calls is typed once: 24 nested calls of `implode()`
    took 71 s and take 0.4 s.
  - *New findings a project will meet*, each PHPStan's too on the same line, with `P2401` for
    the code a condition so decided rules out: `mb_strlen($s) < 0`, always false whatever the
    encoding; a test made certain by an earlier one where the call's type is now a literal or
    a refinement (after `$v = str_repeat($s, 0); if ($v === '') { … }`, `if (!$v)` is always
    true); a format read as PHP reads it where text was read in it before, `sprintf("%'xs", $s)`
    and `sprintf('%ls', $s)` of a `string $s` returned where a `non-empty-string` is declared;
    a type argument inferred of a kept refinement, `takesStringBox(new Box(strtolower($s)))`
    of a parameter declared `Box<string>`, which is
    `expects Box<string>, Box<lowercase-string> given`; and messages that name the refined
    type, `returns lowercase-string`. One more is the checker's
    alone, and true: `$n / mb_strlen($s)` of an `int $n` is the ordinary `int|float` now that
    `mb_strlen()` is a range ("A division and a power are typed as PHPStan types them",
    above), reported where an `int` is returned, as `$n / strlen($s)` was, where PHPStan has
    the benevolent union; `php` throws a `TypeError` returning `1 / mb_strlen('ab')` as an int.
    The findings that go away are the results returned, passed or assigned where the
    refinement they keep is declared, and, where a `non-falsy-string` is declared, results
    that are never `'0'`, which PHPStan refuses as a `non-empty-string` and which were refused
    as a `string`: `str_repeat($s, 2)`, `str_pad($s, 2)`, `base64_encode($s)`, `chr(65)`,
    `json_encode([$i], JSON_THROW_ON_ERROR)`, `sprintf('%d', $i)` of an int with no 0.
  - *A true claim given up.* Of `$n = strlen($s); if ($n === 0) { return; } if ($n < 1) { … }`
    under a documented `non-empty-string`, the second test was reported always false, which is
    true. With `strlen()` of it an `int<1, max>`, the first test is decided by the docblock
    alone, and as with any value a docblock refines it narrows nothing of PHP's own type, so
    the second is decided neither, as by PHPStan. The same holds of `count()` of a documented
    non-empty list.
  The corpus file is `php-functions-keep-refinements.phn`, plain PHP held to PHPStan as
  written, both ways; its four returns of a result PHPStan calls non-empty and PHP may not
  give, and one of an `mb_` function, are named in the parity run's table with why. On a
  generated table of 1,557 cases, 213 calls on every kind of argument their parameters take,
  the types printed as PHPStan prints them went from 665 to 986, and the lines only the
  checker reports from 902 to 656; every return the rule stops reporting was run under `php`
  and was a false finding, and no type is narrower than PHPStan's but the six of `max()` it
  gave before. The six dogfood trees report what they did; of the libraries read as Phaenon
  trees, nine findings go away, each untrue, and none is added.
- **An object given to a call with side effects is forgotten** (2026-11-26). An object passed
  to a function or a method that may change it comes back with what the flow knew of it
  forgotten, as PHPStan forgets it. Until then the checker forgot `$this`'s members after a
  method call on it and the method-call paths under an argument, and kept an argument's
  properties: after `$o->s = 'x'; mutate($o);` a comparison of `$o->s` with `'y'` was `P2305`,
  "always false", and after `if ($o->ref !== null) { log($o); }` the property was still no
  `null`, where PHPStan reports its use.
  - *A callee has side effects* where PHPStan says so: a function or method declared or
    documented to return `void`; one tagged `@phpstan-impure` or `@impure`, and not Psalm's
    `@psalm-impure`, which PHPStan does not read; and a function or method of
    PHP's own that PHPStan lists with side effects though it returns a value
    (`get_object_vars()`, `array_push()`, `DateTime::modify()`), embedded as
    `stdlib/sideeffects.txt` from PHPStan's `functionMetadata.php`. A callee that returns a
    value and has no tag forgets nothing, nor does a constructor, a method returning `$this`
    or `static` (a fluent setter), a closure or callable held in a variable, or a first-class
    callable.
  - *Forgotten* is everything under the argument: its properties, the paths under them, its
    offsets and the method calls on it. `$this` given also forgets the static properties
    read through `self`, `static` and `parent`.
  - *Kept* are the argument's own type and nullability, its readonly properties, and the
    paths beside it: `consumeItem($o->item)` forgets `$o->item->name` and keeps `$o->state`.
    An argument passed by reference, spread or held in an array forgets nothing this way,
    and an alias of the object is not followed, as PHPStan follows none.
  - *Where the checker differs*: a closure whose `use ($o)` body writes a property, then
    called, forgets in PHPStan and not here; a static property of the own class reached by
    its class name is kept when `$this` is given, where PHPStan forgets it; a readonly
    property deeper than the argument, and an argument of a class the checker does not know,
    are forgotten where PHPStan keeps them.
  The corpus cases are in `call-invalidation.phn`. None of the dogfood trees uses a narrowed
  property after handing its object to a `void` callee.
- **A method that writes a property takes its certainty** (2026-12-05; `P2305`, `P2402`,
  `P2306`, `P2212`). A call of a method that returns a value was read as writing nothing of
  its object, as PHPStan reads it, forgetting `$this` after a `void` or impure callee alone
  (above), so a test of a property the method writes was decided by what was assigned before
  the call. Symfony Yaml's `Parser` sets `$this->currentLineNb = -1` and loops on
  `while ($this->moveToNextLine())`, a method that steps the property and returns a `bool`;
  `if (0 === $this->currentLineNb)` in the loop was `P2305`, "always false", in PHPStan as
  well. Routing's `UrlMatcher`, DependencyInjection's `InlineServiceDefinitionsPass` and
  HttpFoundation's `StrictSessionHandler` drew the same claim of a property that a method
  they call fills or clears. A call of a method on the same object or class now takes away
  what the flow had decided of each property the method writes, as far as its writes can
  change it.
  - *The calls* are `$this->m()`, `$this?->m()`, `self::m()`, `static::m()` and
    `parent::m()`, resolved to a method as the checker resolves the call, and a call whose
    result an earlier test remembers (`if (!$this->next()) { return; } … while
    ($this->next())`), which runs all the same.
  - *A write* is one of the method's body to a property of `$this` or to a static property:
    `=`, a compound assignment, `++` and `--`, a destructuring, a `foreach` target, a write at
    an offset or to a property under it, `unset()`, a reference taken (`&$this->p`), and the
    property given to a parameter taken by reference, of PHP's functions and the project's,
    of a constructor, of a static method named on its class, of a method called on `$this`,
    `self`, `static` or `parent`. A static property and a private one are the declaring
    class's, any other is known by its name: a parent's private `$x` is not the child's.
  - *Through calls* a method writes what the methods it calls on `$this`, `self`, `static`
    or `parent` write, read in the class the call runs for: `$this->hook()` in a parent's
    method is the subclass's `hook()`, and a private method called in the class that
    declares it is that class's. A trait's method is read in each class that uses it, and so
    is a call in a trait's body. Methods that call each other are read together, a strongly
    connected component at a time, so that what a method writes does not depend on the order
    of the methods, the classes or the files. A method's summary, one per class it is read
    in, holds each property and how far the method writes it; it holds no object paths, no
    parameters' properties and no aliases.
  - *A generator method writes nothing at the call*: its body runs when it is iterated.
  - *Taken away*, of every path under a property written, are PHP's narrowed type, which
    joins the type the declaration gives ("A test narrows the type PHP guarantees", above),
    and what a test of its truthiness found ("What a test of truthiness found is kept",
    above); of the property itself, the same where the method writes the property itself.
    *Kept* are the type the checker reads the value as and everything remembered elsewhere:
    variables, conditions remembered in a variable, other properties, the remembered result
    of a call. The call takes certainty, never the type that is read. A diagnostic that
    calls a test impossible needs PHP's type to agree ("Docblock types are not certain",
    above), so taking that type away is enough to leave the test open; a type widened to the
    declaration at each call reports a `possibly null` where nothing wrote null, and a
    condition remembered in a variable, dropped, changes the types read wherever the
    variable is tested.
  - *A write under the property leaves what it cannot change.* A write at a key, an append
    and a write to a member of the object it holds keep the object the one it was, so
    `=== null` stays decided, and an array that was not empty not empty. The array stays a
    list where only appends and `sort()`, `rsort()`, `usort()`, `shuffle()`, `array_push()`,
    `array_unshift()` and `array_walk()` write it; `asort()`, `ksort()` and their kin keep it
    not empty only, each checked with php on a list, a map and the empty array. An `unset()`
    under the property keeps the object and not the non-emptiness.
  - *A `@var` tag* on a value read from the property after the call is held to what the call
    left of its PHP type (`P2212`), and the finding names that type: after
    `$this->x = 0; $this->setX();`, `/** @var string $b */ $b = $this->x;` is "not a subtype
    of the assigned int", where it named `0` before.
  - *A method the checker does not know* is read as writing nothing, as before. What else is
    not followed, and the true claims the rule gives up, are in §10 ("What a call on its own
    object does not follow").
  PHPStan decides such a test by what it knew before the call; the parity run's allow-list
  names those lines with the reason. The corpus file is `method-writes-take-certainty.phn`,
  each case both ways. Seven false findings of the Symfony libraries above are gone, and the
  dogfood trees report what they did.
- **A function's body is held to its `@param-out` types** (2026-11-26; `P2213`). A by-reference
  parameter documented `@param-out T` is held to `T` inside its own function or method, as
  PHPStan holds it (`paramOut.type`); until then the checker read the tag at a call alone, as
  the type the argument holds afterwards.
  - *Every write must leave a `T`*, and is reported where it is made: an assignment, compound
    or by reference, a write to an offset and an `unset()` of one, a destructuring, a
    `foreach`, a step, and an argument passed by reference to a callee that writes it. A sort
    of PHP's own that keeps the keys writes the array back as PHPStan types it, a list
    becoming an array of `int<0, max>` keys. A write into a value of a type parameter bounded
    by an array leaves the array written (`generics.md` §3.2), so an append to a `T of
    list<int>` documented `@param-out T` is reported: the tag to write is the bound.
    The variable of a `catch` that is reached is a write as well. A variadic parameter is
    held by the values of the array it holds, since its type describes one argument; where
    it holds anything but an array its references are gone, and nothing is held.
  - *Where the body ends*, a parameter that may still hold the value it was passed must hold a
    `T`. The places are PHPStan's: the last statement, or, when that is an `if`, the last
    statement of each branch, and the `if` itself when it has no `else`. A statement after
    which the body cannot go on, a `switch`, a `try` or a loop whose every way returns, is
    held at the returns inside it, and what a `finally` block writes counts at each of them.
    A parameter written on every way to the end is not checked there again: one mistake, one
    finding.
  - *Not held*, because PHPStan does not hold them: a `return` before the last statement
    anywhere else, and the bodies of closures and arrow functions.
  - *Handed over unchecked*: a parameter a reference is taken to, or that is `static` or
    `global`, and one passed to `settype()` or, where it may hold an object or a resource, to
    a function of PHP's own with side effects that reads it, which PHPStan forgets as well.
    Any other function of PHP's own writes what its `@param-out` says, held to the tag at the
    call, or reads the parameter and writes nothing ("What PHP's own functions write",
    below).
  - *Inherited* (2026-11-26). A by-reference parameter whose own docblock has no `@param-out`
    takes the tag of the method it overrides, as PHPStan merges one docblock into another:
    from one declaration, the one PHPStan takes the docblock from (the first that has a
    docblock, its own or an inherited one, of the method in the parent's table, then of the
    class's immediate interfaces, then an abstract trait method), so that a parent whose
    docblock lacks the tag passes on none though an interface beside it has one; tag by tag,
    a docblock of the override's own keeping the tag of a parameter it does not document with
    `@param-out`; by position, a renamed parameter taking the tag and the subject of a
    conditional type renamed with it (a constructor's by name); the parent's type parameters
    mapped through `@extends` and `@implements`. The override's body is held to the inherited
    tag, the finding naming the declaration whose docblock has it, and a call through the
    override reads the tag's type. How `@param` is inherited does not change. A trait's body
    is held to the trait's own tags alone (§10).
  The corpus file is `param-out-body.phn`, each form held to PHPStan in both directions; the
  parity run names the lines where PHPStan reports the value passed in for a statement every
  way out of which writes the parameter. None of the dogfood trees documents `@param-out`.
- **What PHP's own functions write** (2026-11-26). A by-reference argument of a function of
  PHP's own holds, once the call returns, what PHPStan 2.3.4 leaves in it, for a caller
  anywhere and not only in a body held to a `@param-out`. Until then it kept the type it had,
  but for the twenty parameters the overlay had tagged: after `parse_str($s, $out)` a caller
  read whatever `$out` held before. PHPStan's signature map has two kinds of by-reference
  parameter, and the checker follows it for each of the 213 in the stubs.
  - *One that creates its variable* carries a `@param-out` in the overlay
    (`stdlib/overlay/writes.php`): the type of PHPStan's stub or of its extension, and
    `mixed` where it has neither, whatever PHP is known to write there. `mixed` is the
    oracle's answer, and a narrower tag would pass code PHPStan reports; the overlay takes a
    better type when PHPStan does.
  - *One the function reads* is no write: the argument keeps its type. Where PHPStan writes
    it back all the same, so does the checker. `sort()`, `rsort()`, `usort()` and `shuffle()`
    leave a list, non-empty where the array was. The sorts that keep the keys leave them, a
    list's as `int<0, max>`. `array_pop()` and `array_shift()` keep the keys, and take the
    last or the first entry from a shape. `array_splice()` leaves what PHPStan's
    `spliceArray()` makes of the array, but for an offset or a length past the end, which it
    reads as PHP does. `array_walk()` with a closure that takes the value by reference
    leaves the values the closure leaves where it returns, ends or stops, as PHPStan gathers
    them: a throw inside a `try` is no such place, and each is taken after the `finally`
    blocks it leaves through.
  - *One that prefers a reference* (2026-11-27; `P2112`) is by reference for a variable and
    by value for anything else. php-src's stub tags both parameters of `array_multisort()`
    `@prefer-ref`: PHP passes a variable by reference and any other argument, a constant, a
    literal or a call's result, by value and without a notice, which is how the function
    takes its arrays and, between them, the sort orders and flags. The checker read the
    parameters as by reference alone, and `array_multisort($data, SORT_DESC, $rows)` was
    `P2112`. The tag is read into the parameter. An argument bound to such a parameter goes by
    reference where it is a variable, a property, a static property or an offset outside a
    nullsafe chain, and by value otherwise; the left side of `|>` is a value there, which PHP
    passes without the `Error` a parameter by reference alone raises. A value is held to the
    parameter's type, as PHPStan holds every argument of `array_multisort()`, whose function
    map has the parameters by value: `array_multisort($data, 'desc')` is `P2103`. A variable
    keeps its type after the call, as before. The closure that `array_multisort(...)` makes
    keeps the parameters as PHP declares them, so a call of it takes a value too. `extract()`
    is the other function with such a parameter; FFI's static methods prefer a reference for
    parameters declared by value, which changes nothing for them. A parameter by reference
    alone, `sort()`'s, still needs a variable. The corpus file is `prefer-ref.phn`.
  - *Through a closure* (2026-11-27), a call leaves what PHPStan reads from the closure's
    parameter alone, since a closure has no reflection of its callee to PHPStan. A call of a
    closure value retyped a variable passed by reference to the parameter's declared type:
    after `$sort = sort(...); $sort($xs);` a `list<int>` was an `array<int>`, and a later use
    a false `P2103`. The parameters of a closure's type now carry what PHPStan reads from
    them. A by-reference parameter of PHP's own that reads its argument, as PHPStan's function
    map has it (a sort, `end()`, `array_splice()`), leaves the argument as it was, where a
    direct call of the function leaves what it always did; `Closure::fromCallable('sort')` is
    read as `sort(...)` is. One made from a declaration documented `@param-out` leaves the
    tag's type, so a use that wants the type from before the call is reported, as PHPStan
    reports it. Any other keeps what a call of the closure left before, the parameter's type,
    where PHPStan leaves `mixed`: the checker is the more lenient on a later use. It is left
    so because PHPStan types the operands of an expression in the scope from before it, so
    that `$f($o) . $o` reads the old `$o`, and a `mixed` written back would be reported
    there, where PHPStan passes. A tag that names a type parameter of the callee is left so
    too. In a message a union is written with each spelling once, so that two closures of
    one signature that differ only in what a by-reference parameter leaves are not printed
    twice. The corpus file is `callable-by-reference.phn`.
  - *What `preg_match()` writes* is a list where the pattern is known at the call and names
    no group, under flags known there: PHP numbers the groups without a gap. A named group
    and a backtracking verb that carries a name, which adds the key `'MARK'`, keep the keys
    `int|string`. Until 2026-11-27 so did a pattern that might hold an escape the checker
    had not decoded, and a constant's backreference, `'/(\d)\1/'`, was taken for one; the
    pattern is now the value PHP gives the literal ("A string literal's type holds the value
    PHP gives it", above), and that guard is gone.
    PHPStan reads the pattern into a shape, group by group; the
    checker does not, so under `PREG_UNMATCHED_AS_NULL` every value may be null where
    PHPStan knows which groups are optional: stricter there, never more lenient.
  The corpus file is `param-out-php-writers.phn`. One finding came to the dogfood trees with
  it, a `(string)` cast of what `openssl_pkey_export()` wrote, which is `mixed` to PHPStan
  too.
- **A by-reference parameter is held to its declared type** (2026-11-27; `P2214`). A
  by-reference parameter that no `@param-out` documents is held, inside its own function or
  method, to its own type: the declaration as the docblock refines it. PHPStan holds it so
  (`parameterByRef.type`), with the tip to add a `@param-out`. Until then
  `function f(int &$n): void { $n = 'x'; }` passed, and its callers read an int where the
  function had written a string.
  - *The writes are `P2213`'s*, handed over the same way, and the finding names the declared
    type, the type written and the two remedies: a value of the type, or a `@param-out` that
    says what the parameter holds afterwards. A value is held as strictly as a tag holds it:
    PHPStan's benevolent `(int|float)`, what a division of two ints gives, is no `int`
    there.
  - *Not held*: where the body ends, which PHPStan holds to a tag alone; a closure or an
    arrow function; an untyped parameter and one declared `mixed`.
  - *A read of a held parameter is not widened while it holds a value of its type.* Every
    read of a reference loses its literals and ranges, since another holder may have written
    it, and PHPStan widens nothing. A parameter held to a type, by its declaration or by a
    `@param-out`, is read as what the flow says it holds, where that is of its declared type
    and widening would leave it; so is a closure's by-reference use of one. A set declared
    `array<string, true>` and written
    `$seen[$key] = true` stays one, and the literals of a shape stay. Otherwise the read is
    widened as before: the parameter was written another type, which that write was reported
    for.
  - *False findings that come with it*, held in the parity run's table until their cause is
    mended. Arithmetic on a parameter declared a range, `$count++` or `$count = $count + 1`
    on an `int<0, max>`: the lattice's arithmetic on a range is `int`, where PHPStan computes
    the range (§10). And the second write under a variable key on a list of shapes, the
    first having left an array of int keys where PHPStan keeps the list.
  The corpus file is `by-ref-parameter-type.phn`, each case held to PHPStan in both
  directions. The dogfood trees report what they did.
- **PHPStan is the output's analyser, and no ceiling on the checker** (2026-12-05, roadmap D35;
  decided, not built). Most of the entries above were decided "as PHPStan does", and they
  stay, because PHP code is written against those rules. What changes is the reason, and
  what followed from the old one.
  - *What the checker knows is to be held to `php` alone.* The type of a value is as narrow
    as `php` bears out, whatever PHPStan gives the same expression. That is the aim; until
    the last step below, the limit on what PHP's own functions keep stands ("PHP's own
    functions keep what their argument's type says", above).
  - *An analyser finding is a fourth kind*, beside the language rule, the parity finding and
    the extra check. It says that PHPStan refuses the output of code that is right by the
    language's rules and that `php` runs. The checker cannot ask PHPStan: a place that
    departs from a rule of PHPStan's by a rule of its own keeps PHPStan's rule as its model
    of the analyser, and the finding is that the model refuses what the checker's rule
    takes, where the output has no docblock that says it to PHPStan. The places are a list,
    as the extra checks' are. A model is what a parity finding rests on as well, the
    checker's own types held to PHPStan on the corpus, and it is less than the proof by
    syntax an extra check needs. Where it is wrong, the cost under `"analyser": "none"` is
    nothing, the finding being silent and the code right; under the default it is a false
    error where the model refuses and PHPStan does not, and PHPStan's finding on the output,
    as before the decision, where the model takes what PHPStan refuses. The finding is an
    error, names PHPStan and what to write instead, has a code of its own among `P4xxx`,
    and is `"analyser"` where a finding's kind is carried (`--format=json`, the
    diagnostic's `data.kind`). The corpus marks it after its code, as it marks an extra
    check, and each file is checked once more under `"none"`, where the marked findings must
    be gone and every other must stay. An ignore comment is held to it in both modes, as to
    an extra check.
  - *The parity run reads the output twice* (§8's item 5 describes one reading, and gains
    the second with the kind). PHPStan takes a `@var` on its word:
    `/** @var Box<int> $c */` above `$c = new Box(strtolower($s));` draws nothing, so with
    the adapter's docblocks in place a type argument the checker chose wrongly would be
    hidden from the comparison. Read without them, a line marked as an analyser finding, or
    one the adapter writes a docblock for, must be one PHPStan flags. Read with them, every
    line PHPStan flags is one the corpus expects a finding on, an analyser finding counting
    as one: "never more lenient than PHPStan" as it was, under the default, with the
    allow-list, the checker's own table and the test of what PHP refuses unchanged. Under
    `"none"` the output may hold what PHPStan refuses, and never what `php` refuses.
  - *Where the checker's inference of a type argument is not PHPStan's*, found by the
    decision's probes and by the reviews of its first step; each is a fix of its own. The
    model is PHPStan's where the list has been mended, and elsewhere the checker's rule as
    it stands; a difference found later is mended as these are. Mended on 2026-12-05 ("An
    inferred type argument is generalised as PHPStan generalises it", below): a literal kept
    at a call of a generic function, a literal generalised at a `new` whatever the
    parameter's bound, a refinement kept under a bound of `array-key`, and a meet with a
    literal in an invariant position. Open:
    - an explicit type argument is erased with nothing left for PHPStan (`generics.md`
      §3.4): mended on 2026-12-18 where PHPStan reads a `@var` ("An explicit type argument
      reaches PHPStan as a `@var`", below), and open in an argument and above the assignment
      of a property, where it reads none;
    - a call with a named argument is typed by its signature: `new Box(strtolower(string:
      $s))` is a `Box<string>` here and a `Box<lowercase-string>` to PHPStan;
    - a parameter that is a union with a member without a type parameter, `T|int` given an
      `int|string`, where the checker binds the whole union and PHPStan `T = string`
      (`generics.md` §3.4);
    - a type parameter decided through a callable whose parameter holds another one already
      decided, `map(['a', 'b'], fn($x) => $x)` under
      `map(list<T>, callable(T): U): Coll<U>`: PHPStan types the closure with `T` left open
      and puts its value in afterwards, and the checker types it with the value. Such a call
      is left whole as it was typed before the mending, which is PHPStan's verdict for an
      identity and a shape built of `$x`, and is not where the closure makes a literal or
      computes from `$x`;
    - a finite range of ints, which the lattice cannot tell from a union of literals:
      generalised at a `new` and kept at a call, where PHPStan keeps the range and
      generalises the union;
    - a bound of `array-key` reached through the receiver, `U of T` on a receiver whose `T`
      is `array-key`, the bound being read as written;
    - a narrowed type parameter given as the argument under a bound of several types (§10,
      "The bound a meet started from");
    - a first-class callable given as a callback, which keeps the literal; a single spread
      argument, which gives `mixed`; and a generic constructor inherited by a subclass that
      names the parameter otherwise.
    So a type the checker takes is not always one PHPStan takes, the limit notwithstanding.
  The order of building, each step a change of its own held to the parity run and to the
  real-code trees: the places above are mended, four of them done; the emitter writes an
  explicit type argument as a `@var` where PHPStan reads one, done on 2026-12-18; the kind,
  the key and the
  marks, a `feat!` since an explicit type argument that compiles today becomes an error
  where the model refuses it;
  the inference of a type argument from the expected type (`generics.md` §3.4); and then the
  limit on what PHP's own functions keep is lifted function by function. What each leaves
  open is in §10.
- **An inferred type argument is generalised as PHPStan generalises it** (2026-12-05; the
  first step of roadmap D35). The type argument nobody wrote is the checker's model of
  PHPStan's inference, and it was not PHPStan's at four places: `takes(wrap('abc'))` under
  `takes(Box<string> $b)` was `P2103`, a `Box<'abc'>` given, the literal kept at a call;
  `takesS(new SBox('abc'))` under `SBox<T of string>` was taken, every type argument being
  widened at a `new`, where PHPStan refuses the output; `new KBox(strtolower($s))` under
  `KBox<T of array-key>` was a `KBox<lowercase-string>`; and `new Box($a)` after `$a === 5`
  under `T of int` was a `Box<T&5>`. The rule is now PHPStan's
  `generalizeInferredTemplateType`, read from probes of PHPStan 2.3.4.
  - *The rule.* A covariant type parameter keeps what was inferred. Under a bound written
    `array-key` any scalar is generalised, a refinement too; a bound written `int|string` is
    no `array-key`. Otherwise a constant value, which is a literal, `null`, a sealed shape,
    a union of them or an intersection with one of them, is generalised unless the bound is
    scalar, and anything else is kept: a range of ints open at one end, an array of
    literals, an unsealed shape. Generalising makes a literal its kind, a refinement of a
    string the plain `string` and an enum case its enum, through the values of a shape, an
    array, a generic class's type arguments, a callable's parameters and return type and an
    object shape's properties; a meet `T&int` under `T of int` is `T`.
  - *Where.* At a `new`, every type parameter of the class. At a call of a generic
    function, method or static method, each of the callee's own type parameters the
    arguments decided, where the return type holds it in a generic class's type argument:
    `wrap('abc')` is a `Box<string>`, and `id('abc')` stays `'abc'`. A type parameter the
    expected type changed, and a partial application's, are as they were.
  - *New findings a project will meet*, each PHPStan's too on the output and each about the
    inferred type argument alone, which `php` runs: at a `new`, an open range kept
    (`$this->count = new Box(count($xs));` into a `Box<int>` is a `Box<int<0, max>>`), an
    array that is no constant, an unsealed shape with literal values and a literal united
    with another type kept, a literal kept under a scalar bound, a covariant argument's
    literal kept inside an invariant one; at a `new` or a call, a refinement generalised
    under `array-key`, and a callable's parameters, an object shape's properties and an enum
    case generalised inside a sealed shape; at a call, a literal generalised where the
    literal is expected (`takesA(wrap('a'))` under `takesA(Box<'a'> $b)`). They are ordinary
    errors until D35's kind is built, which makes them analyser findings, and its rule of
    the expected type, which takes the code. The six dogfood trees and the real-code trees
    hold none.
  - *What is not PHPStan's still* is listed with D35's entry, above.
  The corpus file is `inferred-type-argument.phn`, written with docblock generics so that
  the parity run holds it to PHPStan line by line. On the real-code trees two false findings
  go, Symfony Config's `TreeBuilder<T of 'array'|…>`, whose literal is kept under its scalar
  bound where it was widened to `string`.

- **An explicit type argument reaches PHPStan as a `@var`** (2026-12-18; the second step
  of roadmap D35, phaenon #170). The emitter erased the type argument and left PHPStan to
  infer it: `$b = new Box<string>(strtolower($s));` compiled to
  `$b = new Box(strtolower($s));`, PHPStan inferred `Box<lowercase-string>` and refused the
  value where a `Box<string>` is expected, which the checker had passed. Where the value of
  an assignment to a plain variable that is a statement of its own, or the operand of a
  `return`, is a `new` or a call written with explicit type arguments, the emitter writes
  `/** @var T $v */` (`/** @var T */` above a `return`) with the checker's type of the
  expression. The checker hands the type over and withdraws it where it reported an error
  inside the expression, so no tag says a type the checker refused; only errors count, so
  the output is the same with the extra checks off.
  - *The tag is written always*, also where PHPStan would infer the type by itself, so the
    rule rests on no model of PHPStan's inference. Writing it only where the checker's
    inference without the type arguments differs was built and measured against PHPStan's
    own `dumpType`: of 108 values 13 came out without the tag they needed (`strtoupper()`,
    `strval($n)`, `date('Y')`, `random_int(1, 6)`, `range(1, 3)`, `chr()`, `str_split()`,
    …), each leaving the defect in place; a call nested in another's arguments got none;
    and the second typing multiplied the time of a check with the depth of the closures it
    ran in. The model is not good enough to leave a tag out by.
  - *Default-deny.* No tag where a docblock stands before the statement, directly or above
    the comment lines over it (the author's own wins); for a `return` under an ignore
    comment, whose finding the tag would take away; where the call is only a part of the
    value (an array's entry, a branch of `?:`, `??` or `match`, an argument, a chained
    call's receiver); for a compound or reference assignment, a list target, a property, an
    offset, an assignment inside an expression; for a statement that does not start its
    line; in an arrow function's body and a `match` arm, which have no place for one; for a
    first-class callable and a partial application; anywhere in a trait's body, where
    `self` and `parent` are the using class's and the checker types them by the trait; and
    for a type with no faithful PHPStan spelling: one that names a type parameter,
    `static`, an anonymous class, a trait or an unknown class, an unresolved conditional
    type, a generic class one of whose methods declares a type parameter of the class's
    name again, a literal that holds `*/`.
  - *Where it stands.* Directly above the statement, below the comment lines over it; above
    those lines where they hold an ignore comment (`@phpstan-ignore` and its forms,
    `@phaenon-ignore`), which then still points at the statement. The tag is a free edit
    with a hold in the line map (`line-map.md`).
  - *What it costs*, on the tagged variable alone. The tag says what the source says, and
    PHPStan then knows no more than that. (1) A `@var` makes the type a docblock's, and
    with `treatPhpDocTypesAsCertain: false` PHPStan reports no test of the variable as
    always true or always false. The checker keeps its own findings for those tests; two it
    does not make go with the tag, `isset($b)` of a variable that is never null and a
    `method_exists()` that is always true, and are gaps of the checker to close (§10).
    (2) Where PHPStan kept a literal that the type argument widens, `$z = id<int>(0);`, the
    findings it drew from the literal go (`10 % $z`, an offset that does not exist); the
    checker reports neither, with or without the type argument. (3) Where PHPStan inferred
    a narrower type than the one written, it holds the variable to the written one:
    `explode($c->v, …)` after `$c = new Box<string>('x' . $s);` is refused, the separator
    being a `string`, where the output passed before. PHPStan refuses the same call for a
    parameter declared `string`, and the checker reports none of them: a parity gap of the
    checker's own (§10), which the tag uncovers and does not make.
    `internal/emit/testdata/certainty/explicit.phn` records (1) line by line, held to
    PHPStan with the tags and with the tags blanked.
  - *What it leaves.* An argument and the assignment of a property, where PHPStan reads no
    `@var`: `takes(new Box<string>(strtolower($s)))` still compiles to what PHPStan
    refuses, until D35's third step makes it a finding of its own kind.

## 10. Open questions

- **Which findings are extra checks** (roadmap D33). The inventory was what the parity run
  found as the lines the checker flags and PHPStan does not; each is now a language rule by
  its code, marked as an extra check, or named in the run's table with its reason (§8). What
  stays open are the true findings above PHPStan that cannot be marked where they are
  reported, because nothing there proves that PHPStan has nothing to say (§9, *What proves
  one*): the difference lies in a type inferred statements earlier, and the finding is drawn
  by the ordinary check of an argument, a return or a receiver, which cannot see where the
  type came from; or the value is one of which PHPStan may know more than the checker. They
  are reported in both modes. The families known:
  - an operator on a key read from an array whose key type was not written (`$key + 1` under
    `foreach ($arr as $key => $v)` with `array<mixed>`), which PHPStan passes as a benevolent
    union and the lattice reads as a plain `int|string`;
  - a function map's benevolent union kept in a variable, where PHPStan keeps it benevolent;
  - a string cast of a key that is an int key all the same, which PHPStan reads as a string
    key;
  - arithmetic, `**` on a string and the two rules of array shapes on a value that is no
    untouched parameter and no literal (§9, *What proves one*): a local, a range the docblock
    declares, a parameter its function names more than once, a closure's parameter, a method's
    parameter where another declaration of its hierarchy exists. PHPStan passes most of them,
    and the checker cannot tell which: the lattice writes a union of consecutive values as a
    range and widens a long one to int, and PHPStan computes with both;
  - a longer tuple assigned to an offset, which PHPStan's own rule for that place passes
    while it refuses the general array;
  - the step of a string that PHPStan has as a benevolent union: a key of
    `array<array-key, V>`, and a numeric string once it is stepped;
  - a narrowing PHPStan makes by a function's short name, where a namespace has a function of
    its own under it;
  - what a static call forgets of `$this`;
  - the counter of a `for` counting down to an integer literal, tested after the loop (§9,
    "Arithmetic on int ranges computes a range that holds every value PHP gives"): PHPStan joins
    the counter's first value unnarrowed, and the loop's flow is no proof;
  - the rows after `unset($rows[$k]['name'])`;
  - a Traversable class read as the iterable its `@implements` says, where PHPStan reads its
    `getIterator()`;
  - a value of `T of array<…>` held to `T` after a write PHPStan follows without losing `T` (a
    key written in one straight line, an optional entry `unset()` takes from a shape bound;
    returned, yielded, passed or assigned): the write and the place name the variable twice, and
    nothing at the place tells the line from those PHPStan reports (`generics.md` §3.2).

  To tell them, a type would have to carry where it came from. The run's table names those
  the corpus has, beside what the emitter rewrites of the source (§9) and the false findings
  that wait for their fix.

- **`@param-out`** (2026-11-26). The body is held to the tag (§9). The checker is still more
  lenient than PHPStan in these places. Of what PHP's own functions write (§9), `settype()`
  leaves the argument its type where PHPStan has the converted one, and `array_splice()`,
  `array_shift()` and `array_push()` on a shape with optional or unsealed entries leave a
  general array where PHPStan keeps the entries. A trait's body is not held
  to a tag that a class using the trait inherits (§9, *Inherited*): PHPStan checks the body
  in the context of each such class and reports a write that breaks that class's tag, while
  the checker checks a trait's body once, as the trait, where `$this`, `static` and the
  users' properties are the trait's, and held to a user's tag that one reading reported code
  PHPStan passes (`$out = clone $this` under a user's `@param-out Copyable`). A tag that
  names a template of the parent's method reads `mixed` at a call through the override,
  where PHPStan reads the argument's type.

- **A line that throws whenever it runs: decided, and not built** (2026-11-27). §9 takes a
  finding about such a line out of a comment's reach, as an extra check. Until it is built a
  comment silences `P2016`, `P2010`, `P2112` and `P2114` like any finding. The build marks
  the members §9 lists, adds the test that runs each mark of the corpus under php, the third
  wording of `P4015`, and the switch's reading. It comes after `array_multisort()` and the
  other functions whose parameters are by reference only where they can be are read as PHP
  reads them, so that no mark stands on a false `P2114` or `P2112`. Open beside it: which
  other findings are members (too few arguments to a known function; `new` of an abstract
  class, an interface or an enum), each to be weighed for a valid program that writes it.
- **A narrowed type parameter: decided, and not built** (2026-11-20; rewritten 2026-11-26).
  §9, "A narrowed type parameter is the parameter still", says which test keeps the parameter
  and in which of three forms (`T`, `T of int`, `T&Row`), so what was asked here is answered.
  The checker does not follow the rule yet. In 0.8.0 a value of `T` that a test narrowed is
  still an intersection (`T&int`, `T&Row`, `T&null`), which is no `T` where one is expected
  and takes nothing away from a bound, and the findings §9 names as false are reported:
  `P2202` at a `return $a` and `P2103` at an argument after `is_int($a)`, `$a instanceof Row`
  or `$a === null`; `P2302` at an append after `!is_int($a)` under `T of list<int>|int`;
  `P2105` at a member after `$a !== null` under `T of ?Row`; `P2402`, "always true", at
  `if ($a)` under any `T`. PHPStan reports none of them. What stays open once the rule is
  built is listed below ("What PHPStan knows of a narrowed type parameter and the checker
  does not").

- **Shapes vs classes**: PHPStan's array shapes are rich (optional keys, unsealed `...`). M2
  supports sealed shapes with optional keys; unsealed shapes are read and treated as `array<K, V>`.
  M4 decides whether shapes survive as a language feature. *Decided 2026-11-05 (collections.md
  §6): they stay docblock vocabulary, with no native syntax. Amended 2026-11-15 (roadmap D29): a
  shape with a name is syntax, in the right-hand side of a `type` declaration. The lattice has
  moved on from the M2 sentence above: an unsealed shape keeps its flag (`types.Shape.Unsealed`),
  so a key it does not name reads as `mixed` where a sealed shape gives `P2313`. Since 2026-11-16
  that read is `P2321` unless a test stands guard (§9).*
- **The typed rest of an unsealed shape** (2026-11-15). PHPStan writes `array{id: int,
  ...<string, int>}` for further keys of a known type. The docblock parser reads the bare `...`
  only: the typed form is `P4001`, and its tag is dropped. Named shapes take the grammar the
  docblock has (`collections.md` §6.1), so neither spelling has it. Reading it means a key and a
  value type on the lattice's shape, in the docblock and in the syntax alike. The rule that then
  applies is PHPStan 2.3's, probed on 2026-11-15: an expected shape with a typed rest holds to it
  each key the given shape has beyond the named ones, and the given shape's own rest, so
  `array{id: int, ...}` fails `array{id: int, ...<string, mixed>}`, its rest's keys being
  `int|string`; PHPStan 2.2 lets that one pass.
- **What a test proves of an offset** (2026-11-15). After `isset($a['id'])` and
  `is_int($a['id'])`, PHPStan's type of `$a` is `array<string, mixed>&hasOffsetValue('id',
  int)`, which passes for `array{id: int}`. The checker narrows the offset (`$a['id']` is an
  `int`) and not the array, so the call is reported: stricter than PHPStan, which §9 allowed
  when this was written. By roadmap D33 it is no extra check: the call cannot fail, so the
  finding is a false one, reported in both modes until it is fixed.
  None of the dogfood trees holds such a call. A reading built on 2026-11-15, which wrote what the
  environment knew of the offsets into the array's type where the array is held to a declared
  one, was set aside: it gained nothing on the dogfood, and it accepted what PHPStan reports
  after a write through a reference to the array (`$alias = &$a; $alias['id'] = 'x';`), a write
  the checker's narrowing of offsets does not see either. Doing it needs the typed rest above,
  for the keys the test did not prove, and that narrowing made sound first. *For a shape this
  is done since 2026-11-16 (§9, An offset a shape might lack): there the narrowed type is the
  shape with the entry present, which needs no typed rest. The general array is as described
  here. The write through a reference between two variables is seen since 2026-11-17 (§9);
  one through a reference to an offset, or through a closure's `use (&$a)`, is not, by PHPStan
  either.*
- **An offset under a key of several literals is taken as tested** (2026-12-04, §9, "A test of
  an offset a variable names narrows each offset by its own type"). After a test of
  `$row[$field]`, every offset `$field` may name reads as tested. PHPStan narrows the
  expression as written and runs a `foreach` over a few literals once for each of them, so it
  reports reads the checker passes, and PHP gets `null` in each: under a key that is no loop's
  variable (a parameter typed `'name'|'age'`, a ternary); in the loop's body, of a later key's
  offset past the test, or of any offset past a test whose other way goes on through a
  `continue` or an `else` that does not leave; and after a `break` taken before the last key.
  A read of a value written through a reference before the loop (a `foreach` by reference
  over the array, a reference to the offset) passes as well, as in PHPStan, which does not
  follow the write. Reporting them takes following the loop key by key, each claim held to
  PHP and not to PHPStan's run, which reports a read under a test of the key that PHP never
  reaches with `null`; it is tracked in phaenonlang/phaenon#165. Three false findings stay
  beside it, reported where PHPStan passes: an offset whose key also names an entry that is
  `mixed` or mentions a type parameter, past the guard (`intdiv($row['id'], 2)` is
  `expects int, mixed given`); the keys of `[0, 1]`, which the lattice holds as `int<0, 1>`,
  and numeric strings such as `['0', '1']`, which narrow no offset; and a write to another key
  of the array between the loop and the read (`$row['seen'] = true`), which forgets the
  narrowing.
- **A write through an entry of a list** (2026-11-28). Where a test of `count()` proves the
  offset, the list is kept (§9). Two things stay. A `for` from 1,
  `for ($i = 1; $i < count($rows); $i++) { $rows[$i]['n'] = 1; }`, still loses the list,
  where PHPStan passes: a false finding. Since loop counters have ranges (2026-12-04, §9),
  `$i = 0; while ($i < count($rows)) { … $i++; }` and a `for` over `count($this->rows)`
  keep it. And at an offset nothing proves, PHPStan reads the
  entry as its value or the array PHP creates there: after `$tasks[$i]['state'] = 'done'`
  it reports the list where it is held to its declared type, an entry that may lack `id`,
  and passes once a second write completes the entry. The checker reports the same code
  for another reason, that the list is lost, and goes on reporting it after the second
  write, which PHPStan passes. Following PHPStan there needs the offsets above known
  first, or the created array is reported in every loop that `count()` bounds.
- **What a call on its own object does not follow** (2026-12-05, §9, "A method that writes a
  property takes its certainty"). These calls are read as writing nothing, as before the
  rule, and a claim after them stands:
  - a method of another object (`$other->fill()`), also one that is `$this` under another
    name (`$self = $this`);
  - a static call that names the class (`Parser::reset()`), a first-class callable,
    `$this->$name()`, `call_user_func([$this, 'm'])`;
  - a closure or an arrow function, also one the method creates and runs; a generator's
    body, also where the generator is iterated after the call;
  - an abstract method, an interface's, a library's, and a method the checker does not
    resolve;
  - the objects under a property that a method changes through a call (`$this->p->clear()`),
    a property named by a value (`$this->{$n} = 5`), `extract()`, and a method's result
    remembered as a path (`$this->getName()`).

  The rule gives up true claims, which PHPStan makes and php bears out, where the method
  writes the property but the write keeps what was decided. None is met in the libraries
  turned into Phaenon trees or in the dogfood trees:
  - the method writes the property itself with a value of the type a test found, or with
    the value it held: `$this->p = new Foo()` after `instanceof Foo`, `$this->x = 0` over 0;
  - the write is not on the way the call takes: after a `return`, under `if (false)`, under
    a flag the call passes as false, or on a branch from which the test after the call is
    not reached;
  - the call is resolved where the method is declared, and an override that does not write
    runs: an abstract parent's `run()` calls `$this->hook()`, the parent's own `hook()`
    writes, and the only subclass overrides it without writing.

  Two places give the certainty back, as they did before the rule. A later comparison with
  a value the property's type cannot hold, or with the value it held before
  (`$this->s === null` of a string, `$this->n === 0` after `$this->n = 0`), forgets the PHP
  type the call left and reads the property as its type again. And a join keeps a PHP type
  only where every way into it has one, so a call on one branch of an `if` changes nothing
  after it for a property no write or test before gave a PHP type of its own; a property
  assigned before the `if` has one. Where the rule makes a branch reachable that was taken
  for dead, the types read in it are the narrow ones that were read there before.

  Three other routes by which a write goes unseen are open, with no rule decided: a closure
  that holds a variable by reference, a reference to an offset or a property, and another
  name of the same object.
- **What an included file does to the scope** (2026-11-17, roadmap D32). `include` and `require`
  inside a function run the file in the function's scope: it reads and may write the local
  variables. The checker types the function as if the statement touched none of them, so what
  the file assigns or changes is not seen. A file that only returns a value, or declares
  classes, is the common use and has no such effect.
- **Keys a sealed shape does not name** (2026-11-15). A literal with a key more than the shape
  names is accepted where the shape is expected (§9), while reading that key from the shape is
  `P2313`. A shape somebody named is a contract in a way an ad-hoc docblock is not, and
  TypeScript refuses the excess key of a literal for that reason. Whether a `type` declaration's
  shape should refuse it too, stricter than PHPStan as the parity rule allows, is open; it would
  give the syntax and the docblock different rules for one type, which §6.1 of `collections.md`
  avoids.
- **Constant evaluation**: `const A = B::C + 1` — the checker evaluates literal arithmetic over
  int/float/string/bool/null and arrays; anything else types as the declared type. Enough for
  enum backing values and most constant tables.
- **Arithmetic on an int range** (2026-11-27). The lattice computed with a value it knew and
  with no range: a range stepped, or added to, was a plain `int`, too wide in both directions.
  Since 2026-12-04 `+`, `-`, `*`, `%`, the unary signs, the steps and the compound assignments
  give the range PHPStan computes, a difference widened to hold every value PHP gives (§9,
  "Arithmetic on int ranges computes a range that holds every value PHP gives"). What stays
  open:
  - the operations still typed with no range, more widely than PHPStan types them: `/`, `**`,
    the shifts and the bitwise operators on a range; an operand that holds a float or a numeric
    string beside the integers; a remainder by a short range that holds 0, by a nullable range,
    by a float or by a numeric string; a range open below taken from a range. A test the range
    would decide is passed where PHPStan reports it;
  - a loop's counter that moves at both bounds or is stepped by more than 1, and a `foreach`
    over a literal array, which PHPStan unrolls: each is wider than PHPStan's;
  - three claims untrue of PHP that PHPStan makes too: a test of null after
    `if ($this->n !== null) { … }`, following the decrement of a `?int` property, called
    impossible where the property is still null; and a comparison after a `while`, or inside
    an `if`, on a bound a docblock gives: `$i <= 10` after `$i = 20; while ($i > $n) { $i--; }`
    under `@param int<5, 10> $n` is always true, where `php` gives 12 for `$n = 12`. PHPStan
    narrows the native type by the docblock's range there. Not to follow it, the checker
    needs what the `for` rule lacks, a proof that no docblock reaches the bound;
  - the true claims the widened difference gives up: a comparison of a difference whose left
    operand is the platform's least integer, or a literal beside it, held in a variable, a
    constant or the target of `-=`, less a range with an open end (`$min - $e < 0` of
    `$min = PHP_INT_MIN` and `$e = -count($xs)`). Making them again needs a range that leaves
    out `PHP_INT_MIN`, which `-count($xs)` never reaches and which neither tool's type of it
    leaves out;
  - the `for` loops left as PHPStan leaves them, a bound that is no integer literal: where no
    docblock reaches the bound, the failing condition would narrow the counter's first value
    as it does under a literal, but telling those bounds apart needs the same proof, and the
    claims are given up there.
- **Whether the checker assumes a 64-bit PHP** (2026-12-04). `PHP_INT_MAX` and `PHP_INT_MIN`
  written as an operand compute no range, since PHPStan reads each as its 32-bit or its 64-bit
  value. Held in a variable, a constant or the target of a compound assignment, each is its
  64-bit value, and arithmetic on it gives a range from that value (§9, "Arithmetic on int
  ranges computes a range that holds every value PHP gives"): after
  `$m = PHP_INT_MAX; $d = $m - count($xs) % 4;`, `$d > 2147483647` is reported always true,
  which PHPStan leaves open. That holds of a 64-bit PHP and not of a 32-bit one: there the
  checker assumes a 64-bit PHP. Whether it does so everywhere, and says so, or reads the two
  values as PHPStan does wherever the constant goes, is a question of its own.
- **`non-falsy-string` as a type of its own** (2026-12-05). The lattice reads a declared
  `non-falsy-string` as a `non-empty-string` (§9, "`is_callable()` meets a string or an array
  as PHPStan does"): a non-empty string from anywhere is taken where one is declared, which
  PHPStan refuses and PHP bears out only of a string that is never `'0'`. So that the rule on
  PHP's own functions adds no such case, a call that may give `'0'` keeps no non-emptiness of
  an argument that is no literal (§9, "PHP's own functions keep what their argument's type
  says"): `strtolower($s)`, `strrev($s)`, `substr($s, -1)`, the replacements, the escapes and
  the decoders, `%s` and `%d` formats and `strval()` of a non-empty string, and `chr()` and
  `json_encode()` of an argument the allow-list does not hold, are no `non-empty-string` here,
  and are one to PHPStan, which is right of each. Following PHPStan there takes a third level
  of the string type below `non-empty-string`: subtyping that keeps `'0'` out of it, the
  truthy branch of a test of a string narrowing to it and the falsy branch keeping `''` and
  `'0'`, and joins that keep it only where every way in has it. A flag on the string type for
  "may be `'0'`" was tried and withdrawn: after a test, what a join made of it depended on the
  order of its predecessors, and it drew false findings. No design is decided.
- **What the analyser's adapter leaves open** (2026-12-05, roadmap D35; §9, "PHPStan is the
  output's analyser, and no ceiling on the checker").
  - *Where the checker's type is narrower than PHPStan's.* The rule on PHP's own functions
    keeps no type narrower than PHPStan's for the same call (§9). Once a function does, a
    call the checker types `non-empty-string` and PHPStan `string`, given where a
    `non-empty-string` is declared, is right, and PHPStan refuses the output, with no `@var`
    that it reads in an argument. To report the place as an analyser finding the checker has
    to carry both types, or a mark for "the analyser does not know this", and a mark has to
    survive the joins of the flow, where the mark for "may be `'0'`" did not (above). Until
    that is settled no function keeps more than PHPStan gives for the same call, and for a
    project that runs PHPStan a narrower type buys findings and no acceptance.
  - *A refinement nobody wrote, where no type is expected* (`generics.md` §3.4).
    `$b = new Box(strtolower($s)); takes($b);` stays refused, by the checker and by PHPStan
    alike, since the lattice does not tell a refinement that was written from one that was
    computed.
  - *What a tag uncovers* (2026-12-18; §9, "An explicit type argument reaches PHPStan as a
    `@var`"). Two findings PHPStan makes and the checker does not: `isset()` of a variable
    that is never null, and a `method_exists()` that is always true. And the parameters of
    PHP's own functions that PHPStan holds to a narrower type than the checker's signatures
    say: the separator of `explode()` a `non-empty-string`, the length of `str_split()` and
    `array_chunk()` an `int<1, max>`, the array of `max()` non-empty. Each is
    true of `php`, which throws there, and is to be reported by the checker.
  - *An argument and a property.* PHPStan reads no `@var` there, so a type argument written or
    chosen in such a place is an analyser finding under the default where the model refuses
    it. The ways to make it none are the two D35 did not take: a statement of the emitter's,
    and an extension a project opts into.
  - *What `"analyser": "none"` leaves out of the output.* Proposed: what the emitter writes
    for PHPStan alone, the `@var` of a type argument, and nothing of a declaration's
    docblock, which an editor reads, and so does the project that installs a compiled
    library and runs an analyser of its own.
  - *The names.* The parity finding keeps its name in `--format=json` until the kinds are
    next changed. `"analyser"` names the port and `"phpstan"` the adapter, so that another
    analyser is another value and no other key; a new value is refused by every reader from
    before it, an installed package with it being left out of the build, so it comes with a
    release as a key does (`tooling.md` §3.7, T19). The analyser
    finding's code, among `P4xxx`, and the name of the switch for one run are chosen when the
    kind is built.
- **What PHP's own functions do not keep yet** (2026-12-05, §9, "PHP's own functions keep what
  their argument's type says"). Each is as before the rule, and wider than PHPStan's type or
  open where PHPStan decides:
  - the non-emptiness of the calls that may give `'0'` (above);
  - a comparison PHPStan's function map decides natively: `strtolower($s) === 'ABC'`,
    `md5($s) === ''`, `json_encode($x) === ''`, `substr_count($s, 'a') < 0` and
    `ord($c) > 255` are open, since what PHP guarantees of a call is its declared type and of
    the overlay's refinements a range alone;
  - `str_repeat()` and `random_int()` of bounds that throw a `ValueError`, `never` to PHPStan;
  - `mb_convert_case()` under `MB_CASE_TITLE` in UTF-8 and `mb_convert_kana()` of a literal,
    which PHPStan folds;
  - a literal format with values the checker does not print (a float, a string read as a
    number), `strval()` of a range of more than 129 ints that holds no 0, and `date()` of a
    literal format of two characters or more, which keep their refinement where PHPStan has
    the literal, a union of literals or a `non-falsy-string`;
  - `mb_strlen()` of a literal in an encoding the call does not name, an `int`, where PHPStan
    counts it in UTF-8;
  - `str_word_count()`, `count_chars()`, `mb_strwidth()`, `mb_substr_count()`,
    `substr_count()` and `ord()`, typed by their signatures;
  - a call with a named or a spread argument, and a function passed as a callable;
  - one false finding: `sprintf('%d', $i)` and `strval($i)` of a range of 33 to 129 ints are
    printed one by one, and the lattice widens a union of more than 32 literals to `string`,
    so the result is refused where a `numeric-string` is declared, which PHPStan passes and
    where `php` gives a number for each value; a range of up to 32 ints, or of 130 and more,
    keeps the `numeric-string`.
- **`@internal`, `@deprecated`**: parsed and stored; reporting deprecated calls is a warning behind
  `--deprecations` (default on in `check`, off in `build`).
- **Speed**: parsing all of `vendor/` for a Symfony project is ~5–10k files; the loaders are lazy
  and per-file, so a check touches hundreds, not thousands. A persistent cache is M6.
- **Element checks** (2026-11-09). A hand-written check of a list's elements
  (`array_all($xs, fn ($x) => is_string($x))`, a `foreach` that throws) narrows nothing beyond
  `list<mixed>`, as in PHPStan 2.1 (`generics.md` §11.4), so its result is stated with a `@var` or
  a guard function's `@phpstan-assert`. If PHPStan learns to narrow through `array_all()`, the
  checker follows.
- **An override under `nothrow`** (2026-11-15, `functions.md` §4.5). Nothing holds an override
  that writes its own `throws` clause to the method it overrides (`tooling.md` §9.1: covariance
  is deliberately not checked, as in PHPStan's defaults). Under a method that declares `nothrow`
  this leaves a hole a reader will not expect: a `catch` around a call through the parent's type
  is reported dead (`P2403`) while a subclass declares and throws the exception. Should an
  override of a `nothrow` method be refused a `throws` clause, and a body that throws? It would
  be a rule of `nothrow`'s own, stricter than PHPStan as the parity rule allows, and for the
  docblock form it would hold PHP code to a contract PHPStan does not enforce. Open; the
  dogfood trees hold no `@throws void` to measure it on.
- **Where an inherited throws declaration is looked for** (2026-11-15, `functions.md` §4.5). A
  method that declares nothing takes the declaration of a method it overrides, and the checker
  looks for it in the order PHPStan inherits a docblock in: the method the parent class's table
  holds, with what that method inherits in turn, then the class's own interfaces in the order
  written, each asked for the method it has, inherited ones included. A constructor reads the
  constructor in its parent's table first, concrete or not, and a private one passes on nothing.
  One shape is left, where the body of a method that declares nothing is held to nothing here
  while PHPStan 2.3.4 reports `throws.void` in it, which the parity rule forbids:
  - *A trait's method.* A trait's body is checked once, in the trait, where no class stands over
    it, while PHPStan analyses it in the context of each class that uses the trait. A trait's
    method that implements an interface method saying `nothrow` is therefore held to nothing,
    though a call to it through the class reads the interface's `nothrow`, so a `catch` around
    the call is still `P2403`, as PHPStan finds it. Nor is a class's method held to an abstract
    trait method that says `nothrow` and that the method implements.

  Holding a trait's body in the context of each class that uses the trait, as PHPStan does,
  closes it.
- **What the override check does not reach** (2026-11-15, §9). Each is more lenient than PHPStan
  or PHP, and each is left for a change of its own:
  - *Object shapes and intersections* are not decided by the test of two types being apart:
    `object{a: string}` for an `object{a: int}`, or `Box<string>&Tag` for a `Box<int>&Tag`,
    passes, where PHPStan 2.3.3 reports `method.childReturnType`.
  - *`int|string` and `array-key`* are one union on the lattice, so an invariant argument written
    `int|string` passes as PHPStan's benevolent `array-key` would: `Box<int|string>` for a
    `Box<int>` passes, which PHPStan reports. Telling them apart needs the type model to mark the
    benevolent union, as PHPStan does.
  - *What a trait brings in* is compared in part. A trait's abstract constructor, used by an
    abstract class, binds the classes below it as any abstract constructor does. Not compared, not
    even by PHP's rule on the erased types: a method a trait brings in against the parent's
    method it overrides, a class's own method against the abstract one its trait declares, and a
    method a trait brings in against an interface of the class; nor *a parent's method against an
    interface the child adds* (`class C extends P implements I {}`, where `P::foo()` does not fit
    `I::foo()`). PHP refuses to link each such class.
  - *Subtyping outside overrides does not map inherited type arguments*: it steps up from a class
    to a generic ancestor without the arguments the class passes it, so `ArrayIterator<int, Cat>`
    still passes where `Iterator<int, Dog>` is declared, for a return or an argument, where
    PHPStan reports `return.type`. The override check asks the test of two types being apart for
    that reason; the rest of the checker does not yet.
  - *Inference from bounds is one pass.* A class template the constructor's arguments leave
    unbound takes what the bound of a bound template says of it, as PHPStan infers it; a template
    named only in the bound of a template so inferred stays at its bound. A template's default
    that names an earlier template (`@template U = T`) is taken as written, `T` not replaced by
    the argument it took.
  - *The SPL overlay types what binds the templates, not every member.* The generic SPL, DOM and
    date classes have PHPStan's templates and the members that carry them in (the wrapping
    iterators' constructors, `WeakReference::create()`, the DOM lists' accessors, the read
    methods PHPStan types); the rest keep PHP's types, where PHPStan's stubs say more:
    `SplObjectStorage::attach()` and `getInfo()`, the lists' `push()` and `pop()`, `DatePeriod`'s
    getters. `SplStack` and `EmptyIterator` take no arguments. The overlay patches methods only,
    so `DOMNode::$childNodes` and `$attributes` are PHP's bare `DOMNodeList` and
    `DOMNamedNodeMap`, which yield `DOMNameSpaceNode|DOMNode` and `DOMNode` where PHPStan reads
    `DOMNode` and `DOMAttr`.
  - *An override of PHP's own methods that return null past the end.* `current()` and `key()` of
    an iterator are `TValue` and `TKey`, and the `offsetGet()` the overlay declares without null
    is `TValue`, as PHPStan reads them, though PHP returns null past the end or for an offset not
    held. An override that adds `null` is reported under a closed argument by the rule on the
    erased types (§9), where PHPStan passes it. Whether `T|null` for a closed `T`, under a native
    `mixed` on both sides, should pass is open.
- **What PHPStan knows of a narrowed type parameter and the checker does not** (2026-11-20, §9,
  "A narrowed type parameter is the parameter still"). Each stands as it stood before that
  rule, and none is made worse by it:
  - *A test of an entry's value under a general array bound.* `is_int($a['k'] ?? null)` or
    `($a['k'] ?? null) === 1` under `T of array<string, mixed>` leaves PHPStan with the
    array, the parameter lost, and `return $a` is `return.type` there. The checker narrows
    the offset and not a general array (above, "What a test proves of an offset"), so the
    value stays `T` and the return passes: more lenient than PHPStan.
  - *A refinement a function makes.* `str_contains()`, `ctype_digit()` and `strlen($a) > 0`
    on a `T of string`, `method_exists()` and `property_exists()` on a `T of object`, are
    meets in PHPStan (`T of string&numeric-string`), no `T` in `Box<T>`. The checker narrows
    nothing by them and has the whole `T` in an invariant position: more lenient there, and
    nowhere else.
  - *A subtracted type.* The lattice has no `mixed` without `int`, no `Animal` without
    `Dog`, no `Suit` without a case under a parameter's bound, so what such a test takes
    away leaves `T` whole. Nothing is refused for it.
  - *The bound a meet started from.* A meet keeps what the value is known to be, not the
    bound it had: enough for every rule of §9. Where a type argument is inferred, the bound
    is read from the declaration (§9, "An inferred type argument is generalised as PHPStan
    generalises it"), and `5&T of int` is `T of int` there, as to PHPStan. Under a bound of
    several types PHPStan narrows the parameter itself, `T of 5`, and generalises that to
    the bound's member, `Box<int>`, where the checker has `Box<T&int>`.
