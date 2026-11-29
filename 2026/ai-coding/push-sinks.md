# Push-sinks and Danducers -- streaming by pushing chunks

One idea, two shapes. To process an unbounded stream you **push** data through a
chain of small stages. A stage consumes input and produces output (zero, one, or
many items at a time) while carrying internal state. A stage is driven, never
pulling -- it does not wait for more input than it was handed -- and it may **buffer
inputs or outputs internally** as it goes. The stream is closed by a single
explicit **end-of-input marker**; a stage must have emitted everything it ever
will, and consumed everything it ever will, by the time it finishes handling that
marker -- since it is never called again.

The two shapes differ only in whether the stage mutates itself or returns its new
self:

- **Push-sink** -- the *imperative* shape. A stage is an object (or
  `Consumer<Optional<T>>`) that mutates its own state as items arrive and calls a
  stored downstream to forward output. `writeTo`/`accept`-style.
- **Danducer** -- the *functional* shape. A stage is a pure function
  `state × inputs → state × outputs`: it **returns a new state** instead of
  mutating, and reports whether it's waiting for more input. Stages are chained
  *externally* (feed one's outputs to the next's inputs) rather than each holding
  a reference to the next.

Both obey the same end-of-input contract (below). Pick per language/paradigm:
Scratch38-S0036 and Scratchier46-C15004 use the **push-sink** form;
TScript34-P0010 defines the **danducer** form,
TScript34-P0014 uses it to define a TEF parser.

In JavaScript/TypeScript the pull-based `for await...of` iteration protocol
usually covers ordinary streaming; the hand-rolled push/danducer shapes re-scope
to event-driven sources and reusable pure transforms -- see "When native iteration
already does this".

> Recognized general terms: **transducers** (Clojure), **streaming
> state-transducers**, **Mealy machines**, and Reactive Streams
> (`onNext`/`onComplete`). "Danducer" is our specific flavor of the functional
> shape -- see "Danducers vs Clojure transducers".

## The shape

From the TScript34 FAQ:

> The 'Danducer' pattern breaks all stream-processing routines down into state
> machines that 'never block' (except to do computation), but only handle input
> by returning output, an updated version of themselves, and whether they are
> waiting for more input.

"Never block" here means **never suspend waiting for more input or a consumer** --
it does **not** mean each push synchronously drains the whole downstream chain. A
stage is free to buffer inputs or outputs internally (a partial line, a window, a
running count) and return before downstream catches up; that buffer *is* its
state. The only binding guarantee is at the end: **when a stage returns from
handling the end-of-input marker, it must have emitted and consumed everything it
ever will**, because it is never called again.

So the driver's job is simply to deliver pushes in order and send the end marker
*last*, after every data push it made -- not to await full downstream quiescence
between chunks. "Loop over chunks, then EOF" works because the stage sees every
input before the marker and must quiesce on it. What *would* break this is a
concurrent or out-of-order driver that could hand a stage data *after* the end
marker; sequential driving -- or sequentially `await`-ing each `handle`, as the
async TypeScript `Danducer19B` form does -- preserves the ordering.

### Push-sink (imperative)

An imperative-style push-sink holds state internally and forwards
its outputs to a stored downstream sink.

Java `net.nuke24.togetl.util.Sink<T>` (`Scratch38-S0036`):

```java
public interface Sink<T> {
	void accept(Optional<T> item) throws IOException;
	// Optional.of(x) = an item; Optional.empty() = end-of-input, exactly once.
}
```

`Sink<T>` is just a name we picked (probably for compatibility
with old Java that didn't define `Consumer`);
the shape is the same as that of `Consumer<Optional<T>>`.
Or use a `ThrowingConsumer<T, E>` when a step can throw.
For purposes of describing this pattern, it's the shape that matters, not the specific interface.

PHP `Scratchier46-C15004` uses invokable objects instead of an interface
(because a single object with `__invoke` *is* a valid `call_user_func` callback):

```php
class S46_C15004_LineSplitter {
	private $downstream;             // callable(?string):void
	private $pending = '';           // mutable state
	public function __construct( callable $downstream ) { $this->downstream = $downstream; }
	public function __invoke( $chunk ) { /* mutate $this->pending; call downstream */ }
}
```

Where the Java implementation signals end-of-input with `Optional.empty()`,
the PHP version uses `null` (`__invoke(null)`).
Both are valid spellings of the same one-value-is-the-marker shape;
`Optional` felt safer and more idiomatic in Java,
since it forces the caller to confront the empty case,
while `null` felt like the natural absent-value for PHP.

### Danducer (functional, returns new state)

Java `net.nuke24.tscript34.p0010.ducer` (`TScript34-P0010`):

```java
class DucerChunk<T> { final T payload; final boolean isEnd; }   // an item, or the EOF marker

class DucerState2<I, O> {
	final Function<DucerChunk<I>, DucerState2<I,O>> processor;   // the step function
	final DucerChunk<I> passed;   // input not consumed this step (a second output)
	final DucerChunk<O> output;   // what this step emitted

	DucerState2<I,O> process(DucerChunk<I> in) { return processor.apply(in); } // pure
}
```

`process` returns a *new* `DucerState2` (with the next `processor`); nothing is
mutated. A step has two outgoing values: `output` (type `O`) and `passed` (type `I`
-- input handed back unconsumed; see the design caveat). Composition is external --
`DucerUtil.chain(s1, s2)` (and the Scheme `chain-danducers`) wire stages without
either holding a reference to the other.

This is the preferred shape. The older `DucerState` carried an `InputPortState`
with a `queued` (half-consumed input) field, which is strictly worse -- see the
design caveat below.

`ccollect.ts` explores **both** spellings -- `Danducer19A` (pure functional) and
`Danducer19B` (`handle(inputs, isLast, output)`, an OO push-sink) -- but that file
predates/parallels native async iteration; in current JS you'd normally just use
an `AsyncGenerator` (see the closing section).

## End-of-input contract -- the part that matters

A stream carries exactly one end marker. Two rules govern it.

### Rule 1 -- the *driver* ends the stream; a data source does not.

Reaching the end of what's *currently available* is not "the stream is over."
Only the code that owns the source (a file loop, socket, generator, `Nife_Blob`)
knows the input is truly finished, so **only it injects the end marker**.
Producing data must not imply termination, and a stage emitting
"nothing right now" must not be mistaken for the end.

- Java: the driver feeds `Optional.of(chunk)` per block, then explicitly
  `sink.accept(Optional.empty())` when its loop is done -- see `TEFReader`
  (`parser.accept(Optional.of(input)); parser.accept(Optional.empty());`).
  `Optional.of(new byte[0])` is a real (empty) chunk, not an end.
- PHP: `$blob->writeTo($splitter)` hands over byte chunks **only**.
  `Nife_Blob` has no notion of "done" -- it just pushes --
  so the driver must make the separate closing call `$splitter(null)`.
- In the Scheme-flavored thought experiment that kicked this all off,
  a list terminated by `#!eof` means "no more ever"; the empty list `()`
  means "nothing this call, you might get more later."
  `map-until-eof` distinguishes them.

If sources were to self-terminate, you couldn't concatenate feeds (file A then B)
or drive from a partial/interactive source.

### Rule 2 -- a stage forwards the end marker, once, after flushing its tail.

On receiving the marker, a stage must
(1) flush **everything it has buffered from this and any earlier push** --
a trailing line with no final newline, a held-back
window, a running count -- then
(2) pass the marker to downstream **exactly once**.
This is the one place full quiescence is required; mid-stream a stage may defer.
Downstream stages keep state that can *only* be finalized when they see the marker
-- swallow it and the pipeline stalls, or a terminal sink never learns it's done.

- Java `OrgLineSplitter.accept(Optional.empty())`: if `pending` is non-empty,
  emit that final unterminated line, then `downstream.accept(Optional.empty())`.
- PHP `LineSplitter.__invoke(null)`: emit `pending` if any, then call the
  downstream with `null`. The chain is built by nesting constructors --
  `new LineSplitter(new TOGETLTSVParser(new StatementSink($pdo)))` -- so `null`
  propagates sink-ward. `StatementSink` is terminal; its `null` case is a no-op.
- TS `Danducer19B`: a composed handler returns `isLast || isLastA || isLastB`, so
  the end flag flows on. (Editorial: what?  `Danducer198` was probably some
  experiment; I don't remember writing it; maybe we shouldn't even mention it, here.)

**Independence.** "Input reached its end" and "this stage has emitted its final output" are separate facts.
In Danducer terms, a stage may set `output.isEnd` (done producing)
while its input has not yet delivered the end marker;
conversely it may receive input-EOF with
output still pending, which it must then flush (Rule 2).
So forwarding the input end marker downstream says "no more will come" --
it is not the same as this stage being done.
(The older `DucerState` tracked this explicitly as `isDone = input.isClosed && output.isEnd`,
with the invariant you never close input while output is still open;
`DucerState2` leaves it to the per-chunk `isEnd` flags.)

## Danducers vs Clojure transducers

Per the design notes, the Danducer flavor differs from Clojure transducers:

- State is passed/returned **explicitly** -- no mutability required.
- **Multiple inputs** per call (batching), not strictly one at a time.
- Chained **externally**, not by each stage wrapping its downstream (contrast
  Reactive `Publisher`/`Subscriber`).
- Termination is a **plain atomic marker** (`#!eof`, `Optional.empty()`, `null`,
  `isEnd`), not a wrapped "reduced" value -- so "finished early" and "input ended"
  stay distinct, explicit things.

## Composition note

When construcing imperative push-sink chains,
nest the constructors (sink-side) or the `chain(...)` calls (danducer-side) and read it inside-out:

```php
// data flows: blob -> lines -> rows -> db ; driver sends EOF once
$head = new LineSplitter(new TOGETLTSVParser(new StatementSink($pdo)));
$blob->writeTo($head);
$head(null);
```

## Design caveat: accept-or-pass-on, don't hold a half-consumed input

Buffering *internally* is fine and expected -- it's what a stage's state is for.
`LineSplitter` keeps a partial line in `pending`; a windower holds its window.
From the driver's view a push is **fully taken** once `accept`/`__invoke`/`process` returns:
the stage owns everything handed to it and must surface any outputs
not already emitted by the time it returns from handling the end marker
(it won't be called again -- see Rule 2).

Editorial: That's all well and good, but I'm not sure it fits with the title.
Also, the next few paragraphs dive deep into the design of `DucerState` and `DucerState2`.
Perhaps deeper than is warranted for this 'desription of a design pattern' document.
It also comes off as a bit rambling and word-sooupey as it goes on.

`DucerState` had a problem: `InputPortState.queued`, which modeled input as **partially
consumed yet still sitting in the port**, re-feedable on the next call. That
forces every step to drain the queue before consuming new data, and leaves it
ambiguous whether a given push was actually accepted.

The replacement scheme used by `DucerState2`: leftover
is **returned as data, not parked as port state**. Since inputs/outputs are usually
*lists* of items, a step may consume some and hand the rest back on `passed` (it is
not all-or-nothing for the whole push) -- what matters is the remainder comes back
as a `DucerChunk<I>`, typed like input so it can be re-fed or routed.

Structurally `passed` is a **second output channel** beside `output`. But two things
keep it meaning "unconsumed input" rather than an arbitrary side-sink: it's typed as
`I` (the input type), and `DucerUtil.chain` threads only the **head** stage's
`passed` to the composed state (interior stages' `passed` is dropped). So using it as
a general auxiliary output would need the chain to preserve it (or an extra type
parameter); as composed today, the convention -- head's leftover bubbled back to the
feeder -- is load-bearing. Prefer that shape over the older `InputPortState`.

So the two rules are compatible: **buffer freely in your own state, but don't
re-expose a "queued, not-yet-accepted input" to the caller** -- and flush all
buffers on EOF, because there's no next call.

Editorial: In other words, `DucerState2`'s design is better because
inputs that were not and will never be consumed
are explicitly emitted on the 'passed' channel,
whereas `DucerState`'s model was weird/confusing/problematic.

## When native iteration already does this (JS/TS)

In JavaScript/TypeScript this pattern is **largely redundant**, because the
language's iteration protocol *is* this pattern, standardized.
An iterator yields `{ value, done }`:

- **`done: true` is the end-of-input marker.** The `{ value, done }` pair is a
  `DucerChunk`/`Optional`: `done` ≡ `isEnd` ≡ `Optional.empty()` ≡ the PHP `null`
  ≡ Scheme `#!eof`. The distinction between "nothing right now" (`{ done: false,
  value: undefined }`-style or a skipped yield) and "no more ever" (`done: true`)
  is built in.
- **`AsyncIterable` collapses push vs. pull.** An async generator (`async function*`)
  or a `ReadableStream`/Node stream lets an event-driven producer
  push chunks into a queue that a `for await...of` consumer pulls from; the
  runtime does the buffering and the producer/consumer rate-decoupling -- which is
  exactly what a hand-rolled push-sink exists to provide.
- **The driver controls termination.** Returning/completing a generator, or a
  stream's `close()`/`return`, emits the single `done`; a partial read is just
  "not yet," so Rule 1 is enforced by the protocol rather than by convention.

So the axis that actually matters in JS/TS isn't push-vs-pull -- it's
**streaming vs. event-driven**:

- **Streaming** (one thing after another, you want to process sequentially):
  just **pull** -- `for (await chunk of stream) { ... }` over an `AsyncGenerator`
  or `ReadableStream`. This is the everyday default and covers most cases.
- **Event-driven** (the source initiates; you react as things happen -- a socket
  data handler, UI events, a callback the producer invokes): **push** is the
  natural shape, mostly because the push events are more complex;
  there are multiple handler methods, or they take multiple arguments.
  This could be modeled by pulling or pushing some kind of event objects,
  but that can feel less natural.

The line is blurry (a slow event source and a stalled consumer look similar),
but async iteration is the **bridge**: wrap a push source in an async generator to
pull it, or feed a `for await` loop's outputs into a push-sink. So you rarely
hand-roll buffering/backpressure *just to convert between the two* -- that's the
`{ value, done }` protocol's job.

That said, the danducer/push-sink shapes still earn their keep *within* either
world, and especially bridging it:

- For the **transform core** -- a pure `(state, inputs) → (state, outputs)`
  function -- determinism and testing don't depend on transport. Keep the pure
  danducer as the unit under test and drive it from an async iterable (yield each
  output chunk), rather than expressing the transform *as* an iterable.
- For composing **stateful block-at-a-time transforms** (parsers, dedupers, windowers)
  where neither the input nor output is naturally a 1:1 sequence, an
  explicit push/danducer pipeline reads better than nested generators.

The pattern's real job is those stateful many-in/many-out transforms; how the
bytes *travel* (async iterable, stream, callback) is a separate choice, and JS
makes that choice cheap to switch. The `Danducer19A`/`19B` interfaces in
`ccollect.ts` are explorations of the idea, not the recommended current-JS idiom
for ordinary streaming.

## References

- Canonical danducer interfaces: `~/proj/TScript34-P0010/src/main/java/net/nuke24/tscript34/p0010/ducer/`
  (`DucerState`, `DucerState2`, `DucerChunk`, `InputPortState`, `InertDucerProcessor`).
- Push-sink (Java): `~/proj/Scratch38-S0036/.../util/Sink.java`,
  `org/OrgLineSplitter.java`, `org/OrgReader.java`, `tef/TEFReader.java`.
- Push-sink (PHP): `~/proj/Scratchier46/.worktrees/crat15004-master/src/main/php/S46/C15004/`
  (`LineSplitter`, `TOGETLTSVParser`, `StatementSink`, `TOGETLTSVImporter`).
- Danducer (Scheme): `~/proj/TDAR/P0011/2021/06/lisp-playground/danducer-demo.scm`,
  `danducer-eof-terminator.scm`.
- Both forms (TypeScript): `~/proj/TDAR/P0019/packages/ccollect@0.1/ccollect.ts`
  (`Danducer19A`, `Danducer19B`, `ComposedDanducer19B`).
- Definition/rationale: `~/proj/TScript34/P0024/2024/2024-ts34-faq.org`;
  design notes `~/proj/TDAR/P0011/DEVLOG.org`.
- Related: Clojure **transducers**, **Mealy machines**, Reactive Streams
  `onNext`/`onComplete`, UNIX **pipes and filters**.
