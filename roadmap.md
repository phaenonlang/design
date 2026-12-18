# Phaenon — Global plan (draft 0.1)

Status: **draft** · 2026-10-28 · companion: `generics.md`

## 0. What Phaenon is (one paragraph)

A typed dialect of PHP 8.5+ that **compiles to idiomatic PHP** — "TypeScript for PHP". Adoptable
file-by-file in any Composer project (`.phn` beside `.php`), with full access to the PHP ecosystem
(Symfony, PHPStan, FrankenPHP, every extension) because the output *is* PHP. The product is the
**type checker**; the syntax is the packaging; the native runtime is a possible phase 3, not a
prerequisite. The first real codebase is Tequila (~50 repos, Symfony, MongoDB, NATS).

## 1. Decisions so far

| # | Decision | Why | Where |
|---|---|---|---|
| D1 | Transpile to PHP, not a new runtime | ecosystem is the moat; Hack/HHVM is the cautionary tale; an oracle (`php`) exists for every behaviour | conversation 2026-10-28 |
| D2 | Compiler written in **Go** | single static binary shipped through a Composer plugin (esbuild-via-npm model); fast watch mode/LSP; frontend reusable by a future native runtime | — |
| D3 | Generics: real `<T>` syntax, erased; `class<T>` for class names as values; `is`/`as` operators *(withdrawn by D26, 2026-11-09)* — `reified` removed 2026-10-29 (`generics.md` §11.2) | `generics.md` | |
| D4 | Emitted PHP carries PHPStan-vocabulary docblocks; PHPStan `level: max` on output is part of compiler CI | output must read as well-typed modern PHP | `generics.md` §4.2, §8.4 |
| D5 | *(Superseded by D20 on 2026-11-03: no method syntax on values that are not objects.)* Strings stay primitive; method-call syntax on primitives compiles to static calls (`"a"->upper()` → `\Phaenon\Str::upper("a")`) | 95% of the "string object API" win, no value-semantics change | conversation |
| D6 | *(Superseded by D25 on 2026-11-08: concurrency leaves the language until PHP core has a scheduler.)* Concurrency: structured concurrency over Fibers, **no function colouring** (no `async fn`). Revised 2026-11-01: the loop is **Revolt** and the awaitable **amp v3's `Future`**, Phaenon ships no loop of its own; its contribution is syntax, structure and checking | PHP's synchronous readability is the point; Fibers already exist. Two loops in one process cannot share a socket wait, and amp's libraries are the only non-blocking I/O PHP has, so a Phaenon loop would exclude them (`concurrency.md` §1, C1) | `concurrency.md` |
| D7 | **Own parser**: hand-written lexer (state machine ported from `zend_language_scanner.l`), recursive-descent + Pratt expressions (precedence from `zend_language_parser.y`), typed AST node families, speculative parse for `<…>(` | z7zmey/php-parser evaluated 2026-10-28: PHP 7.4 only, goyacc LALR (no backtracking, poor recovery), untyped `Vertex` AST, dead since 2021 — nothing to keep. VKCOM/noverify excluded (Russian company) | — |
| D8 | Extension **`.phn`**, CLI **`phn`** (`phn build\|check\|watch\|fmt\|migrate\|lsp`), project **`phaenon`**, GitHub org **`phaenonlang`** (`phaenon` is taken), Composer vendor `phaenon/*` to be checked on Packagist | short and typeable like `tsc`; `.phn` reads as PHP-family; `phaenon.dev` being bought; org `phaenonlang` | — |
| D9 | **The emitted PHP contains no identifier the programmer did not write**: no hidden parameters, no synthesised members, no renamed locals. The compiler adds only the header line, `declare(strict_types=1)`, docblocks, and `phaenon/runtime` calls where the source used `is` / `as` on a type PHP cannot test *(the last exception ended with D24, 2026-11-08: the output depends on nothing but PHP)* | the output must read as PHP a person wrote; `reified`'s hidden constructor parameter broke that and fought Symfony DI (2026-10-29) | `generics.md` §11.2 |
| D10 | **A file with type errors produces no output.** `phn build` withholds the `.php` of a file the checker rejects and exits non-zero; `--emit-on-error` writes it anyway for a codebase that adopts the checker while it fixes its findings (2026-10-29) | the type checker is the product, and a build that writes what it rejected teaches people to ignore it; `tsc` emits by default and its users switch `noEmitOnError` on in every strict project | `language-overview.md` §6 |
| D11 | **Generated PHP imports what it uses.** *(Placement superseded by D19: since 2026-11-02 the import takes a line of its own; the shadowing rule stands. Since D20 the classes the compiler introduces are `\Phaenon\Type` and `\Phaenon\Concurrent\Scope`; since D24 and D25, 2026-11-08, there are none.)* A class the compiler introduces — `\Phaenon\Seq`, `\Phaenon\Str`, `\Phaenon\Type` — is imported with `use` and called by its short name (`Seq::map(…)`), never as an inline FQCN. When the short name is already taken in the file (a user import, a class of the namespace, or, since 2026-11-02, the first segment of a relative qualified name in its code or docblocks, which PHP would resolve through the import), the FQCN is used for that file (2026-10-30). **The import joins the file's own `use` block** (2026-11-01), on the line of a neighbouring class import: in its alphabetical place when the block is sorted (php-cs-fixer's order: case-insensitive, `\` read as a space), after the last class import otherwise; a file without imports gets it at the start of the line where the first statement after the `namespace` begins, a file without a namespace on the compiler's line 1. Line N of the `.php` stays line N of the `.phn`. Sharing a line breaks one php-cs-fixer rule, `single_line_after_imports` (plus `blank_line_between_import_groups` when the block holds only function or constant imports): an output that gets an import needs that rule off beside D12's four line-1 rules, and an import written by hand needs nothing | the output must read as PHP a person wrote (D9), and people import. Until 2026-11-01 the import sat on line 1 after the `namespace` statement, which php-cs-fixer's `blank_line_after_namespace` rejects and, in a file with imports, `no_extra_blank_lines` too (tq-cli's dogfood): two broad rules, against one rule about imports alone. The line count rules out the placement a person would choose (a line of its own), so the import shares the line a person would have put it next to | `collections.md` §3.1 |
| D12 | **Sources compile into a sibling output directory, named in `phaenon.json`** *(the line-1 header superseded by D19)*: `{"roots": {"src": ".src", "tests": ".tests"}, "exclude": [...]}`. `phn build` writes `src/A/B.phn` → `.src/A/B.php`, copies every other file under a root (fixtures, YAML) over, and removes outputs with no source behind them *(a plain `.php` under a root is checked first, as `phn check` checks it, and withheld when it has findings; one under an `exclude`d path is copied unread: 2026-11-18, `checker.md` §2)*; Composer's PSR-4, PHPUnit, PHPStan and php-cs-fixer point at the outputs, which are gitignored *(committed in a library of D28, 2026-11-10)*, and the IDE indexes the sources only. Without a project file `phn build` still writes beside the source (adoption, a file at a time) or under `--out` (2026-11-01) | A `.php` beside each `.phn` declares every class twice for the IDE and doubles every directory. The output is a *sibling at the same depth* and not a nested mirror (`build/src/…`) so that a compiled file's `__DIR__` sits where its source's does: `__DIR__.'/../config/services.yaml'` and `\dirname(__DIR__, 3)` — Symfony bundles, Rector configs, test kernels — keep resolving without the emitter rewriting `__DIR__`, which would put text in the output the programmer did not write (D9). The price is paid by php-cs-fixer: line 1 carries the open tag, the marker, `declare` and the namespace together, so four PSR-12 rules about line 1 are off on the outputs | `README` § Composer |
| D13 | **A Phaenon library ships its `.phn` sources and no compiled PHP.** Consumers build it on install: a Composer plugin (M6) runs `phn build` in every installed package that has a `phaenon.json`, with the `phn` binary pinned by the package and distributed as a Composer package per platform; the one-time plugin trust question is answered for everyone by `config.allow-plugins` in the consumer's `composer.json`, as for `symfony/flex`. Until the plugin exists, a consumer runs `phn build` in `vendor/<pkg>` itself (2026-11-01). *(One exception since D28, 2026-11-10: a library published for PHP projects at large may commit its outputs. D13 is not superseded: it stays the rule for applications and for libraries whose consumers are Phaenon projects.)* | The emitter is deterministic: with `phn` and the library pinned, the output is a byte-for-byte reproducible cache, and committing a cache invites drift and doubles every review. Install hooks are Composer's culture, unlike npm's (where packages ship `dist/`); the one real cost, a hard dependency on the plugin for anyone consuming Phaenon code, is accepted | `roadmap.md` M6 |
| D14 | **Docblock prose without a type**: a parameter description is written `@param $x - prose` (the dash, as in JSDoc), a property's `@var T prose` becomes the property's docblock `/** prose */`; `phn migrate` writes both forms and the emitter puts the types back and drops the dash (2026-11-01) | Types live in the signature, so a docblock type is redundant and drifts. `@param $x prose` is valid PSR-19 and phpdoc-parser (`TypelessParamTagValueNode`), but PhpStorm reads the first word of the prose as the type (an undefined class, a wrong-type warning, and `prose|string` as the parameter's type); the dash is the one spelling every tool reads the same way | `README` § migrate |
| D15 | *(Superseded by D27 on 2026-11-09 for the keyword: a method is declared without one, a function with PHP's `function`, and `fun` leaves the language. The implied `public` and the closures in constant expressions stand.)* **`fun` declares a named function or method, and a method without visibility is public**: `fun id(): T` compiles to `public function id(): T`, `protected fun` to `protected function`; `function` stays valid (every PHP file is a Phaenon file) and `phn migrate` rewrites it, dropping a sole `public` unless `--keep-public`. In a constant expression — an attribute argument, a constant, a default — a closure is written `fn (…) => …` or `function (…) {…}` and compiled to the `static function` PHP 8.5 accepts there; `$this` or `use` in one is `P2531` (2026-11-01) | The declaration Phaenon's code consists of mostly is `public function`, two words that say nothing the reader did not assume; the implicit `public` is PHP's own rule, and the emitter writes it out so the output stays PSR-12. PHP 8.5 admits only `static function` closures in constant expressions because arrow functions capture implicitly; at class level there is nothing to capture, so the spelling is a restriction of syntax the compiler can lift while the checker keeps PHP's rule | `functions.md` |
| D16 | *(Superseded by D25 on 2026-11-08.)* **`concurrently { … }` and `spawn`**: a block owns the tasks spawned inside it and cannot be left while one runs; the first failure cancels the siblings and is rethrown at the block's end; blocks are expressions (`return concurrently { … };`); the handle is `Amp\Future<T>`, awaited with `->await()`; the block lowers to `Scope::run(function () use (…) { … })` on a second package `phaenon/concurrent` (2026-11-01) | Structure is what amp lacks (`await(array_map(async(...), $jobs))` leaks the siblings of a failed job); every identifier in the output is the programmer's (D9) because the block is a closure in the output and the scope is ambient | `concurrency.md` §15 |
| D17 | **Phaenon follows PHP, and a project compiles for a target.** A PHP release's syntax and library are Phaenon's from the release on; each release is a milestone named after it. The target is `phaenon.json`'s `"php"`, otherwise the lowest version composer.json's `require.php` admits; `phn migrate --php X.Y` writes it. A construct newer than the target is lowered when the lowered PHP is exact and idiomatic and refused otherwise; a library symbol newer than the target is reported; deprecations are reported whatever the target. PHP 8.5 stays the floor at least until it leaves active support (2027-12-31); the floor is revisited before the repositories are published | Every PHP file is a Phaenon file, so holding back what PHP ships would make Phaenon a dialect of an old PHP. The target lives in `phaenon.json` first because migrating to Phaenon and to a newer PHP is often one move, and falls back to composer.json because that is where a project already says which PHP it runs on. Keeping 8.5 lets Tequila build while its images move to 8.6 and lets a project adopt Phaenon without upgrading PHP first; the lowerings it costs are few | `php-versions.md` |
| D18 | **Expression bodies, `throws`, and the brace on the declaration's line** (2026-11-02; compilation and class braces amended by D19): `fun name(): string => $this->name;` *(`name(): string => …` since D27, 2026-11-09)* compiles to `{ return …; }` on the same lines; `throws A\|B` follows the return type and compiles to `@throws`, verified to name `Throwable`s but not enforced on callers; the canonical layout puts a declaration's opening brace on its line and a one-line docblock on one line, written by the plugin, `phn migrate` and later `phn fmt`, while PSR-12 placement stays valid. No bare `@tag` lines | One-statement methods took four lines and two braces; exception types are types and belong in the signature with the others (D14); PSR-12's own-line brace for declarations is a PEAR inheritance. The cost is a php-cs-fixer brace exception on compiled output, beside D12's, and one reformatting of each migrated tree | `functions.md` §3–5 |
| D19 | **The compiled PHP is laid out freely, and a line map points back into the source** (2026-11-02; the layout's standard amended by D22): the emitter writes the header, the imports it adds, the docblocks it writes, expanded expression bodies and declaration braces as PSR-12 wants them, compiles `__LINE__` to the source line, and ends every compiled file with a `// phaenon-map v1 …` comment of runs and holds; `phn trace`, the PhpStorm plugin (navigation and debugging) and `phaenon/runtime` (`LineMap`, a Monolog processor, a Sentry integration) read it. The canonical source layout keeps a class-like's brace on its own line; only functions and methods put it on the declaration's line | The line rule cost the output its PSR-12 layout one feature at a time (D11, D12, D18, the generic docblock) and a growing list of php-cs-fixer exceptions, while saving only the line half of a mapping the tools need anyway: the code that runs is `.src/Foo.php`, so links, breakpoints and coverage translate the file in any case. Twig's compiled templates and their debug info are PHP's precedent | `line-map.md` |
| D20 | **No method syntax on values that are not objects; pipes and partial application are the left-to-right form** (2026-11-03). `$xs->map($f)`, `$s->upper()`, `$b->length()` and the `Str` methods on `\Stringable` objects leave the language: `->` means what PHP means by it, and a method call on a string or an array is the error PHP makes it (`P2519` is retired). `$x \|> f(?, …)` (PHP 8.5's pipe, PHP 8.6's partial application, lowered for an 8.5 target by `php-versions.md` §5.3) is the chaining form, and `phn migrate` rewrites a chain of three or more nested calls into a pipeline unless `--keep-calls` is given (`--pipes=2` from two calls). `phaenon/runtime` keeps what compiled code calls (`Type`, `Debug`) and the checked conversions of `\Phaenon\Bytes` *(until D24, 2026-11-08: `Type` and `Bytes` go, `Debug` is `phaenon/debug`)*; `Seq`, `Map` and `Str` go, and PHP's own functions, `mb_*`, `grapheme_*` and symfony/string serve. `list<T>`, `map<K, V>`, tuples and `bytes` stay: they are types | Explicit is better than implicit: `->` on a value that is not an object looked like a method call and was a static call to a class the source never named. It gave `->` a second meaning on the values PHP cannot call methods on, made each file's output depend on the types inferred in other files, and put identifiers into the output the programmer did not write (D9); the dogfood never adopted it (no call in core's output, ten in tq-cli's, all on `bytes`). Partial application removes the argument-order problem that motivated the stdlib, and TypeScript is the precedent of a language that adds types, not a library. Considered and not taken: a string extension of Phaenon's own (a C extension is a permanent build for every PHP version and platform for what symfony/string and `mb_*` already do; one in Go exists only inside FrankenPHP's binary), and `ext-ds` as the collection type (`Ds` collections are objects, shared where arrays are copied, and the ecosystem — Symfony's serializer, the ODM, PHPStan's shapes — expects arrays) | `tooling.md` §8, `php-versions.md` §5.4 |
| D21 | **Phaenon code is indented with spaces** (2026-11-04): a tab outside a string's content or a comment's text is an error, `P1005`, and the file is not compiled; `phn migrate` and `phn fmt` replace such tabs with spaces to tab stops four columns apart, a heredoc's indentation and its body's together; the plugin's `.phn` code style indents with spaces | PER Coding Style 3.1 §2.4, PSR-12's successor, requires four spaces and forbids tabs, as PSR-2 did in 2012. Settled in the language, the question reaches no project and no tool's options, and what the compiler writes (docblocks, `{}`, expanded expression bodies) matches every source's indentation | `functions.md` §5.5 |
| D22 | **The compiled PHP follows PER Coding Style 3.0** (2026-11-04; amends D19): what the compiler writes or rewrites is laid out as PER Coding Style 3.0 has it — php-cs-fixer's `@PER-CS3x0` — instead of PSR-12. Three things change: an empty body `{}` (no statement, member or comment) stays as the source writes it, which is on the declaration's line in Phaenon's layout; the arrow functions the compiler writes are `fn(`; the closures it writes have their statement and closing brace on lines of their own. A project checks its outputs with a PER set: under `@PSR12` the fixer expands every `{}` again, and `phn fix` would carry the expansion into the source (`tooling.md` §4) | PER is PHP-FIG's maintained successor to PSR-12, which it "extends, expands and replaces": 1.0 is PSR-12, and 2.0–3.1 cover what PHP added since 2019 (enums, attributes, short closures, trailing commas, property hooks, `\|>`). Phaenon's own layout already wrote PER's `{}`, so PSR-12's three-line empty body existed only because the compiler expanded it. Measured on core and tq-cli, 534 and 384 of the changes `@PER-CS3x0` made to the compiled output were in compiler text, nearly all of them empty bodies; after the change, 13 and 117 remained, all the programmer's own text that a folded pipe moved, which `phn fix` carries back since the same day. PER 3.1 has no php-cs-fixer set yet, and its additions (`\|>` leading continuation lines, `clone()`) are not text the compiler writes | `line-map.md` §2 |
| D23 | *(Superseded by D26 on 2026-11-09: `is` and `as` leave the language, a type test is PHP's own, and `P3011` and `P3012` are retired.)* **`is` and `as` test only what PHP tests in O(1)** (2026-11-08). A type is checkable when PHP has a native test for it: the scalars, `null`, `array`, `object`, `callable`, `iterable`; classes, interfaces and enums (`instanceof`); `?T`, unions and intersections of checkable types; literals and enum cases (`===`); `class<Foo>` (`is_a`); `list` (`array_is_list`); a tuple of checkable members (`count` and the members' tests). A structural type with element types — `list<int>`, `map<string, Foo>` — is not: `is` or `as` on it is an error, `P3011`, with no opt-out, and a compound test takes a variable or property operand (`P3012`). The output of a test is the native PHP expression; `\Phaenon\Type` goes, and with it the descriptor hoisting of `generics.md` §5.5 and the `--runtime-guards` of §6 | In C#, Kotlin, Go and PHP's own `instanceof` a type test is O(1). Phaenon's `is int` was O(1) and `is list<int>` O(n) with the same spelling: a lie about cost no mainstream language tells (Kotlin: `is List<String>` is a compile error, `is List<*>` compiles to `instanceof`). PHP developers do not walk an array to learn its element types: a collection class or a validator at the boundary guarantees them, and the element check compiled to a descriptor DSL — `Type::list(Type::int())->check($x)` — nobody writes by hand. In the Tequila checkouts, 1876 `.phn` files, no `is` or `as` has type arguments. An opt-out was weighed and not taken: Phaenon is a PHP superset, so the deep check is already writable (`is_array($x) && array_is_list($x) && array_all($x, fn ($v) => is_string($v))`), PHPStan 2.1 narrows through neither form, and an annotation is no more conscious a choice than the operator it would unlock. Hoisting was measured before it was dropped: the deep check dominates from ten elements on, and the descriptor cost it saved was 150 ns of a 4.6 µs check at a hundred | `generics.md` §11.4 |
| D24 | **The compiled output depends on nothing but PHP** (2026-11-08). No package the programmer did not require appears in it: the compiler writes the header, `declare(strict_types=1)`, docblocks, and PHP's own functions and classes where the source used `is`, `as` or a construct it lowers *(since D26, 2026-11-09, only a construct it lowers: the source writes PHP's tests itself)*, never a call into a package; D9's exception for `phaenon/runtime` calls ends. `\Phaenon\Type` goes (D23) and so does `\Phaenon\Bytes`: the checked conversion of `bytes` to text is `$b as string`, lowered to `mb_check_encoding` *(since D26 `mb_check_encoding($b, 'UTF-8')` as the source writes it)*, and the rest of `Bytes` is PHP's own functions typed by the overlay. What is left of `phaenon/runtime` — the line-map reader and the Monolog and Sentry integrations — becomes `phaenon/debug`, an opt-in package for a team on Phaenon; `phaenon/phn` requires no package. phaenon.dev states the promise, and a compiler test enforces it on every golden and dogfood output | A language that chooses a production dependency for its users is a reason not to adopt it, and was the first reason an outside reader of the output gave. TypeScript's output has no runtime dependency by default, and the exit path — a team leaving Phaenon by adopting the compiled tree as its source — exists only while the tree stands alone. No compiled file in the Tequila checkouts references `\Phaenon\` today, so the promise costs nothing | `strings.md` §6, `tooling.md` T16, `line-map.md` L6 |
| D25 | **Concurrency leaves the language until PHP core has a scheduler** (2026-11-08; supersedes D6, D16 and `concurrency.md` C1–C10). `concurrently { }` and `spawn` are removed, the words are not reserved, `P2601`–`P2606` are retired and reserved, `phaenon/concurrent` is archived and the amp and Revolt declarations leave the compiler. amp is written as amp in Phaenon and checked like any PHP code. `concurrency.md` stays as the specification of the syntax and its semantics, to be mapped onto PHP's own primitives when the True Async work, or a successor, reaches a release | D24: a block compiled to `phaenon/concurrent`, amp and Revolt — three production dependencies chosen by the compiler — in a project that may run another loop today or a better library tomorrow. A pluggable target, the project naming what a block compiles to, was rejected: cancellation, failure propagation and the handle's type would be whatever the plugin does, and the checker could promise nothing. Structured concurrency worth having needs the runtime's cooperation, and the runtime that can give it is PHP itself: not a library, and not a runtime of Phaenon's own (§3, Phase 3). The `.phn` trees in the Tequila checkouts use no block; tq-cli's fifteen, on its dogfood branch, go back to the amp calls they came from | `concurrency.md` §17 |
| D26 | **Types, not operators** (2026-11-09; supersedes D23). Every construct passes one test: does this line do something at run time that PHP already has a settled way to write? Then Phaenon writes it PHP's way. Phaenon adds types — generics, `class<T>`, `list` and `map`, tuples, `bytes`, `throws` — and the spelling of declarations — no `<?php`, expression bodies, methods without a keyword (D27) — and neither changes what runs: a type is erased (the `(bytes)` retyping among them, which leaves no trace in the output), and a declaration's spelling has one PHP form, a keyword or a brace away, which the emitter writes. It never adds an operation or a runtime behaviour PHP lacks. `is`, `as` and `as?` leave the language: a type test is written as PHP writes it (`is_string($x)`, `$x instanceof Foo`, `is_array($x) && array_is_list($x)`, `count()`, `in_array()`), and the checker narrows through it as PHPStan does. A tuple is a type only, with no runtime test. `bytes` stays a type, and its checked conversion to text is PHP's own test: `mb_check_encoding($b, 'UTF-8')` narrows `bytes` to `string&bytes`, written `mb_check_encoding($b, 'UTF-8') ? $b : throw new \ValueError('not valid UTF-8')`. A guard of the programmer's own is a function or method with `@phpstan-assert`, `@phpstan-assert-if-true` or `@phpstan-assert-if-false`, which the checker has honoured since M2. `P3011` and `P3012` are retired and reserved; a leftover `is`, `as` or `as?` expression is `P1001`, as a leftover `concurrently` block is, with the replacement in its message, and `phn fmt` rewrites each test that compiled under D23 into the test the emitter wrote for it, with the function names unqualified (`tooling.md` §5.6). `is` is not a reserved word, so PHP 8.6's deprecation of it as a name is reported as for `let`; `as` stays PHP's | A PHP developer should read a `.phn` file and know what every line does. The test is on what runs, not on how a declaration is spelled: PHP has a settled way to declare a method too, but a method without a keyword runs exactly what `public function` runs, while an operator runs code whose meaning the reader must learn. After D23, `$x is int` was a second spelling of `is_int($x)`, an operator that compiled to the function every reader already knew, and `$x as Foo` a ternary with a `throw`: what PHP tests, PHP already spells, and the checker already narrowed through those spellings as PHPStan does on the output. PHP reserves `is` for a pattern match with a meaning of its own (`php-versions.md` §8), which Phaenon's would have collided with. TypeScript is the precedent: it adds types and erases them, and its narrowing reads JavaScript's own `typeof` and `instanceof`. The migration is mechanical: every test D23 admitted has a PHP form, the one the emitter wrote | `generics.md` §11.5, `strings.md` §6, `checker.md` §9, `tooling.md` §5.6 |
| D27 | **Methods without a keyword; `fun` leaves** (2026-11-09; supersedes D15's `fun`). A declaration at class-member level — in a class, interface, trait or enum — is a method, written `[modifiers] [&]name[<T>](parameters)[: R] [throws A\|B]` with a body `{ … }`, `=> expr;` or `;`: after the modifiers, a name followed by `(`, or by a balanced `<…>` and then `(`, is a method, and anything else begins a property's type. No modifier means `public`, as in PHP, and the emitter writes it out, `public function`, since PER Coding Style 3.0 requires a declared visibility on every method (D22): the source may omit it, the output never does. PHP's `function` stays valid on a method, and is required where the bare name would need a longer lookahead or would mislead a reader: a method named after a modifier or `var` (`public function static(): void`, since `public static (A&B)\|null $x` is a property), `const`, `Closure`, and `function` and `fn`, whose bare forms are valid PHP of another meaning. Every other named declaration is a function and keeps `function`, one declared inside a method's body included, with everything Phaenon adds to it (type parameters, `throws`, an expression body); closures and property hooks are PHP's. `fun` leaves the language and is an identifier again; a leftover `fun` declaration is `P1001`, which `phn fmt` rewrites. `phn migrate` writes methods without a keyword, dropping a sole `public` unless `--keep-public`; `phn fmt` also lifts `function` off every method the grammar allows, leaving the modifiers as written, so that a tree has one spelling of the keyword and PHP code pasted into a `.phn` is idiomatic after one format; `function` stays valid input everywhere | `public static function create()` takes most of a line, and most of a phone screen in a review. The declaration without a word is what TypeScript, Java and C# readers expect, and PHP's newest accessor syntax already declares this way: a property hook is `set(string $value) { … }` inside a property's braces. Apart from the modifiers, `var` and `const`, no PHP class member starts with a name followed by `(`, so the parse is deterministic, its lookahead one token after the name but for a generic method's `<…>`; the exceptions keep it so, and keep the declaration readable. `fun` was a word to learn for the same gain, and Phaenon adds no keyword (D26). Outside a class body, a method's body included, `process($order) {` reads as a call, so a function keeps PHP's word. core declares 3,414 methods with `fun` and the six dogfood trees about 10,000: the respelling has to be mechanical, and it is, since `fun` has one replacement wherever it stands | `functions.md` §1, F11–F13; `tooling.md` §5.6 |
| D28 | **A public library may commit its compiled PHP** (2026-11-10; an exception to D13, which stays the rule). A library published for PHP projects at large may commit its compiled outputs, so that a project that has never heard of Phaenon installs it as plain PHP, with no plugin and no compiler. Applications, and libraries whose consumers are Phaenon projects, ship their sources and nothing compiled, as D13 has it. The layout is D12's: sources in `src/`, outputs in the sibling `.src/`, which Composer's autoload names as before. The one difference is that `.src/` is committed and not ignored; `.tests/` stays ignored and is built in CI. The library's `phaenon.json` names the roots whose outputs it commits, `"committed": ["src"]`, and where the library is installed the plugin does not build such a root: it is left as installed *(but for what a build of an earlier release left there, which is removed: `tooling.md` T18, 2026-11-13)*, and a package that names a root and ships no output for it is an error naming the package. Only a package says this, about itself; the root project's `extra.phaenon.build: false` is another switch. In the library's own checkout the plugin builds as in any project. Such a library requires `phaenon/phn` under `require-dev`, never `require`, so its consumers get no plugin; the requirement is one exact version, and the library commits no `composer.lock`. Freshness is the library's CI gate, and the gate is the state of the tree: after every build the job runs, git finds nothing changed, added or removed under `.src/`, so a missing, stale or orphaned output fails it, and a compiler upgrade is one pull request with the new version and the outputs it writes. A consumer written in Phaenon reads the library's `.phn`, as it reads a library of D13, and the library declares a Composer `conflict` on the compilers that cannot read them, which touches no project without the plugin. `.gitattributes` marks `/.src/**` as `linguist-generated`, so a pull request collapses the compiled diff and the compiled PHP stays out of the repository's language statistics. Nothing else changes: the output depends on nothing but PHP (D24), and the line map that ends each output still names the `.phn`, which ships in the package, so `phaenon/debug` works for a consumer that wants it. The first such library is Klass8s, the framework for writing Kubernetes manifests as PHP classes that the Tequila platform deploys with, published for PHP projects at large; it is also meant to show the language, so its `.phn` sources are what a reader of the repository meets first | D13 accepted one cost, "a hard dependency on the plugin for anyone consuming Phaenon code", and that cost is fair where the consumer chose Phaenon. A library for PHP projects at large would charge it to people who did not: an `allow-plugins` entry, a binary downloaded at install and a build at every autoload dump, for a library they picked for what it does. Packagist ships what the tagged commit holds, with no upload that could carry a `dist/` git never sees, as `npm publish` does: the outputs have to be in a commit. Holding them only on release commits that CI makes was weighed and not taken: it spares the main branch the generated diff, but leaves a consumer of the development branch or of a path repository with no outputs, and puts the tags outside the main branch's history. D24 already promises that the compiled tree stands on its own, and this is that promise kept at the package's boundary. M1's first Composer integration had libraries commit their PHP, and D13 ended it; it returns for one kind of library, now with a key the plugin honours, a pinned compiler and a gate. D13's two objections are answered rather than dropped. Drift: two compiler releases can write different bytes for one source (0.4.0 and 0.4.1 differ in their line maps), so the exact version is what makes the committed output reproducible, and the gate, a required check, holds every merged commit to it. Review: the review is of the `.phn`; the collapsed PHP is there to be opened when a reviewer wants to see what the compiler wrote. What it costs: such a library drifts if its gate is skipped; every source change carries a second, generated diff in its history; a Phaenon consumer runs the output of the library's pinned compiler, not of its own, and on a compiler newer than the library's sources allow it waits for the library's next release; and a dependency's release can change the bytes the gate expects | `tooling.md` §3.7, T18 |
| D29 | **A shape gets syntax with a name, and an alias is its namespace's** (2026-11-15; amends `collections.md` §6's decision of 2026-11-05 and the file-level aliases of `generics.md` §11; built in the compiler and in both editors the same day, `collections.md` §6.9 and `generics.md` §11.7 holding what building it settled and `tooling.md` §6.2 what the PhpStorm plugin leaves out). `array{id: int, name?: string}` is Phaenon syntax in the right-hand side of a `type` declaration, as the whole type or nested anywhere in it, and nowhere else: `type Row = array{id: int, name?: string};`, then `find(int $id): Row`. In any other type position `array{` is a syntax error whose message says to name the shape. The keys are the ones the docblock grammar reads, a name, a quoted string or an integer, with `?` for an optional key, and `...` last leaves the shape unsealed, which the lattice and the docblock parser already have. A shape is a static type, erased at compile time, as an alias is today: `array` in the signature, the alias expanded in the emitted docblock for PHPStan, no `@phpstan-type`, and no check of any kind at run time. A `type` alias, seen until now only in the file that declared it, belongs to its namespace as a class does: any file of the project finds it by its qualified name and imports it with `use`. A name declared as an alias and as a class, interface, enum or trait of one namespace is an error, and so are an alias declared twice and an alias that mentions itself. A file that holds only `type` declarations compiles to an output with nothing in it. An alias's name crosses a package's boundary with the `.phn` sources and never with compiled PHP, where every docblock holds the expanded shape. Docblock shapes stay, in `.phn` as in `.php`, and may name an alias. `phn migrate` lifts `@phpstan-type` and `@psalm-type` into `type` declarations and `@phpstan-import-type` into `use`, leaving as a tag a name that is taken in its namespace; a shape written inline in a docblock stays there | The decision of 2026-11-05 kept shapes out of the syntax because a structure that deserves a type is a class and a shape documents an ad-hoc array. That reasoning survives: a shape that gets syntax is one somebody gave a name, which is why this amends that decision and does not reverse it. Alias-only, and not inline, for the tools: the one ambiguous position of an inline shape is a return type before a body, `): array {`, where PHP's grammar has a block and `id:` is a label, so an inline form needs a trial parse, and the editors' token-level readers (the PhpStorm plugin's erasure, the VS Code grammar) cannot make one; after `type Name =` a brace can only be a shape. A name also reads better in a signature than a repeated literal, and is one place to change. The alias had to leave its file with it: a named shape a public method returns is useless unless the caller's file can name it, and on the compiler of 2026-11-15 another file of the same namespace got `P2001`. A run over the project reads every file before it checks any, so an alias needs no autoload, and it never reaches PHP. What it costs: the grammar grows by one production; the compiled PHP repeats the shape at every use; and of the 180 docblock shapes the dogfood trees hold, nine carry a `@phpstan-type` name for `phn migrate` to lift, so nearly all stay docblocks until somebody names them | `collections.md` §6, `generics.md` §11.6 |
| D30 | **The words Phaenon adds to PHP are written in lower case** (2026-11-15; the inventory of the words is §3, *Lower case*). Phaenon's words — `throws` and `nothrow` after a signature, `type` before an alias, `of`, `in` and `out` in a type parameter list, `class` and `list` in a type position, the `(bytes)` cast, and the type names `map` and `bytes` — have one spelling, the lower-case one. Where only the word can stand, a word written in another letter case is still read as the word, so that the author gets one finding and not a cascade, and it is an error, `P1006`, reported once at the word with the lower-case spelling in its message; `phn fmt` writes it in lower case. Where the same spelling can be a name — a class `Throws` as a return type, a method `type()`, a constant `NOTHROW`, a type parameter `In` — it stays that name: the position rules that decided this before decide it still, unchanged. `map` and `bytes` are names PHP leaves free, so a class may bear them: in lower case they are Phaenon's types, as before, and in any other case a class name like any other. `Map<string, int>` is the class, interface, enum or alias of that name that resolves through the file's imports or in its namespace, with no finding; where none resolves, it is `P2001` with a message that says Phaenon's type is written `map`, read as Phaenon's type so that nothing else is reported. In a type position the lower-case `map` and `bytes` are Phaenon's even in a file that imports or declares a class of that name, which is named in its own case there or by its qualified name. In a `.phn` docblock the same holds: `map<…>`, `non-empty-map<…>`, `bytes` and `class<…>` are translated for PHPStan in lower case only, and another case is the class PHPStan reads there. PHP's keywords and type names keep PHP's rule (`FUNCTION`, `Int`, `ARRAY{…}`), PHPStan's docblock vocabulary keeps PHPStan's (`List<int>` in a docblock is a list, as PHPStan reads it), and a withdrawn `fun`, `is` or `as?` stays `P1001` in any case. `phn migrate` writes lower case only. The PhpStorm plugin keeps erasing the words in any case, as the compiler reads them, so that the compiler's finding, with its quick-fix, is what the author sees through `phn lsp`; the VS Code grammar reads them in lower case only, which is now the language's rule. Until this date every word but the type names compiled in any case (`THROWS X`, `NoThrow`, `TYPE Row = …;`, `<T OF Item>`, `(BYTES)`), and `Map` or `Bytes` in a type position was Phaenon's type whatever classes the file could see | One spelling keeps the words greppable — a search for `throws` finds every clause — and keeps Phaenon's words from shadowing a project's classes: on the compiler of 2026-11-15, before this decision, a method declared to return a class `Map` that its own file imports was `P3001`, "map takes 2 type arguments", and a parameter typed with an imported class `Bytes` compiled to `string`. A silent second spelling of a keyword is something the language has nowhere else: the documents, the editors and every example write one, and `NoThrow` compiled while the VS Code grammar coloured it as a name. PHP's own case-insensitivity is PHP's and stays: `php` is the oracle for whatever is PHP, and a `.phn` that holds plain PHP compiles as `php` reads it. A word in another case is read as the word and reported, rather than read as a name, because the name reading fails far from the mistake: a `TYPE Row = int;` read as PHP would be a constant followed by a syntax error, and a `THROWS X` an error at `X`. The type names are the exception because PHP leaves them free: a project's class `Map` must be nameable, and the case of the first letter is how a PHP developer tells a class from a type. Considered and not taken: a warning, which would leave two spellings that compile; reserving the words, which would refuse PHP that names a method `type()` or a class `Throws`, and Phaenon adds no keyword a PHP name could collide with (D26). What it costs: code that compiled with a word in another case does not, until it is written in lower case, which `phn fmt` does but for `map` and `bytes`, whose other spelling may be a class; the six dogfood trees hold none | `functions.md` §4.5, F15; `generics.md` §2.1, §11.7; `collections.md` §2; `strings.md` §2; `tooling.md` §5.7, §6.2, §6.6; `checker.md` §4.3 |
| D31 | **Stages: alpha from 0.8.0, and a stage is a label, never a version suffix** (2026-11-17). Until 0.7 the project called itself pre-alpha. Release 0.8.0 is the first alpha. *Alpha* means the language and the tools are usable on real code by people who accept that they still change: a change that breaks existing valid programs or the command line comes in a minor release only, is marked (`!` in its commit, a note in the changelog) and has a way across (`phn fmt` rewrites a withdrawn spelling, `phn migrate` a construct, or the diagnostic says what to write). The checker may still gain findings in a patch release: closing a gap against PHPStan (`checker.md` §9's parity rule) is a fix, and code PHPStan already refuses on the output was never right, but for an analyser finding (D35): a new place that may report one is a `feat`, as a new extra check is, the step that makes an error of code that compiles today is a `feat!`, and a fix that changes the checker's type of a value may change the analyser findings of the places there are. *Beta* means the language is frozen but for fixes: no syntax is withdrawn, no meaning changes, and new checker findings come in minor releases only. It is reached when the Tequila libraries run on Phaenon (M7's first step), a release cycle has passed without a breaking change, and §6 and the documents' open questions hold nothing that could change the language. The stage is said in the READMEs, on phaenon.dev and in the release notes; the version stays an ordinary `0.x.y`, which Composer installs as stable. A suffix (`0.8.0-alpha.1`) would make every release a prerelease to Composer: `composer require phaenon/phn` would stop taking new releases without `minimum-stability` or `@alpha` in every project, the libraries that pin the compiler among them (`tooling.md` §3.7), for a word the label says as well | A stage before the Tequila libraries move to `.phn` tells an outside reader what to expect. Alpha and not beta: 0.5.0 and 0.6.0 each withdrew syntax within the week, patch releases add findings, and nothing outside the dogfood runs on it yet |
| D32 | **`include` and `require` stay, inside a function too** (2026-11-17; amends `checker.md` §7, which listed them as removed there). The compiler never refused them, and the dogfood trees use them where nothing else does the job: `require_once $file->getPathname()` when discovering classes, a `require` of a PHP file that returns a value. What the removal was after, a scope the checker cannot follow, is narrower than the construct: an included file sees the caller's variables, and the checker types the function as if it did not. That gap is recorded (`checker.md` §10) and not a reason to refuse working code | Removing it would break programs for a rule nothing enforced; the list of removed constructs keeps to what has a replacement |
| D33 | **What the checker reports above PHPStan are its extra checks: on by default, and one switch turns them off** (2026-11-17). A finding is one of three kinds. A *language rule* is what Phaenon's syntax and types ask for: the removed constructs, text and bytes, `throws`, generics, declared types on every declaration. PHPStan never sees the source, so it has no say in them, and they are always reported. An import nothing uses is one as well, by another reason: PHPStan sees the import in the output and has no rule for it, and nothing can fail, so it is no extra check either, but a warning of Phaenon's own about the source. A *parity finding* is one the compiled output draws without Phaenon: PHP refuses the code, or PHPStan reports it at level max with `treatPhpDocTypesAsCertain: false`. It is always reported, and the checker is never more lenient than PHPStan there (`checker.md` §8, §9). What PHP refuses and PHPStan passes belongs here and not with the extra checks: silenced, it would be built into a file PHP cannot compile or a class it cannot declare. An *extra check* is a finding PHPStan does not make of the code at that level (a rule of PHPStan's that the checker deliberately lacks may still speak on the same line about something else), kept because the code can fail when it runs or says less than it relies on: `**` on a string, a power of integers that is a float given where an int is declared, a list shape given an array that may be no list, a longer tuple given for a shorter one, a static method whose documented types break its parent's where the native types fit. An extra check is a claim that PHPStan makes no such finding and php runs the code, and the place that reports it has to prove it by syntax alone: by a declaration, a literal, or a parameter whose only occurrence in its function is the read the finding is about, never by the checker's type of a value, of which PHPStan may know more, nor by what the checker followed of a variable through the function. Where the checker cannot prove it, the finding is a parity finding and stays with the switch off (`checker.md` §9). Extra checks are on by default. `"extra-checks": false` in `phaenon.json` turns them off for a project, and `--no-extra-checks` does for one run of `phn check`, `phn build` or `phn watch`; the language server reads the project file. An extra check has to be true: it names something that can go wrong or a type that promises too little. A finding that claims what is false (an operator PHP overloads reported as invalid, a condition called always false that a subclass makes true) is a defect in either mode, not strictness. With extra checks off, the findings the checker knows as extra are silent; that is not a promise to report exactly what PHPStan reports, which no version of either tool could keep. The set is enumerated and tested, not described: the parity run finds every finding of the golden corpus on a line PHPStan does not flag, and each is a language rule by its code, an extra check marked where it is expected, or one the run's own table names by its line with the reason it stands unmarked (`checker.md` §8). Any other fails the run, as does a marked one that PHPStan reports too, and with extra checks off the corpus has none of the marked ones. A finding's kind is carried in `--format=json`, as its last member `"kind"` (`"language"`, `"parity"` or `"extra"`), and to the editor, as `data.kind` of the diagnostic, so that a reader sees which findings the switch would drop. An ignore comment is held to the extra checks in both modes: one that silences an extra check is no unused comment while they are off. *2026-12-05:* D35 narrows the parity finding to what PHP refuses and what PHPStan reports where the checker follows PHPStan's rule, and adds a fourth kind, the analyser finding | The question came back at every review of a checker change: a finding PHPStan lacks was either argued away as a false positive or kept as allowed strictness, with nothing to tell the two apart and no way out for a project that wants PHPStan's bar and no more. Naming the kinds makes each such finding a classification with a test, and lets the default be the stricter one, which is what the language claims for itself, while a project that migrates a large PHP tree can first reach PHPStan's level and take the extras afterwards. The key is not called `strict`: PHP's own `strict_types`, which every compiled file declares, and the site's "strict by default" already use the word, and turning the switch off does not make Phaenon lenient about either. Considered and not taken: levels like PHPStan's, a ladder a project would tune by number and the documents would have to explain rung by rung; a list of codes to switch off in `phaenon.json`, a second suppression mechanism beside the ignore comment, which already names codes line by line; and PHPStan's bar as the default with the extras opt-in, which would make the examples and the documents show the weaker reading. What it costs: each extra check is tagged where it is reported, two modes are tested, and a library that sets the key keeps out the compilers from before it (`tooling.md` §3.7). Some extras can be told from parity findings only with machinery the lattice lacks: the difference lies in a type inferred statements earlier, PHPStan's benevolent unions for one, and the finding is drawn by the ordinary check of an argument or a return, which cannot see where the type came from; until then they are reported in both modes and listed as open (`checker.md` §10) | `checker.md` §8, §9, §10; `tooling.md` §3.7 |
| D34 | **The keys of `phaenon.json` are lower-case words joined by dashes** (2026-11-17). `extra-checks` is the first key of two words at the top level. `unused.reflectedAttributes`, the one key written in camel case (since 0.2.0), becomes `unused.reflected-attributes`; the old spelling is still read, with a warning that names the new one, until the first beta | The file stands beside `composer.json`, whose keys are spelled this way (`autoload-dev`, `minimum-stability`), and is read by the same people on the same day; and a key that has a command-line switch then shares its spelling with it (`extra-checks`, `--no-extra-checks`), since the switches are dashed already (`--no-dev`, `--emit-on-error`). Camel case would have matched PHPStan's configuration and kept the one existing key; it would also have left two spellings of every setting that is both a key and a switch. None of the dogfood trees sets `reflectedAttributes` | `tooling.md` §3.7, §9.2 |
| D35 | **What the checker knows of a program is its own and is held to `php`; PHPStan is the analyser the output is written for, behind an adapter** (2026-12-05). Until this date the checker followed PHPStan in three roles at once, which are now told apart. *As a second opinion in the tests* it stays: the parity run compares the two on the corpus in both directions, and every difference is read against `php` (`checker.md` §8). It reads the output twice: without the docblocks the adapter adds, where a line marked as an analyser finding, or one the adapter writes a docblock for, must be one PHPStan flags, since a `@var` hides from PHPStan the type argument it stands for; and with them, where the check is never more lenient than PHPStan. *As the analyser a project runs on its outputs* it is one adapter of a port: the emitter writes what the source says in PHPStan's docblock vocabulary; where PHPStan would read the output otherwise than the checker read the source, the emitter says so in a docblock where PHPStan reads one, and elsewhere the checker reports a finding of a fourth kind. *As a ceiling* on what the checker may know or take it goes, by the steps below; until the last of them the limit of `checker.md` §9 stands. The aim is that the type of a value is as narrow as `php` bears out, whatever PHPStan gives the same expression, and that what the language takes is decided by its own rules, which are PHPStan's wherever PHP code is written against them and nowhere merely because PHPStan has them. The fourth kind is an *analyser finding*. It says that PHPStan refuses the output of code that is right by the language's rules and that `php` runs. The checker cannot ask PHPStan, so a place that departs from a rule of PHPStan's by one of its own keeps PHPStan's rule as its model of the analyser, and the finding is that the model refuses what the checker's rule takes, where the output has no docblock to say it. The parity run holds the model to PHPStan on the corpus; where the model is wrong, a project meets a false error, or PHPStan's finding on the output as before. An analyser finding is an error as a parity finding is, names PHPStan and what to write instead, is reported under `"analyser": "phpstan"`, which is the default, and is silent under `"analyser": "none"`: a key of `phaenon.json`, with a switch for one run as `extra-checks` has one. D33's parity finding is from now what PHP refuses and what PHPStan reports where the checker follows PHPStan's rule; the language rules, the extra checks and their switch are unchanged, and the two keys are independent. "Never more lenient than PHPStan" is held as before, on the corpus and under the default, an analyser finding counting as a finding; under `"none"` the output may hold what PHPStan refuses, and never what `php` refuses. The first rule by which the checker departs on purpose from PHPStan's inference is that of a type argument (`generics.md` §3.4): where the narrowest type the arguments allow is refused by the type the place expects, a type argument nobody wrote is chosen to fit it. `return new Box(strtolower($s));` under a declared `Box<string>` is then taken, the emitter writing the choice as a `@var` above the `return`, which PHPStan reads. `takes(new Box(strtolower($s)))` is taken under `"none"` and is an analyser finding under the default, since PHPStan reads no `@var` in an argument. The decision is built in steps, each a change of its own held to the parity run and to the real-code trees: the places where the checker's inference of a type argument is known not to be PHPStan's today are mended (`checker.md` §9), so that the rule kept as the model is PHPStan's there, a difference found later being mended as these are; the emitter writes an explicit type argument as a `@var` where PHPStan reads one; the kind, the key and the marks, from which an explicit type argument in a place without a `@var` is an analyser finding where the model refuses it, a `feat!` since such code compiles today; the inference; then the limit on what PHP's own functions keep is lifted function by function. The first two are built (2026-12-18: the inference mended, phaenon #172; the `@var` of an explicit type argument, phaenon #173), the rest are not | The rule on PHP's own functions (`checker.md` §9, 2026-12-05) could be kept free of false findings only by a limit, "never more than PHPStan gives for the same call", and the limit had no reason in PHP: it stood for two mechanisms that follow PHPStan where PHPStan is not right. `new Box(strtolower($s))` is refused for a `Box<string>`, by PHPStan and by the checker, whose inference there is PHPStan's, although the object is new, nothing else holds it, and a `Box<string>` is as true of it; PHPStan generalises a literal there and no refinement. And `new Box<string>(strtolower($s))`, which the source spells out and the checker takes, compiles to a call PHPStan refuses, since nothing in the output says what the source said. A language whose types are another tool's inference inherits that tool's accidents and its release calendar, and cannot say of a finding whether it is about the code or about the tool. Naming the kind does for these findings what D33 did for the extra checks: each is a classification with a test, and a project that runs no PHPStan is not held to it. A model is what a parity finding has always rested on: the checker's own types, held to PHPStan by the parity run on the corpus, and less than the proof by syntax an extra check needs, which claims the converse and is what a switch hides. What a wrong model costs here: under `"none"` nothing, the finding being silent and the code right; under the default a false error where the model refuses and PHPStan does not, and PHPStan's own finding on the output where the model takes what PHPStan refuses, as before the decision. PHPStan stays the default because the dogfood codebases run it on their outputs, and a finding at the source is better than the same one met later on a compiled file. Considered and not taken: following PHPStan everywhere, as until now; leaving PHPStan out of the tests as well, which would take away the comparison by which a review finds a false finding before it is merged; a PHPStan extension of Phaenon's that reads the checker's types from a file beside the output, with which the output would pass only with something beside it (D24), and which may come later as an adapter a project opts into beside the docblocks, never in their place; and moving an argument into a variable of the emitter's so that a `@var` can stand above it, which adds statements the source does not have. What it costs: a fourth kind is marked in the corpus and one more mode is tested; a key is a `feat` and keeps out the compilers from before it (`tooling.md` §3.7), and a later analyser is a new value of a known key, which every reader from before it refuses, an installed package with it being left out of the build (`tooling.md` T19); code with an explicit type argument that compiles today, into what PHPStan refuses, is an error under the default from the step that brings the kind, with `"analyser": "none"` or a variable as the way across; and for a project that runs PHPStan a type narrower than PHPStan's buys findings and no acceptance, since what the checker takes on the strength of it PHPStan refuses on the output. Lifting the limit therefore needs, for each function, both types or a mark for "the analyser does not know this", and a mark has to survive the joins of the flow, where the mark for "may be `'0'`" did not (`checker.md` §10) | `checker.md` §8, §9, §10; `generics.md` §3.4, §4.2, §8.4; `tooling.md` §3.7, T19 |

## 2. Repository layout

```
<workspace>/
├── php-src/        reference clone of php/php-src — read-only (grammar, stubs, .phpt corpus)
├── design/         this directory → becomes repo phaenon/design (specs, decisions, RFC-style docs)
├── phaenon/        the compiler, Go — monorepo:
│   ├── cmd/phaenon          CLI: build, check, watch, fmt, migrate, lsp
│   ├── internal/token|lexer|ast|parser
│   ├── internal/types|checker|infer|docblock   (docblock = vendor PHP type reader)
│   ├── internal/emit                           PHP printer + docblock emitter
│   ├── internal/lsp
│   ├── stdlib/                                 PHP stdlib signatures from php-src *.stub.php + generics overlay
│   └── conformance/                            golden tests, phpt harness, PHPStan-on-output
├── runtime/        Composer package phaenon/runtime (PHP): \Phaenon\Type, \Phaenon\Str, \Phaenon\List_/Map helpers, event loop
└── composer-plugin/  phaenon/composer-plugin — fetches the binary per OS/arch, compiles on install/dump-autoload (later, M6)
```

Names are placeholders; the GitHub org and the binary name are open.

## 3. Milestones

Each milestone has a **design doc first** (like `generics.md`), a **test corpus**, and a **Tequila
dogfood target**. Nothing is "done" until the Tequila target's own test-suite passes on compiled
output.

### M0 — Foundations: parse PHP, print PHP, prove it round-trips
**Status 2026-10-28: done except the `phn build` deliverable (moved to M1, it is Composer work).**
Lexer 23,536/23,536 token-identical to PHP 8.5.3; parser 23,226/23,226 PHP-accepted files parse;
printer round trip 23,393/23,393 token-identical; execution comparison 4,546/4,546 `Zend/tests`
files behave identically (680 tests that observe line numbers are not run — see M1).
- `design/language-overview.md`: what stays from PHP, what is removed (tags, `array` as a type —
  demoted to legacy, haystack/needle stdlib…), what is added (generics, `list`/`map`, `type`,
  `is`/`as`, string methods, concurrency). Scope only; details per feature doc.
- Go module skeleton, lexer, **hand-written recursive-descent parser** for PHP 8.5 (the `.y` file is
  the spec; hand-written for error recovery and LSP), full-fidelity AST (comments, positions).
  - Evaluate forking an existing Go PHP parser first (VKCOM/php-parser from noverify,
    z7zmey/php-parser): a week of evaluation can save months — or cost months if the AST is wrong
    for a type checker. Decide by end of week 1.
- Printer that emits PHP; **phpt harness**: parse → print → run with `php` → compare output with
  the original for the ~24k `.phpt` files (minus ext-specific ones). Target: 100% of `Zend/tests`
  that don't need unavailable extensions.
- Deliverable: `phaenon build` turns a `.phn` (= PHP without `<?php`) into byte-equivalent PHP.

### M1 — First dogfood: a Tequila library in `.phn`
- ✅ `phn build`: `.phn` (= PHP without `<?php`) → PHP, in place (`Foo.php` beside `Foo.phn`) or
  `--out DIR`; `--check` for CI.
- ✅ **Line-preserving emission**: the emitter is patch-based (the source passes through byte for
  byte, every edit keeps its line count), so line N of the `.php` is line N of the `.phn`. Line 1
  carries `<?php`, the `@generated by phaenon` marker and `declare(strict_types=1)` (injected unless
  the file declares `strict_types` itself). Proven by `TestEmitExecution`: 4,843/4,843 `Zend/tests`
  files produce byte-identical output after migrate + build, line numbers included.
- ✅ `phn migrate` v0: mechanical `.php` → `.phn` (strips `<?php`, a leading
  `declare(strict_types=1);`, a trailing `?>`; refuses templates and generated files).
- ✅ Composer integration v0: in-place output needs no `composer.json` change; libraries commit the
  generated `.php` (consumers need no build step) and run `phn build --check` in CI; php-cs-fixer
  skips `@generated by phaenon` files. A Composer plugin / binary distribution is M6.
- ✅ Target: `tequila/reflection` (18 files) compiled from `.phn` on branch `phaenon-dogfood`; phpunit
  (25 tests), PHPStan level 10 and php-cs-fixer pass.
- Found on the way: in Phaenon mode `foreach ($x as $y)` collided with the `as` operator (fixed with
  a no-`as` context for the subject); labels named with contextual keywords (`out:`) (fixed);
  `Closure(int): R` lexes `(int)` as a cast token (M3 must handle cast tokens in type position);
  declaring `class is` / `function is` is a PHP 8.5 deprecation that Phaenon turns into an error.
- Open: Phaenon-only syntax is rejected by the emitter until M3; `.phn` tooling (php-cs-fixer,
  editors) reads files without `<?php` as inline HTML — formatting `.phn` needs `phn fmt` (M6).

### M2 — Type checker core (no generics syntax yet) — done 2026-10-28
- ✅ `phn check`: name resolution, class hierarchy (traits, interfaces, enums, hooks, asymmetric
  visibility, readonly), the PHPStan type lattice (`internal/types`), docblock reader
  (`internal/docblock`), program model with lazy loaders (`internal/program`): project files,
  Composer autoload maps, php-src stubs embedded with a Phaenon overlay (`stdlib/`).
- ✅ Local bidirectional inference with contextual typing of closures; narrowing on `instanceof`,
  `is_*`, `===`, `isset`, `count`, `in_array`, `array_key_exists`, `assert`, `@phpstan-assert`;
  loops to a fixed point; try/catch; `match` exhaustiveness.
- ✅ Docblock generics already: `@template` inference at call sites (fresh identities per call,
  foreign templates inferred, generic first-class callables, conditional return types).
- ✅ Diagnostics `P1`/`P2`/`P4` with stable codes, source line + caret, `--json`,
  `@phpstan-ignore`; `phn build` withholds files with type errors.
- ✅ Target met: **0 findings on `tequila/reflection` (18 files) and `tequila/object-mapper`
  `src` (23 files)** — the same result as PHPStan level 10 on both. Golden corpus plus an opt-in
  PHPStan cross-check (`PHAENON_PHPSTAN=…`) that fails when PHPStan reports something the corpus
  does not; 0.1–0.5 s per library.
- Found on the way (see `checker.md` §9): PHPStan keeps property narrowings across calls and
  infers templates that are not in scope; `switch` must not narrow scalars; bare `Closure` is
  accepted for any signature; PHPStan crashes (internal error) on a deliberately broken enum.
- Open: throw analysis (dead catches), purity/unused-result rules, missing-type severity, the
  LSP (M6). The PHPStan comparison allow-lists those identifiers explicitly.

### M3 — Generics (per `generics.md`) — ✅ done 2026-10-28
- ✅ Syntax in the program model: `class Foo<T of Bar>`, `extends Base<T>`, `implements I<T>`,
  function / method / closure `<T>`, file-level `type` aliases (generic, namespace-scoped), `map<K, V>`.
- ✅ Checker: arity and bounds of type arguments, `in`/`out` positions, static members, generic
  property redeclaration, erased-T-as-value rule, `is` narrowing and `as` / `as?`, explicit type
  arguments at call sites, reified inference with closed-type requirement (`P3001`–`P3009`).
- ✅ Emitter: erasure to native types + PHPStan docblocks (merged into existing ones),
  override-erasure for parameters and returns, reified → leading `string|\Phaenon\Type` parameter /
  `$__T` property / synthesised binding constructors, `is`/`as` lowering (native where PHP can),
  alias expansion. Golden test compiles `.phn` → `.php`, runs `php -l` and PHPStan level max.
- ✅ `phaenon/runtime` (`phaenonlang/runtime`): `\Phaenon\Type`
  with 12 PHPUnit tests and PHPStan max clean.
- Found on the way: PHPStan reads one docblock tag per line, so generic declarations cost
  output lines (decision in `generics.md` §11); `Foo::class(...)` is not callable syntax, hence
  `Type::of()`; GoLand rewrites `go.mod`'s module line when it opens the project.
- ✅ `phn migrate` lifts generic docblocks into syntax (`@template` → `<T of B>`, `@extends` /
  `@implements` → clause arguments, `@param` / `@return` / `@var` → declared types, `T[]` →
  `array<T>`, `array<K, V>` → `map<K, V>`, `$this` → `static`); a tag is lifted only when its
  type has a Phaenon spelling and erases to the declared native type, the rest stay with a note.
  Hyphenated names (`class-string<T>`, `non-empty-string`, `array-key`, `positive-int`, …) became
  native syntax for it; `@param $x prose` is the prose-only form the emitter fills back in.
- ✅ Dogfood: `tequila/reflection` (`phaenon-dogfood`) and `tequila/object-mapper`
  (`phaenon-dogfood`, 51 files) migrated with real generics; both suites, PHPStan and php-cs-fixer
  pass on the compiled output. The checker inherits a parent's generic signature into an
  undocumented override, as PHPStan does for docblocks.
- Open: `--runtime-guards`, Symfony DI warning, `array-key` / shapes as native syntax (M4),
  descriptor hoisting, translating Phaenon vocabulary inside user docblocks; a constructor-level
  `@template` used only by a promoted property stays a docblock (it is a class type parameter in
  disguise — a per-class design decision for a maintainer, not a mechanical one); object-mapper's
  `tests/` carry 16 pre-existing findings outside PHPStan's `paths` (Symfony container `get()`
  typing, untyped closure parameters).
- 2026-10-29: `reified` removed (keyword, hidden `string|\Phaenon\Type` parameters, `$__T`,
  synthesised binding constructors, the planned Symfony DI warning, codes `P3005`/`P3006`), and
  the hyphenated PHPStan names dropped from the syntax. Replaced by `class<T>`, the type of
  `T::class`, and by the runtime-generics idioms Tequila already writes by hand (a `class<T>`
  constructor parameter, an overridden static getter, an attribute-carried class name). The
  hidden parameter fought Symfony DI and made the output read as machine-generated; the PHPStan
  vocabulary was a migration shortcut, not a language decision. `generics.md` §11.2, D9.
- 2026-10-29, `tequila/mongodb-odm` (124 files, PHPStan level 8): migrated and built on
  `phaenon-dogfood`; its suite (162 tests), PHPStan and php-cs-fixer pass on the compiled output.
  The first `phn check` reported 150 findings in `src`; 110 of them were the compiler's and are
  fixed (`checker.md` §9, 2026-10-29 entries): the classes of ext-mongodb were unknown, so
  `php`'s loaded extensions are now reflected into stubs; impossibility diagnostics now need the
  PHP types to agree with the refined ones (`treatPhpDocTypesAsCertain: false`); `@var` narrows
  instead of being checked for acceptance, retypes above any statement and types a `return`; a
  promoted property's `@var` reaches the parameter (checker and migrate); a docblock above an
  attribute reaches the declaration; `$r[$k] = $v` types `$r`; `P3008` lets static methods use
  class parameters; enum interface properties, callable strings, `new $class` on abstract
  bounds, by-reference closure uses, `new class (…)` arguments, trait methods through users,
  `iterable` against `array|Traversable`, and conditional returns with defaults (`explode`,
  `microtime`, `array_shift`, `array_map`, `preg_replace`). The remaining 41 (39 in `src`) are
  PHPStan's level-9/10 findings on a level-8 library — `mixed` from Symfony config arrays and
  untyped `array` parameters. Decided: the library went to level max on `main` (merged
  2026-10-30); rebuilt on it, `phn check` reports **0 errors** after 13 more checker gaps went
  (`class_exists` proving a class-string, static-method asserts, constant-key paths, `?? null`
  narrowing, `array_key_first` on non-empty arrays, nested index assignment).

- 2026-11-08: `--runtime-guards` and descriptor hoisting closed without being built, and `is` /
  `as` restricted to the tests PHP has in O(1); `\Phaenon\Type` goes (D23, `generics.md` §11.4).
- 2026-11-09: `is`, `as` and `as?` leave the language; a type test is PHP's own (D26,
  `generics.md` §11.5).

### M4 — Collections and strings — ✅ done 2026-11-01
- `list<T>` / `map<K,V>` as first-class types with literals; `array` as a legacy type that
  interoperates (design doc: migration ergonomics for the array-as-both-things codebase).
- `\Phaenon\*` stdlib with consistent argument order, written in PHP (runtime package) with
  Phaenon signatures; string method syntax, `bytes` vs `string`, grapheme-aware unicode API over
  `intl`.
- Target: `tequila/core` (the heaviest array user).
- 2026-10-30, first slice (`collections.md`, `strings.md` reviewed the same day): method syntax on
  `list`, `map` and `string` receivers compiled to `Seq::` / `Map::` / `Str::` static calls with the
  class imported (D11); the stdlib written in Phaenon and read as stubs; the tuple type `(A, B)`;
  the `bytes` primitive. Found on the way: findings inside a loop body were lost whenever the loop
  needed a second pass (the fixed point discarded them, the dedupe set remembered them) — fixed,
  the three dogfood libraries re-checked at 0; `$a?->b->c` short-circuits as PHP does.
- 2026-10-30, second slice: `bytes` in use — the `(bytes)` cast (erased), `P2530` for `.` and
  interpolation, `P2305` for `===` against text, the overlay typing PHP's binary producers and
  consumers, `\Phaenon\Bytes` and `Str::bytes`; `map`'s key bound `P2518` with the implied
  `K of int|string`; `P2516` an error. Dogfood libraries unchanged at 0.
- 2026-10-30, third slice: a null receiver (`?->`, a short-circuited chain) compiles to a guarded
  static call when the receiver is a side-effect-free path, else `P2519`; `\Stringable`
  receivers get the `Str` methods; `phn migrate` lifts `array{A, B}` to `(A, B)`; `phn stdlib`
  materialises the compiled stdlib for the runtime package; `phn build --no-types` is gone.
  Fixed: `phn build` compiled a reparsed tree, so the CLI had never lowered method syntax.
- 2026-11-03: the method syntax, `Seq`, `Map` and `Str` are removed by D20; the types and `Bytes`' conversions stay.
- 2026-11-01, fourth slice (`functions.md`): `fun` as the spelling of a named function or method,
  `public` implied; closures in constant expressions lowered to the `static function` PHP 8.5
  takes; `phn migrate` writes `fun`. Decided before M5 so that no later migration is redone.
  *2026-11-09: `fun` leaves the language, and a method is declared without a keyword (D27).*
- **Closed 2026-11-01.** ✅ `list<T>` / `map<K, V>` with literals and `array` as the legacy type,
  the tuple type `(A, B)`, `bytes`; ✅ the stdlib in Phaenon (`Seq`, `Map`, `Str`, `Bytes`,
  `phaenon/runtime` with 95 tests) behind method syntax on `list`, `map`, `string`, `bytes` and
  `\Stringable` receivers; ✅ `fun`, implied `public` (methods, constants, `private(set)`
  members), closures in constant expressions (D15); ✅ `phaenon.json` and the sibling output
  layout (D12), sources-only libraries (D13), docblock prose spellings (D14); ✅ the PhpStorm
  plugin parses every construct, with navigation, completion, find-usages and rename inside
  erased types. *Target:* `tequila/core` at 812 `.phn` on a `main` at PHPStan level max — suite
  (1188 tests), PHPStan max and cs green on the output, `phn check` at 11 findings, all PHPStan
  rules deliberately not matched; the three earlier libraries respelled with identical output.
  *Found on the way:* findings inside loop bodies lost to the fixed point; `phn build` compiling
  a reparsed tree; PhpStorm's docblock token outside its comment set; PhpStorm reading a bare
  `@param $x prose` as a type (D14); `[...$a][0]` unparsed by PhpStorm 2025.1. *Open:* the
  checker items in the vault's `open-items` (regex narrowing, `Closure::call`, the 11 core
  findings), the Composer plugin (M6), moving the three earlier dogfood branches to the sibling
  layout.

### M5 — Concurrency — ✅ done 2026-11-01
- Design: `concurrency.md` (reviewed 2026-11-01): `concurrently { }` blocks and `spawn` over
  amp v3 / Revolt, `Amp\Future<T>` handles, cooperative cancellation and `timeout:`, a second
  package `phaenon/concurrent`, checker codes `P26xx`.
- Order: the FrankenPHP worker-mode check of Revolt between requests (time-boxed), goldens,
  checker, emitter, the runtime package.
- Target: `tq-cli` first (its fifteen `Api::concurrently` fan-outs on amp already; suite, PHPStan
  and cs on the compiled output), then `tequila/nats` with a `RevoltTransport` and the
  single-reader change to `Connection`. The roadmap's original order (nats first) was reversed
  at the review: nats is synchronous by its own ADR and has no fan-out to express.
- **Closed 2026-11-01.** ✅ `concurrently (opts) { … }` as expression and statement, `spawn expr`
  and `spawn { … }`, checker `P2601`–`P2606`, the emitter's `Scope::run` / `Scope::spawn` with a
  computed `use` clause; ✅ `phaenon/concurrent` (`phaenonlang/concurrent`), compiled from
  `Scope.phn`, 14 tests on the real amp, PHPStan max; ✅ the FrankenPHP worker-mode check (400
  requests, the loop persisting between them); ✅ the plugin's token-level approximation.
  *Target:* `tq-cli` compiled from 859 `.phn` with its fifteen fan-outs as blocks — 2052 tests
  green on the output, PHPStan 10 and cs clean, `phn check` at 0 over `src` and `tests` (378 at
  the first build: checker gaps closed in three merges, real findings fixed in tq-cli);
  `tequila/nats` with `RevoltTransport`, one socket reader at a time and an opt-in reader task,
  175 tests against the server (merged upstream, the client's ADR amended with it). *Found on the
  way:* `?(A, B)` did not parse; the first capture rule wrote `&$path` on loop variables; closure
  types gained `T...` and `T=` (`generics.md` §11.3); numeric string keys are int keys
  (`checker.md` §9); `.` joins two `bytes` (`strings.md` §6); the plugin's stubs went stale on
  every upgrade, its first suspend function hung on Kotlin 2.3 metadata, and PhpStorm's Optimize
  Imports removed imports only erased constructs used — all fixed. *Open:* the plugin's
  expression forms (a PSI element, M6), `phn check` against `composer.json` for a missing
  `phaenon/concurrent`, `Scope::first` / `Scope::settle` when a use site asks, the checker's two
  parity gaps found on tq-cli's tests (vault `open-items`), a formatter for `.phn` in PhpStorm.

- **2026-11-08: withdrawn** (D25, `concurrency.md` §17). The syntax, `P2601`–`P2606`, the
  emitter's lowering, `phaenon/concurrent` and the amp and Revolt declarations go; the design
  stays as the specification for PHP core's scheduler, when it has one.

### PHP 8.6 — the first release milestone — ✅ done 2026-11-20
- Design: `php-versions.md`: the target (D17), lowering or refusing what is newer than it, partial
  function application typed and lowered, pipe diagnostics, readonly defaults, `#[\Override]` on
  constants, the 8.6 deprecations, a library that knows each symbol's version, and `is` kept a
  superset of PHP's coming pattern match. *Since D26 (2026-11-09) Phaenon has no `is` of its own:
  `is` is a name again, deprecated as PHP 8.6 deprecates it, and PHP's pattern match is Phaenon's
  from the release that ships it.*
- Order: the target and the 8.6 grammar (lexer, parser, printer, conformance against the
  `PHP-8.6` corpus under PHP 8.6); the library by version and the non-PFA checker items; partial
  application in the checker and the emitter; the plugin.
- Target: before PHP 8.6's release (2026-11-19). The Tequila trees stay on target 8.5 and
  exercise the lowering; tq-cli also builds with `"php": "8.6"` and its suite runs on PHP 8.6.
- Closed on 2026-11-20, the day after PHP 8.6.0's release (2026-11-19), with the plugin handling
  the 8.6 syntax since its 0.6.1:
  - `stdlib/constants.php` regenerated from a build of the release tarball;
  - the conformance suites run once more against it, over the release's own `.phpt` files: the
    lexer, parser and printer at 100% as under 8.6.0-dev, the execution suites, the emitter's
    8.6 goldens and the PHPStan parity run passing.

### M6 — Tooling and distribution — ✅ done 2026-11-07
- Before the first slice: D20, the method syntax removed and `phn migrate` writing pipes.
- Design: `tooling.md` (reviewed 2026-11-03, decisions §14): `phaenon/phn` as one Composer package with
  the plugin and checksum-pinned binaries (amends D13), builds at `dump-autoload`, `phn fix`
  carrying the edits of PHP's rewriting tools back into the source, `phn fmt`, `phn lsp` for
  PhpStorm's diagnostics and VS Code, CI formats; the order in its §11. The repositories went public
  under MIT on 2026-11-06, `phaenon/*` on Packagist (T15, superseding T1's "private until Tequila
  runs on Phaenon in production").
- LSP server in the Go binary; VS Code + PhpStorm plugins; `phaenon fmt`; `phaenon migrate` v1
  (codemods: arrays → list/map where provable; *"string functions → methods" superseded by D20:
  no method syntax on values that are not objects, `pipes` instead*).
- Composer plugin (D13: builds every installed package with a `phaenon.json` on install; *"`phn`
  pinned and shipped as a Composer package per platform" superseded by T2: one package with
  checksum-pinned release binaries*); *"GitHub Action" and "Docker base image update"
  superseded by T10: CI formats plus Tequila's reusable workflows, and no base-image change*.
- Target: `php-service-template` ships `.phn` by default — met 2026-11-07 (its release 0.9.0; the
  four-step proof of `tooling.md` §10 passed on a service born from it).

### Zero dependencies — ✅ done 2026-11-08
What D23–D25 ask for, each step its own PR, in this order. Built the same day: compiler #12 (`is` / `as`
native, four review rounds), #13 (`bytes`; `is string` narrows to `string&bytes`, strings.md §6), #15
(concurrency; leftover blocks report `P1001`), #16 (the plugin requires nothing, conflicts with
`phaenon/runtime` below 0.4, `emit.PhaenonReferences` enforces the promise; `as ?T` fixed); runtime #2,
#3 and, renamed `phaenonlang/debug`, debug #4; jetbrains #8 and vscode #4; concurrent #2 and the
repository archived; website #12 live. Packagist (submit `phaenon/debug`, abandon `phaenon/runtime` in
its favour and `phaenon/concurrent`) is a maintainer's step.
1. `is` / `as` lowered to native tests only (`generics.md` §11.4): `P3011` for a type PHP cannot
   test in O(1), `P3012` for an operand a compound test would evaluate twice, the lowering table,
   the goldens under PHPStan max; `\Phaenon\Type` and its stub leave the compiler and the package;
   the vault's hoisting and `--runtime-guards` items close.
2. `bytes` (`strings.md` §6): `$b as string` is the checked conversion, `\Phaenon\Bytes` goes, the
   overlay types `hex2bin`, `base64_decode`, `mb_scrub` and `hash_equals` for `bytes`.
3. Concurrency removed (`concurrency.md` §17): parser, checker (`P2601`–`P2606` retired), emitter,
   `stdlib/concurrent` and the amp and Revolt declarations, the plugin's and the grammar's forms;
   `phaenon/concurrent` archived on GitHub and abandoned on Packagist; tq-cli's dogfood branch
   back on `Api::concurrently`.
4. `phaenon/runtime` → `phaenon/debug` (`tooling.md` T16): the package renamed and the old name
   abandoned in its favour, `phaenon/phn` requires nothing and suggests it, `P4013` and `P4014`
   retired, the line-map vectors' PHP copy moves with it.
5. The promise enforced: a compiler test fails when a compiled golden or a dogfood output
   references `\Phaenon\`; the compiler's AGENTS.md org map and the READMEs say what is left.
6. phaenon.dev: the landing page states that the compiled output depends on nothing but PHP; the
   playground shows the native lowering.

*The `is` / `as` parts of steps 1 and 2, and step 6's native lowering in the playground, are
superseded by D26 (2026-11-09): the operators leave the language, and the source writes the tests
the emitter wrote. The removals stand: `\Phaenon\Type` and `\Phaenon\Bytes` are gone, and the
overlay types PHP's functions for `bytes`.*

### Reads as PHP — started 2026-11-09
What D26 and D27 ask for: a PHP developer reads a `.phn` file and knows what every line compiles
to. `is`, `as`, `as?` and `fun` leave the language, a type test is PHP's own, and a method is
declared without a keyword. Each step is its own PR, in this order:
1. Design: D26, D27, and every document and example of this repository.
2. The compiler `phn`:
   - the lexer: `fun` is no longer a token, and `is` is an identifier again, deprecated as a name
     with `P1101` wherever PHP 8.6 deprecates it (`php-versions.md` §9);
   - the parser: methods without a keyword at class-member level; `is`, `as` and `fun` read as
     withdrawn constructs and reported as `P1001`;
   - the checker: `is` and `as` gone, `P3011` and `P3012` retired, `mb_check_encoding()`
     narrowing `bytes`; the `@phpstan-assert*` tags, honoured since M2, pinned by goldens on
     functions, methods and static methods;
   - the emitter: no test lowered, `public function` written for a method without them;
   - `phn fmt`: the rewrites of `tooling.md` §5.6; `phn migrate`: methods lifted out of `function`;
   - the LSP and the playground;
   - the stdlib's own `.phn` (`stdlib/runtime/**`) respelled, and `../debug` regenerated from it,
     which `TestDebugPackageFresh` checks;
   - the compiler's AGENTS.md, where it says that `functions.md` is about `fun`, that the checker
     lowers `is` and `as`, and that `phn migrate` writes `fun`;
   - the goldens, conformance, and PHPStan parity on the dogfood.
3. The PhpStorm plugin: the lexer that hands a `.phn` to PhpStorm's PHP parser inserts `function`
   where a method without a keyword stands; its handling of `fun`, `is` and `as` goes. No token
   marks a method any more, and `foo();` is an abstract method in a class body and a call in a
   method's body, so the lexer keeps class-body context: the brace depth after a class,
   interface, trait or enum header, which the incremental relexing has to restore.
4. VS Code: the grammar reads methods without a keyword; the `fun`, `is`, `as` and `as?` rules go.
   For the same reason the method rule needs a class-body scope, begun by a class-like header and
   ended by its closing brace, rather than an injection that applies everywhere.
5. phaenon.dev: the landing page's copy and examples, and the playground; the READMEs and
   AGENTS.md of every repository.
6. Dogfood: php-service-template re-migrated in a PR; core's and tq-cli's migrations opened as
   PRs; every dogfood tree's suite, PHPStan and style checks green on the compiled output.

The 0.4.0 releases of the compiler, the PhpStorm plugin and the VS Code extension wait for this
milestone, so that the zero-dependencies changes and these ship together and a codebase migrates
once.

**No later milestone changes how Phaenon code is spelled.** What remains adds types and tooling:
- *PHP 8.6* brings PHP's own syntax, partial application already in, and lowers it for an 8.5
  target; nothing written today is respelled. Its deprecations may prompt renames (a name `is`
  or `let`, a function named `readonly`), but those are PHP's, made in PHP code too.
- *M7* moves Tequila's services onto the language as it stands, and publishes it.
- The open questions add constructs or checks without changing existing ones: generic traits
  (`generics.md` §9), constant evaluation and deprecations (`checker.md` §10), templates
  (`language-overview.md` §3).
- The opt-in codemods (`list-types`, `map-types`, `throws`; `tooling.md` §8) narrow types or add
  clauses, on a maintainer's go-ahead per tree.
- *Named shapes* (D29, 2026-11-15) add a place to write a shape and widen where an alias is
  seen. A docblock shape stays valid, and an alias a file declares for itself works as before.
- *Lower case* (D30, 2026-11-15) leaves one spelling of each word Phaenon adds, the one the
  trees already use: a word in another letter case, which compiled until then, is `P1006`, and
  `phn fmt` writes it in lower case. None of the dogfood trees holds one.
- A PHP release that ships `$x is <pattern>` adds PHP's construct; the tests written now stay
  PHP and keep compiling.
- Concurrency returns, if it does, as PHP's own syntax once PHP has a scheduler (D25, D17): an
  addition, not a respelling.

So a codebase migrated in this milestone is not reformatted again by any planned step.

### Committed outputs — designed 2026-11-10; the compiler and the plugin built, the target not started
What D28 asks of the tools (`tooling.md` §3.7, T18). The language does not change, and neither
does any project that leaves the key out. Steps 1 to 3 are built (phaenon #20 and #23), with the
library's own check of its `conflict` (T20, phaenon #26) and, of step 4, the compiler's README
and AGENTS.md; they come with 0.5.0, the first release that knows `committed`. phaenon.dev's
part of step 4, and step 5, are not started. Each step is its own PR, begun on a maintainer's
go-ahead:
1. The compiler: `phaenon.json`'s `committed`, read and validated (an entry that is not one of
   `roots` is an error of the project file); `phn build --vendor` leaves the roots it names as
   installed, writes no stamp into them, and fails, naming the package, where one of them has no
   output. The checker reads such a package from its sources, as it reads any installed Phaenon
   package (T18). `phn build` in the library's own project is unchanged.
2. The plugin: the same check of presence, made in PHP before any binary is fetched, fails the
   dump as a failed build does; that code reads `roots` and `committed` alone and tolerates every
   other key. A package whose installed roots are all committed is nothing to build, so it alone
   makes the plugin neither fetch the binary nor run it. The root project is built as before.
   *Added 2026-11-13 (T18):* where a committed root holds the stamp of an earlier build, in a
   checkout or a linked checkout, the plugin, in PHP and at every dump, removes the files no
   source stands behind and the stamp, as `phn build --vendor` does when run by hand; shared
   trees hold the two to each other, and a real source upgrade under Composer is in the suite
   of step 3. In the
   library's own project `phn build` removes a stamp from a committed root, so that the gate
   fails for a commit that tracks one.
3. The plugin's suite (`internal/distribution`): a fixture library with committed outputs,
   installed under a real Composer from an archive made with its own `.gitattributes` and as a
   path repository, by a project without `phaenon/phn` and by one with it, whose outputs must
   stay byte for byte what the package shipped. The same fixtures hold the plugin's reader of
   the project file and the compiler's to one answer.
4. Docs: the compiler's README, where it says the outputs are gitignored, with what a library's
   author sets up (the exact version in `require-dev`, the `conflict`, the gate, the ignore
   files, `.gitattributes`), its AGENTS.md, and phaenon.dev. `phn migrate` writes no ignore file
   and needs no change; `php-service-template` is an application's template, and its outputs
   stay ignored.
5. Target: Klass8s published with its outputs committed. The key is set only once the version
   its `require-dev` names is the first release that knows it: an older compiler refuses the
   project file, in the library's own checkout too. Its suite, PHPStan and style checks pass on
   the committed output; a project without `phaenon/phn` requires it as any PHP library, with
   no `allow-plugins` entry, no binary and no build; a project with the plugin installs it and
   finds `.src/` as committed; the library's gate fails a pull request that changes a `.phn`
   without its output.

*Answered 2026-11-13 (`tooling.md` T19, question 13):* an installed package's project file is
read tolerantly of keys the compiler does not know, the root project's stays strict, and nothing
is removed from a package whose file has such a key.

### Named shapes — designed 2026-11-15; the compiler and the editors built, the rest not started
What D29 asks for (`collections.md` §6, `generics.md` §11.6): a shape written in a `type`
declaration, and aliases that belong to their namespace. Nothing written today is respelled: a
docblock shape stays valid, and an alias that a file declares for itself works as before. Each
step is its own PR, begun on a maintainer's go-ahead. Steps 1 and 2 are built (2026-11-15):
what they settled beyond the text is `collections.md` §6.9 and `generics.md` §11.7. The rules
that take several files have a corpus of their own in the checker and the emitter, a directory
per program. Steps 3 and 4 followed the same day (jetbrains #25 and #28, vscode #9), each
editor's README with them; what the plugin leaves out of step 3, Rename and Find Usages of an
alias among them, is in `tooling.md` §6.2. The rest of step 5, and step 6, are not started.
1. Golden tests that fail: the checker's (`aliases.phn` across files, a `use` of an alias, the
   collisions, a recursive alias, a shape's entries, a shape outside a `type` declaration) and the
   emitter's under PHPStan at level max.
2. The compiler `phn`:
   - the program model: aliases in a table by qualified name beside the classes; a name in a
     type position resolved to a class or an alias; the aliases of sources outside the program,
     an installed Phaenon package's or the project's own in a run over given paths, read on
     demand;
   - the parser: the shape literal in the right-hand side of `type`, and the message that says
     to name a shape written anywhere else;
   - the checker: the shape's entries, a name declared twice, an alias as a class, a recursive
     alias, an alias's `use` counted as used, an alias named in a docblock;
   - the emitter: the expansion as it is, an alias's import left out of the output, alias
     names expanded in the docblocks it translates;
   - `phn fmt`'s spacing of a shape; `phn migrate`'s lift of `@phpstan-type`, `@psalm-type`
     and `@phpstan-import-type`; `phn lsp`'s definition and completion of aliases; the
     playground follows the parser.
3. The PhpStorm plugin: the lexer's scan of a `type` declaration reads a shape; an alias's name
   resolves to its declaration from any file, with the type it stands for.
4. VS Code: the grammar's rule for a `type` declaration reads a shape.
5. phaenon.dev, the READMEs and the compiler's AGENTS.md.
6. Dogfood: the docblock aliases of core and mongodb-odm lifted, and each tree's suite, PHPStan
   and style checks green on the compiled output.

*Open:* `generics.md` §9, questions 9 to 13 (aliases of sources outside the program, whether a
type remembers its alias, `@phpstan-type` in the output, a name declared twice and an alias
outside PSR-4 in a run over given paths); `checker.md` §10 (the typed rest of an unsealed shape,
keys a sealed shape does not name); `collections.md` §6.8 (three places where a shape is still
checked more leniently than PHPStan checks it, and what a test proves of an offset).

### Lower case — decided 2026-11-15; the compiler built, the editors unchanged
What D30 asks for. The inventory below was made on the compiler of 2026-11-15, `main` after the
named shapes, from the code and by compiling a file per case and running `php -l` on what came
out. A word is Phaenon's when PHP has no such word in that place; PHP's own keywords and type
names, and PHPStan's docblock vocabulary, are not in it.

| Word | Where it is Phaenon's | Another case, until D30 | Another case, from D30 | The same spelling as a name |
|---|---|---|---|---|
| `throws`, `nothrow` | after a named function's or method's parameter list or return type (`functions.md` §4) | the clause: `THROWS X` and `NoThrow` compiled | the clause, and `P1006` | a class `Throws` as a return type, a function, method or constant `nothrow`: names, as before |
| `type` | at statement level, before a name and `=` or `<` (`generics.md` §2.1) | an alias: `TYPE Row = int;` compiled | an alias, and `P1006` | `Type::make()`, `type()`, a constant `TYPE`, a method `Type()`: names |
| `of` | after a type parameter's name (`generics.md` §3.2) | the bound | the bound, and `P1006` | a type parameter named `Of` |
| `in`, `out` | before a type parameter's name, unless `of`, `,` or `>` follows (`generics.md` §3.3) | the variance | the variance, and `P1006` | `<In>`, `<In of X>`: a type parameter named `In` |
| `class` | a type position: `class<T>`, a bare `class` (`generics.md` §11.2) | `class<T>` | `class<T>`, and `P1006` | none: PHP reserves `class` |
| `list` | a type position: `list<T>` (`collections.md` §2) | `list<T>` | `list<T>`, and `P1006` | none: PHP reserves `list` |
| `(bytes)` | a cast (`strings.md` §2) | the cast, `(BYTES) - 1` included | the cast, and `P1006` | none: in Phaenon's syntax a parenthesised constant `bytes` was never read as one |
| `map`, `bytes` | a type position (`collections.md` §2, `strings.md` §2) | Phaenon's type, even where a class `Map` or `Bytes` is imported or declared, which could not be named in a type position, and even over a class's own `@phpstan-type Bytes` | a class name: the class, interface, enum or alias that resolves; where none does, `P2001` with the lower-case spelling, read as Phaenon's type | a class `Map`, `Bytes`, `MAP` |
| `map`, `non-empty-map`, `bytes`, `class` in a `.phn` docblock | the types of its tags, translated for PHPStan (`collections.md` §4) | translated in any case | translated in lower case only; another case is the class PHPStan reads | as in a type position |

Unchanged:
- **PHP's words**: `FUNCTION`, `Int`, `ARRAY{id: int}` in a `type` declaration, `Iterable<int>`,
  `Self`. `Closure(int): string` is PHP's class with a signature, read where the unqualified name
  is written `Closure`, as PHP declares the class (`generics.md` §2.2, `functions.md` §1.1).
- **PHPStan's docblock vocabulary**: `List<int>`, `Non-Empty-String` and `Array<K, V>` in a docblock
  are what PHPStan reads them as, in `.php` and `.phn` alike.
- **The withdrawn words**: `fun`, `is`, `as?`, `concurrently` and `spawn` are `P1001` in any case,
  the one mistake of the construct, which `phn fmt` rewrites as before.
- **Hyphenated names and `list{…}`, `object{…}`**: no Phaenon syntax, in any case.
- **The scan for `type` declarations** of `generics.md` §11.7 reads the keyword in any case: the
  parser still reads `TYPE Row = …;` as a declaration, and a run over a path must find what a run
  over the project finds.

Each step is its own PR:
1. Design: D30, `functions.md` F15, and the sentences of every document that said "in any letter
   case" of a word, or named one in another.
2. The compiler `phn`: `P1006` at each word written in another case, found in the parsed file;
   `map` and `bytes` resolved as class names in another case, in signatures, docblocks and the
   emitter, with `P2001`'s message for one that resolves nothing; `phn fmt` writing the words of
   `P1006` in lower case; `phn migrate` writing lower case where a docblock it lifts does not
   (`@return List<int>` became `List<int>`); the quick-fix of `P1006` in `phn lsp`; the goldens,
   conformance, and the dogfood measured against `main`.
3. The PhpStorm plugin: none. Its lexer erases the words in any case, as the compiler reads them,
   so that it hands PhpStorm's parser what the compiler parses, and the finding comes from the
   compiler.
4. VS Code: none. The grammar reads Phaenon's words in lower case only, which is now the rule.
5. Dogfood: nothing to respell.

*Settled while building step 2 (2026-11-15, phaenon #38):*
- **The type names report `P2001`, not `P1006`.** In another case `Map` is a class name, and what
  is wrong where none resolves is that no class of that name exists: the author may have meant a
  class and left out its import, and the message says both. `P1006` is the finding of a word the
  parser took as Phaenon's. The bare `Closure` is the precedent, `P2001` with the fix in its
  message.
- **A docblock gets no hint.** An unresolved `@param Bytes $b` in a `.phn` is the class PHPStan
  reads there; the checker reports it where it disagrees with the native type (`P4002`), and
  PHPStan reports the class on the output.
- **`phn migrate` reads a docblock's `Map<…>` and `Class<T>` as classes**, as PHPStan does and as
  a `.phn` now does: the lift's check finds that they erase to no `array` and no `string`, and
  they stay in the docblock with a note, where the lift wrote them onto the signature before. The
  opt-in list-types and map-types codemods no longer take a written `Map<K, V>` for an array.
- **A word is compared with its own spelling**, not with its lower case: the parser matches the
  clause words under Unicode's case folding, and `throwſ`, with a long s, is the clause and
  `P1006` too.
- **A lower-case `map` counts as a use of an import named `Map`**, as `map()` does: the rule that
  finds unused imports (`P2013`) errs on the side of a use, so `use Acme\Map;` beside only
  `map<…>` draws no finding.

*Open:* whether the PhpStorm plugin should mark a word written in another case itself, where no
language server runs (the plugin's LSP part is optional); and its reading of `map`, `bytes`,
`list` and `class` inside an erased construct, which compares them in any case, so that
`Map<string, int>` naming a project's class is no class to PhpStorm there (`tooling.md` §6.2).

### M7 — Tequila on Phaenon
- Service by service: the largest, most representative one first, then the rest via the template.
- Public: spec, playground (compile in the browser via WASM build of the Go compiler), docs site.

### Phase 3 (not planned) — native runtime
Only if the language exists, has a conformance suite, and a measured reason. The Go frontend is
reusable; the backend is a separate decision then.

*2026-11-08:* a runtime of Phaenon's own is not where the language is headed, and nothing is
designed toward it. Kotlin, the model such a step invokes, targeted a runtime that existed with
its ecosystem; it did not build one. HHVM, Peachpie and KPHP each ended with a subset of PHP, and
the extensions are the wall: Tequila alone needs `mongodb`, `amqp`, `redis`, `intl` and `sodium`,
and Symfony more. It would also end the exit path D24 promises. The one thing a runtime would buy,
structured concurrency, PHP's own runtime can give when it has a scheduler (D25).

## 4. Working method

- **Design doc → golden tests → implementation → PHPStan-on-output → dogfood.** Every feature.
- `design/decisions.md`: append-only log (date, decision, why, alternatives) — the table in §1 moves
  there once there are more than ten.
- **Oracle-driven correctness**: for everything that is "PHP", `php` itself is the test oracle
  (phpt harness). For everything Phaenon adds, golden files + hand-written semantics tests.
- **Token economy**: mechanical, parallelisable work (phpt classification, stub conversion, codemod
  corpora) goes to subagents; design and checker core stay in the main thread.
- The maintainers' work: design review and decisions, Tequila-side migrations, the bits of PHP
  semantics that need a person who has been bitten (and the ones the oracle can't settle: taste).

## 5. First steps (this week)

1. Remove the stray `go.mod` from the reference clone of php-src.
2. Write `design/language-overview.md` (scope; 2–3 pages).
3. Bootstrap the `phaenon` Go module (`cmd/phn`); start the lexer from `Zend/zend_language_scanner.l` and
   the Pratt table from `zend_language_parser.y`.
4. Build the phpt round-trip harness before the parser is "finished" — it is the compass for M0.
5. Register `phaenon.dev` + the GitHub org; pick the licence.

## 6. Open questions

- In-place output (`.php` beside `.phn`, gitignored) vs separate output directory — affects
  Symfony's autoloading, PHPStan runs, Docker builds. Lean: in-place, gitignored, like `.js` beside `.ts`.
  *Answered by D12 (2026-11-01): a sibling output directory.*
- Licence (MIT? Apache-2?), governance once it's public. *The licence is answered by T15
  (2026-11-06): MIT. Governance stays open.*
- Whether the `design/` docs are published as the spec from day one (recommended: yes, public repo,
  "RFC-style" docs — it costs nothing and makes feedback possible). *Answered by T15: public since
  2026-11-06.*
- **PHP's own `is`** (2026-11-09). When PHP's pattern-matching proposal is voted, `php-versions.md`
  §8 weighs it; from the release that ships it, `$x is <pattern>` is PHP's construct and so
  Phaenon's (D17), with nothing of the operator D26 withdrew carried over.
