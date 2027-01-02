# SIM

In one line: an expandable Rust runtime whose pieces talk through shared values.

SIM keeps a small, steady center and lets useful behavior arrive as libraries.
A codec, view, stream, number kind, model, or device joins the system without
becoming a special case. This brochure is the plain-language tour of what each
piece gives you.

## The constellation by what it does for you

### agents

- **sim-lib-agent** -- The part of SIM that lets an assistant use tools, remember things, and pick which model answers.
- **sim-lib-agent-conduct** -- Validated agent-conduct profile over SIM topology packages.
- **sim-lib-agent-conduct-core** -- Pure, codec-stable agent conduct records for SIM.
- **sim-lib-agent-runner-core** -- The shared rulebook that lets any model, from any provider, plug into SIM the same way.
- **sim-lib-agent-runner-http** -- The connector that lets SIM reach hosted and local models through provider-shaped HTTP profiles.
- **sim-lib-agent-runner-local** -- The piece that lets SIM run a model right on your own machine, in the same process.
- **sim-lib-agent-runner-process** -- The connector that lets SIM use a model or tool that runs as a separate program on your computer.
- **sim-lib-bridge** -- It keeps model-facing BRIDGE packets from leaving or entering SIM unless their local checks agree.
- **sim-lib-capability-pack** -- Content-addressed, authority-bounded runtime capability-pack composition for SIM.
- **sim-lib-continuity** -- Pure, replayable continuity planning for intermittent SIM sessions.
- **sim-lib-cookbook** -- A built-in collection of worked recipes you can browse, search, and actually run inside SIM.
- **sim-lib-forge** -- It compiles a plain-English task into a reusable, checked model program you can trust and cache instead of re-prompting.
- **sim-lib-mcp** -- Library-only MCP surface projection for SIM.
- **sim-lib-mcp-client** -- Modern-first, transport-neutral MCP client for SIM.
- **sim-lib-mcp-http** -- Final-protocol Streamable HTTP adapter for SIM MCP services.
- **sim-lib-mcp-legacy** -- Initialize-era MCP compatibility adapter for SIM.
- **sim-lib-mcp-stdio** -- Bounded request-lifetime stdio adapter for stateless SIM MCP.
- **sim-lib-model-test** -- Loadable self-checking model tasks and honest candidate identity for SIM studies.
- **sim-lib-model-test-packs** -- Immutable public and private-local task packs for SIM model tests.
- **sim-lib-oauth-core** -- Effect-free OAuth 2.1 resource and client state machines for SIM.
- **sim-lib-oauth-http** -- Bounded OAuth metadata and JWK retrieval over SIM HTTP.
- **sim-lib-oauth-jose** -- Local JOSE access-token verification for SIM OAuth.
- **sim-lib-openai-server** -- A gateway that lets OpenAI-shaped clients reach SIM's model and agent surface.
- **sim-lib-provider** -- Discover and select every model-provider seat without coupling provider setup to an agent.
- **sim-lib-provider-cli** -- Loadable provider command surface for the SIM bootloader.
- **sim-lib-roadmap** -- Bounded native SIM value faces for grounded work plans.
- **sim-lib-roadmap-runner** -- Durable journal adapter for SIM work plan executions.
- **sim-lib-search** -- Deterministic, policy-bounded federation and research bundles for SIM.
- **sim-lib-search-http** -- Provider-neutral, policy-bounded HTTP transport for SIM search codecs.
- **sim-lib-server** -- The part of SIM that serves evaluation and agents to callers and streams the replies back.
- **sim-lib-skill** -- The system that describes each thing an agent can do and lets it call that ability like any other command.
- **sim-lib-stream-fabric** -- The layer that lets SIM place work on other machines and share streaming results without minding where they run.
- **sim-lib-web-fetch** -- Policy-gated immutable web capture for SIM.
- **sim-mcp-server** -- A ready-to-run program that lets other assistants reach SIM through the common Model Context Protocol.
- **sim-roadmap-core** -- Pure content-addressed work plan specifications and implementation guides for SIM.
- **sim-roadmap-exec-core** -- Pure execution and reconciliation laws for SIM work plans.
- **sim-roadmap-plan** -- Grounded, explainable compilation of immutable SIM work plans.
- **sim-roadmap-refine** -- Certified, immutable refinement of grounded SIM work plans.
- **sim-source-deck** -- Immutable bounded source-context values for SIM.
- **sim-table-remote** -- The piece that makes a table living on another machine look and act like a local table in SIM.
- **sim-transport-ports** -- Host-neutral socket, DNS, and local IPC ports for SIM transports.

### audio

- **sim-audio-ports** -- Provider-neutral native audio device and plugin realization ports for SIM.
- **sim-lib-audio-dsp** -- Realtime-safe sound sources, sample-rate conversion, and ready-made shaping blocks for an audio signal path.
- **sim-lib-audio-graph-core** -- The patch bay that connects your sound-shaping blocks into one signal flow and renders it start to finish.
- **sim-lib-audio-graph-live** -- The engine that runs your effect chain in real time, feeding a sound card without stutters or dropouts.
- **sim-lib-plugin-clap** -- A way to shape a SIM effect so it looks and behaves like a CLAP plugin, and to run CLAP-shaped effects inside SIM.
- **sim-lib-plugin-core** -- The shared language for describing an audio plugin -- its name, its knobs, and the settings you save and recall.
- **sim-lib-plugin-lv2** -- A way to shape a SIM effect so it looks and behaves like an LV2 plugin, and to run LV2-shaped effects inside SIM.
- **sim-lib-plugin-vst3** -- A way to describe a SIM effect in the shape of a VST3 plugin, worked out entirely in Rust with no native binary.
- **sim-lib-plugin-wasm** -- A way to load audio plugins packaged as WebAssembly and run them as ordinary SIM effects.
- **sim-lib-stream-alsa** -- A stand-in for the low-level Linux ALSA sound system that lets SIM audio run and be tested without real hardware.
- **sim-lib-stream-asio** -- A stand-in for the Windows ASIO low-latency sound system that lets SIM audio run and be tested without real drivers.
- **sim-lib-stream-coreaudio** -- A stand-in for Apple's CoreAudio sound system that lets SIM audio run and be tested without a Mac or its frameworks.
- **sim-lib-stream-cpal** -- A cross-platform sound-card connection for SIM, with a hardware-free default lane and an optional path to real devices.
- **sim-lib-stream-jack** -- A stand-in for the JACK audio routing system that lets SIM connect and be tested without a running JACK server.
- **sim-lib-stream-jack-provider** -- A registrable JACK sound provider for SIM, modeled by default and hardware-gated when real JACK is available.
- **sim-lib-stream-pipewire** -- A stand-in for PipeWire, the modern Linux sound server, that lets SIM connect and be tested without a running daemon.
- **sim-lib-stream-portaudio** -- A stand-in for PortAudio, the portable sound layer, that lets SIM play and be tested without a PortAudio install.
- **sim-lib-daw-session** -- A recording-studio session you can build, arrange, and bounce to audio without opening any studio software.
- **sim-lib-midi-ble** -- A way to find and talk to wireless Bluetooth MIDI controllers, or to rehearse that link from saved fixtures when no adapter is around.
- **sim-lib-midi-core** -- The shared vocabulary of MIDI -- notes, timing, and control messages -- that every other music tool in SIM speaks.
- **sim-lib-midi-live** -- Fast in-and-out buffers that let live MIDI flow through your setup without stalling when things get busy.
- **sim-lib-midi-rtmidi** -- A bridge to the MIDI ports on your computer, with a stand-in mode for testing when no gear is plugged in.
- **sim-lib-midi-shapes** -- A tidy text form for MIDI so events, tracks, and whole files can be written down, read back, and handled as first-class objects.
- **sim-lib-midi-smf** -- Reads and writes ordinary .mid files, the standard way music moves between programs.
- **sim-lib-midi-sysex** -- Makes sense of the maker-specific MIDI messages that carry synth patches and tuning tables, turning raw bytes into readable settings.
- **sim-lib-midi-wasm-frame** -- Compact, frame-safe descriptions of MIDI data ready to hand across to a browser or plugin boundary.
- **sim-lib-music-analysis** -- Looks at a piece of music and reveals its structure -- what chords are sounding, where the pulse is, how passages relate, and which patterns return.
- **sim-lib-music-combinators** -- A shelf of generative players -- arpeggiators, basslines, drum patterns, step sequencers -- that turn simple inputs into steady streams of notes.
- **sim-lib-music-consonance** -- Explains exact score-window sonance and proposes reversible additions without losing musical evidence.
- **sim-lib-music-core** -- The heart of the music world in SIM: notes, chords, melodies, and scores, plus the timeline they live on.
- **sim-lib-music-counterpoint** -- Explains contrapuntal mistakes, maps thematic overlap, and generates bounded reversible companion voices.
- **sim-lib-music-lift** -- Raises a plain MIDI file into something richer -- a readable piano roll, a chord progression, or separated voices.
- **sim-lib-music-lower** -- Takes a structured piece of music and renders it back down into a playable MIDI file.
- **sim-lib-music-notation** -- Moves canonical SIM scores through readable LilyPond and bounded, security-reviewed MusicXML partwise notation.
- **sim-lib-music-serial** -- keeps serial plans immutable, explicit, and honest through realization.
- **sim-lib-music-shapes** -- Gives every music object a readable text form and makes it a first-class object the SIM runtime can hold and match.
- **sim-lib-music-synth** -- A kit of software synthesizers -- from a DX7-style FM engine to modular System 55 and 700 rigs -- that you can play entirely in code.
- **sim-lib-music-transform** -- Reworks musical material with classic and exact score-aware moves, with an identity-addressed edit report every time.
- **sim-lib-music-wasm-frame** -- Frame-safe descriptions of music objects, ready to carry across to a browser or plugin without dragging the whole engine along.
- **sim-lib-pitch-chord** -- Builds chords from notes, scale degrees, or jazz symbols, voices them, and can harmonize a melody for you.
- **sim-lib-pitch-core** -- The basic alphabet of pitch -- notes, note names, octaves, and the distances between them -- that the rest of the theory tools share.
- **sim-lib-pitch-dissonance** -- Scores how tense or restful a group of notes sounds, from several theoretical points of view at once.
- **sim-lib-pitch-namer** -- Names a group of notes in every musical language at once -- and translates a name from one school to another.
- **sim-lib-pitch-namer-forte** -- Gives any group of notes its Forte set-class name, the standard label set theory uses.
- **sim-lib-pitch-namer-jazz** -- Reads and recognises jazz chord symbols, turning names like Cmaj7 or Am7/G into chords and back.
- **sim-lib-pitch-namer-riemann** -- Labels a triad by its function -- major or minor tonic -- in the neo-Riemannian style.
- **sim-lib-pitch-namer-roman** -- Reads a chord in the context of a key and names its scale degree -- I, V7, and so on -- the way theory class does.
- **sim-lib-pitch-ratio** -- Keeps just-intonation style intervals as exact reduced ratios.
- **sim-lib-pitch-scale** -- Defines scales and modes and can snap incoming notes onto the scale you choose.
- **sim-lib-pitch-serial** -- turns one exact chromatic aggregate into trustworthy P, I, R, and RI families without losing provenance.
- **sim-lib-pitch-set** -- Packs a group of pitches into a compact bit pattern and runs the set-theory operations on it fast.
- **sim-lib-pitch-shapes** -- Gives pitches, scales, chords, keys, and strict tone rows a readable text form and makes them objects the SIM runtime can hold.
- **sim-lib-pitch-wasm-frame** -- Frame-safe descriptions of pitch data, ready to carry across to a browser or plugin boundary.
- **sim-lib-serial-core** -- builds serial technique over the symbols the work actually uses.
- **sim-lib-sound-audio-lift** -- Listens to raw audio and works out the notes hiding inside it.
- **sim-lib-sound-bridge** -- Connects MIDI notes to actual sound, deciding which instrument, tuning, and voice each note plays through.
- **sim-lib-sound-core** -- The basic building blocks of sound -- frequency, loudness, and the ingredients of a tone.
- **sim-lib-sound-dissonance** -- Estimates how rough or smooth two or more sounds are together, using established psychoacoustic models.
- **sim-lib-sound-gm** -- The standard General MIDI instrument and drum set, so program numbers map to the sounds everyone expects.
- **sim-lib-sound-render** -- Renders sound, transforms time and pitch, and reports loudness, true peak, and normalization decisions.
- **sim-lib-sound-shapes** -- Gives every sound ingredient -- tones, spectra, timbres, tunings -- a readable text form and makes it a runtime object.
- **sim-lib-sound-spectrum** -- Breaks a sound into its frequencies and measures its character -- brightness, peaks, and how it changes.
- **sim-lib-sound-timbre** -- A library of instrument voices and the filters that colour them, from pure sines to plucked strings and bells.
- **sim-lib-sound-tuning** -- A collection of tuning systems, from modern equal temperament to historical temperaments, that decide the exact pitch of every note.
- **sim-lib-sound-wasm-frame** -- Frame-safe descriptions of sound data, ready to carry across to a browser or plugin boundary.
- **sim-lib-stream-bridge** -- Converts flowing streams between MIDI and audio so one kind of stream can feed the other.
- **sim-lib-stream-file** -- Owns accountable stream files plus bounded, auditable channel mapping and PCM16 conversion.
- **sim-lib-stream-midi** -- Wraps live MIDI sources and sinks so they plug into the SIM streaming pipeline as ordinary packets.

### auto

- **sim-auto** -- A modeled auto-bay command that boots through SIM's loader.
- **sim-codec-uds** -- a safe diagnostic byte-frame reader for automotive UDS and OBD-II data.
- **sim-lib-auto-core** -- the automotive vocabulary SIM uses to name vehicles, shop lanes, effects, and access rules.
- **sim-lib-auto-diag** -- a safe diagnostic fabric that lets SIM read modeled vehicle data and replay it exactly.
- **sim-lib-auto-info** -- a modeled repair-information layer that turns safe workshop fixtures into ranked SIM documents.
- **sim-lib-auto-order** -- a safe modeled work order that shows a whole automotive job without private shop data.
- **sim-lib-auto-parts** -- a modeled parts catalog and ordering layer that keeps supplier effects reviewable.
- **sim-lib-auto-vehicle** -- a vehicle identity lookup layer that keeps workshop data sources behind explicit network contracts.
- **sim-lib-auto-vendor** -- a manifest-driven vendor engine that keeps vehicle-side actions behind explicit proof gates.
- **sim-lib-view-bay** -- A modeled repair bay Scene with checked operator actions.

### codecs

- **sim-codec** -- It is the shared workshop that lets every SIM format read text or bytes in and write them back out.
- **sim-codec-algol** -- It lets you read and write values in familiar infix notation, the ordinary style where symbols sit between their operands.
- **sim-codec-binary** -- It packs any value into a small, tagged stream of bytes and reads it straight back.
- **sim-codec-binary-base64** -- It carries the compact binary form as plain text, so it can travel anywhere only text is allowed.
- **sim-codec-bitwise** -- It writes any value in the smallest, most predictable string of bits, the same value always giving the same result.
- **sim-codec-bitwise-base64** -- It carries the canonical minimal bit-packed form as plain text, so it can travel anywhere only text is allowed.
- **sim-codec-bridge** -- It gives SIM, people, and model seats one checked packet format for requests, replies, reviews, and receipts.
- **sim-codec-chat** -- It reads and writes model conversations -- prompts, replies, and events -- in one neutral, provider-independent form.
- **sim-codec-classfile** -- It turns JVM classfiles into bounded, lossless SIM data that can be inspected, edited, and written back without running Java code.
- **sim-codec-compare** -- the honest scoreboard that tells you when the bit-packed wire format actually beats the plain one, and when it just wastes your time.
- **sim-codec-config** -- It turns small SIM configuration files into ordinary runtime maps and writes those maps back as clean text.
- **sim-codec-doc** -- It reads and writes Markdown, Typst, AsciiDoc, and LaTeX as one structured document value.
- **sim-codec-feed** -- Bounded inert RSS, Atom, and JSON Feed codec for SIM.
- **sim-codec-index** -- It gives the SIM Index one checked wire surface instead of many ad hoc readers.
- **sim-codec-index-vault** -- Pure v2 Markdown bundle codec for complete SIM Index vault projections.
- **sim-codec-javascript** -- It gives SIM a bounded, lossless ECMAScript 2026 frontend whose source evidence survives every downstream decision.
- **sim-codec-json** -- It reads and writes any value as JSON, so SIM data flows through the world's most common interchange format.
- **sim-codec-lisp** -- It reads and writes values in parenthesized s-expression text, the plain nested form where structure is spelled out with brackets.
- **sim-codec-lua** -- It lets SIM read Lua chunks into shared expression forms with source identity kept nearby.
- **sim-codec-mcp** -- It reads and writes the message envelopes of the Model Context Protocol, checking each one is well formed.
- **sim-codec-pratt** -- It gives SIM codecs one shared way to group infix tokens into expression trees.
- **sim-codec-python** -- It admits Python 3.14.6 source into SIM as bounded, lossless syntax without importing a Python runtime.
- **sim-codec-robots** -- Bounded RFC 9309 robots.txt parser and matcher for SIM.
- **sim-codec-search-searxng** -- Pure bounded SearXNG request and response codec for SIM.
- **sim-codec-sql** -- Bounded SQL projection for admitted SIM relational plans and schema evolution steps.
- **sim-codec-typescript** -- It layers bounded TypeScript 7.0.2 and TSX syntax over SIM's JavaScript frontend while keeping compiler-dependent decisions explicit.
- **sim-test-support** -- It is the shared set of helpers the SIM formats use to test that they read and write values correctly.
- **sim-wasm-abi** -- It is the shared handshake that lets SIM pass values to and from sandboxed WebAssembly modules.

### core

- **sim-kernel** -- the small, steady center that lets every SIM piece connect.
- **sim-citizen** -- The layer that lets a domain's own data types show up as first-class, well-behaved values inside SIM.
- **sim-citizen-derive** -- A one-line marker that writes all the wiring needed to make your data type a full SIM value for you.
- **sim-cancel** -- Executor-neutral hierarchical cancellation for SIM request lifetimes.
- **sim-config** -- layered SIM settings stay inspectable because every source becomes the same table-shaped data before it is merged.
- **sim-conformance-core** -- Keep every conformance claim tied to its exact owner, subject, scope, evidence, and revocation authority.
- **sim-cookbook** -- The engine behind SIM's built-in lessons that teach each library from the inside.
- **sim-cookbook-build** -- Portable host build tool for embedding SIM cookbook recipes.
- **sim-host-core** -- Neutral host-port contracts for SIM domain libraries.
- **sim-index-core** -- the checked map that lets every SIM surface describe the same features, examples, and routes.
- **sim-index-vault-core** -- Pure, complete vault projection and exact claim certificates for the SIM Index.
- **sim-lib-net-core** -- The quiet reading room that turns raw web traffic into clean, understandable pieces.
- **sim-lib-net-http** -- Policy-complete blocking HTTP client for SIM capsule transports.
- **sim-lib-protected-state** -- Bounded, binding-authenticated opaque state envelopes for SIM protocols.
- **sim-lib-search-core** -- Pure open search, observation, ranking-evidence, and research bundle records for SIM.
- **sim-lib-surface-card** -- The shared name-translator that presents SIM's tools cleanly to outside systems and people.
- **sim-lib-web-core** -- Pure web capture, representation, selector, policy, and receipt records for SIM.
- **sim-macros** -- A set of labels that let an author declare SIM building blocks in plain Rust and have the wiring written for them.
- **sim-relation-core** -- Open relational domain, row, and canonical identity records for SIM.
- **sim-relation-migrate** -- Checked schema schema evolution programs and adoption attestations for SIM.
- **sim-relation-plan** -- Admission and sealed checked logical relational plans for SIM.
- **sim-relation-schema** -- Validated logical and normalized physical relational schemas for SIM.
- **sim-study-core** -- Pure canonical study identity, evidence, transition, and decision records for SIM.
- **sim-table-core** -- The shared rulebook for naming and requesting table data across SIM.
- **sim-text** -- One lossless home for exact text that may contain code units which ordinary Unicode strings cannot represent.
- **sim-value** -- A friendly toolkit for building and reading the small data shapes that flow through SIM.
- **sim-work-core** -- Turn a bounded change request into deterministic work whose inputs, limits, dependencies, and finish condition are explicit.
- **sim-relation-shape** -- Shape projection and runtime admission for SIM relational records.
- **sim-shape** -- it is the single component that decides whether a piece of data fits a described pattern, and tells you exactly what it found inside.

### math

- **sim-lib-numbers-ad** -- It works out how fast a calculation changes without you ever doing calculus by hand.
- **sim-lib-numbers-arith** -- It lets you add, subtract, multiply, and divide numbers of different kinds together and always get the right answer.
- **sim-lib-numbers-bigint** -- It handles whole numbers of any size, far beyond what an ordinary calculator can hold.
- **sim-lib-numbers-bool** -- It gives you plain true-and-false values that slot neatly into the rest of the math.
- **sim-lib-numbers-cas** -- It lets you work with math as symbols and formulas, not just crunched-down numbers.
- **sim-lib-numbers-cas-diff** -- It does calculus on your formulas, finding derivatives and integrals as tidy new expressions.
- **sim-lib-numbers-cas-eval** -- It takes a symbolic formula and works out its value once you supply what the unknowns stand for.
- **sim-lib-numbers-codec** -- It is how a new kind of number announces itself so the system knows how to read and write it.
- **sim-lib-numbers-complex** -- It gives you complex numbers, the two-part numbers that engineering and physics rely on.
- **sim-lib-numbers-continuation** -- Bounded pseudo-arclength continuation with reviewable predictor/corrector evidence.
- **sim-lib-numbers-core** -- It is the shared groundwork that lets every kind of number in the system behave consistently.
- **sim-lib-numbers-exotic** -- It represents numbers to unlimited precision by unfolding them only as far as you actually need.
- **sim-lib-numbers-extended** -- Normalized double-double scalar and runtime number domain for SIM.
- **sim-lib-numbers-f64** -- It gives you everyday decimal numbers, the fast, general-purpose values most calculations use.
- **sim-lib-numbers-fixed** -- It offers whole numbers in specific sizes, so you can match the exact range and storage a task needs.
- **sim-lib-numbers-float** -- It provides compact decimal numbers that trade a little accuracy for smaller size and speed.
- **sim-lib-numbers-func** -- It turns a function itself into a value you can name, pass around, and call whenever you like.
- **sim-lib-numbers-i64** -- It provides the standard whole numbers, positive and negative, that most counting and indexing use.
- **sim-lib-numbers-implicit** -- Evidence-carrying Radau IIA integration for stiff ODEs and index-1 DAEs.
- **sim-lib-numbers-interval** -- Sealed, evidence-carrying interval certification for SIM.
- **sim-lib-numbers-method** -- Validated bounded numerical method plans and canonical cross-domain evidence.
- **sim-lib-numbers-numeric** -- It solves the hard calculus problems by careful number-crunching when a neat formula is out of reach.
- **sim-lib-numbers-optimize** -- Bounded optimization and evidence-carrying least squares for SIM.
- **sim-lib-numbers-poly** -- Evidence-carrying dense coefficient polynomials for SIM.
- **sim-lib-numbers-prelude** -- It switches on the whole math toolkit in a single step, so everything is ready at once.
- **sim-lib-numbers-quad** -- It measures the area under a curve and estimates slopes by clever, careful sampling.
- **sim-lib-numbers-quantity** -- Exact semantic dimensions, units, and generic physical quantities for SIM.
- **sim-lib-numbers-rational** -- It keeps fractions exact, so one-third really stays one-third instead of a rounded decimal.
- **sim-lib-numbers-rk** -- It follows how a changing system moves over time, step by careful step.
- **sim-lib-numbers-root** -- Bracketed and residual-carrying scalar and vector root finding for SIM.
- **sim-lib-numbers-signal** -- It transforms, combines, estimates, aligns, and safely unmixes sampled patterns with every convention stated.
- **sim-lib-numbers-special** -- Evidence-carrying real special functions for the SIM number stack.
- **sim-lib-numbers-stats** -- It summarizes streams and infers finite sequences without hiding memory, error, or convergence.
- **sim-lib-numbers-tensor** -- It gives you grids of numbers, from simple lists to multi-dimensional blocks, as one kind of value.
- **sim-lib-numbers-tensor-bcast** -- It lets you combine grids of different shapes sensibly, stretching the smaller to match the larger.
- **sim-lib-numbers-tensor-bit** -- It stores big grids of yes-or-no values tightly packed and combines them with logical operations.
- **sim-lib-numbers-tensor-cmplxf** -- It holds grids of complex numbers efficiently, for signal and wave work done in bulk.
- **sim-lib-numbers-tensor-decomp** -- Bounded, evidence-carrying dense matrix decompositions for SIM tensors.
- **sim-lib-numbers-tensor-f32** -- It gives you compact single-precision grids for data and model math that do not need f64 storage.
- **sim-lib-numbers-tensor-f64** -- It gives you fast grids of ordinary decimal numbers, the common case for number-heavy work.
- **sim-lib-numbers-tensor-half** -- It gives you compact half-precision tensor storage with explicit f32 widening for CPU work.
- **sim-lib-numbers-tensor-i64** -- It gives you fast grids of whole numbers that never overflow into wrong answers.
- **sim-lib-numbers-tensor-linalg** -- It does the matrix and vector math behind graphics, data science, and engineering.
- **sim-lib-numbers-tensor-rat64** -- It gives you grids of exact fractions, so array math avoids rounding entirely.
- **sim-lib-compute-auto** -- `sim-lib-compute-auto` gives SIM a stable automatic tensor placement surface that chooses an available compute site without changing the caller's tensor program.
- **sim-lib-compute-cli** -- `sim-lib-compute-cli` gives SIM a loadable `compute` command for inspecting modeled, automatic, and hardware providers without adding another product binary.
- **sim-lib-compute-cuda** -- `sim-lib-compute-cuda` gives SIM an NVIDIA-backed dense tensor site that is loaded only when the local CUDA stack proves it can run.
- **sim-lib-compute-femm** -- `sim-lib-compute-femm` gives SIM a provider-neutral resident sparse linear solver that still has to pass f64 FEMM certificate checks.
- **sim-lib-compute-model** -- `sim-lib-compute-model` gives SIM a deterministic tensor execution site for proving provider behavior before real hardware is involved.
- **sim-lib-compute-rocm** -- `sim-lib-compute-rocm` gives SIM an AMD-backed dense tensor site that is admitted only after HIP and rocBLAS prove the device contract.
- **sim-lib-compute-wgpu** -- `sim-lib-compute-wgpu` discovers portable GPU adapters and exports probe-backed compute sites with retained-device pointwise dispatch.
- **sim-lib-discrete** -- one front door to the whole discrete-math family, where you switch on only the parts you need.
- **sim-lib-discrete-algebra** -- one calculation core that answers many discrete-math questions by changing what "add" and "multiply" mean.
- **sim-lib-discrete-comb** -- count and list every way to arrange or choose things, and give each arrangement its own exact number.
- **sim-lib-discrete-graph** -- model anything as a network of connections and find out how the pieces link, reach, and cost.
- **sim-lib-discrete-rank** -- turn a discrete object into a position and a grade so you can place it, score it, and compare it.
- **sim-lib-discrete-search** -- Search a finite decision space with explicit budgets and a receipt that says exactly what happened.
- **sim-lib-discrete-spectral** -- break a pattern over on-or-off choices into its building blocks and read how it is really shaped.
- **sim-lib-femm-assembly** -- It gathers every small piece of your model into one big system the computer can actually solve.
- **sim-lib-femm-codec** -- It writes your model and its results out as readable text and reads them back without losing anything.
- **sim-lib-femm-core** -- It is the shared vocabulary and foundation every other finite-element piece builds on.
- **sim-lib-femm-field** -- It reads a solved model and tells you the field values anywhere you point.
- **sim-lib-femm-fixtures** -- It is a set of ready-made test problems whose right answers are already known.
- **sim-lib-femm-flow** -- It patiently drives a stubborn, nonlinear model to a settled answer and tells you how it went.
- **sim-lib-femm-function** -- It turns a whole model into a simple knob-in, answer-out function you can call.
- **sim-lib-femm-geometry** -- It is where you draw the two-dimensional shape you want to study.
- **sim-lib-femm-material** -- It is where you say what each part is made of and what is pushing on it.
- **sim-lib-femm-mesh** -- It divides your shape into a fine web of triangles and checks the model makes sense first.
- **sim-lib-femm-ode** -- It follows your model through time as the world around it keeps changing.
- **sim-lib-femm-physics** -- It holds the actual laws of nature the simulation obeys, one set per kind of problem.
- **sim-lib-femm-post** -- It turns a finished solve into the real-world numbers you actually wanted to know.
- **sim-lib-femm-prelude** -- It switches on the whole finite-element toolkit in a single step.
- **sim-lib-femm-query** -- It keeps every FEMM answer path speaking the same model-query language.
- **sim-lib-femm-sensitiv** -- It tells you how much your result would shift if you nudged each design setting.
- **sim-lib-femm-solve** -- It takes a described model all the way to a solved answer and hands you proof it was done right.
- **sim-lib-femm-space** -- It works out the fine geometric details inside each triangle so the solver knows how values vary across it.
- **sim-lib-femm-tape** -- It remembers work already done so repeated solves do not start from scratch every time.
- **sim-lib-interference-compute** -- accurate coherent-wave geometry is reduced on the host so ordinary portable `f32` Tensor operations can evaluate it without large-world phase loss.
- **sim-lib-interference-core** -- this crate validates scalar-wave physics, sampling truth, and bounded work before solving begins.
- **sim-lib-interference-physics** -- Interference observation adapter for shared physics audits.
- **sim-lib-interference-runtime** -- this crate makes certified interference studies ordinary, Shape-checked SIM values without giving up tensor residency or provenance.
- **sim-lib-interference-solve** -- this crate turns an admitted coherent wave problem into a deterministic host phasor field with inseparable solve evidence.

### runtime

- **sim-incremental-core** -- It remembers what a calculation read and names exactly which semantic facts can affect a conclusion.
- **sim-lib-binding** -- It keeps track of what every name in a program stands for, and exactly where that meaning holds.
- **sim-lib-class** -- It gives SIM language-neutral classes with bounded lineage, checked member views, and cache invalidation tied to real descriptor revisions.
- **sim-lib-control** -- It manages how a running program moves -- pausing, resuming, retrying, and recovering when something goes wrong.
- **sim-lib-core** -- It is the shared plumbing every SIM library uses to announce what it offers and get it installed once, cleanly.
- **sim-lib-dispatch** -- It picks the right version of an operation based on the kinds of things you hand it.
- **sim-lib-exec** -- It lets a trusted host run a specific outside process with clear permission and tight limits.
- **sim-lib-function** -- It separates reusable function shape and capture mechanics from the guest-language policy that executes a function body.
- **sim-lib-gc-tracing** -- It reclaims unreachable managed-object cycles with deterministic, explicitly bounded tracing work.
- **sim-lib-incremental** -- It loads incremental calculation into SIM as a capability-gated runtime organ for expression values.
- **sim-lib-lang-cl** -- It lets you write for SIM in familiar Common Lisp style, with the parentheses and forms Lisp people expect.
- **sim-lib-lang-clojure** -- It lets you write for SIM in Clojure style, using EDN data notation and an immutable, functional feel.
- **sim-lib-lang-genconf** -- It generates a steady, repeatable set of test inputs for confirming that language surfaces behave correctly.
- **sim-lib-lang-islisp** -- It lets you write for SIM in ISLISP, the small standardized Lisp with a deliberately compact core.
- **sim-lib-lang-javascript** -- It runs bounded ECMAScript over SIM's shared values and organs without smuggling in a browser, Node, or ambient event loop.
- **sim-lib-lang-julia** -- It lets you write for SIM in Julia style, the notation favored for technical and numerical work.
- **sim-lib-lang-jvm** -- It executes explicitly supplied JVM classfiles through checked verification, linking, managed objects, and capability-scoped SIM runtime services.
- **sim-lib-lang-lua** -- It lets SIM run Lua-shaped source on the shared runtime with clear boundaries around host effects.
- **sim-lib-lang-matrix** -- It gathers every language surface and checks them all against one shared standard so they agree.
- **sim-lib-lang-prolog** -- It lets you write for SIM in Prolog style, stating facts and rules and letting the system find the answers.
- **sim-lib-lang-python** -- It runs bounded, agent-authored Python over SIM values without importing CPython or granting ambient host authority.
- **sim-lib-lang-ruby** -- It lets you write for SIM in an expressive Ruby style, with the readable, block-friendly flavor Ruby is known for.
- **sim-lib-lang-scheme** -- It lets you write for SIM in Scheme, the small, clean Lisp dialect of the R7RS-small standard.
- **sim-lib-lang-typed-lazy** -- It lets you write for SIM in a typed, lazy style where values are checked ahead and computed only when needed.
- **sim-lib-lang-typescript** -- It lets SIM run faithfully erasable TypeScript through the existing JavaScript evaluator while preserving type notation for inspection.
- **sim-lib-logic** -- It lets you state facts and rules, then ask questions and get every answer that fits.
- **sim-lib-machine** -- It gives guest runtimes one bounded instruction-machine skeleton while leaving opcode meaning and language policy to the guest.
- **sim-lib-mutation** -- It lets programs change data in place while keeping every change tracked and permitted.
- **sim-lib-namespace** -- It organizes names into separate modules so large programs do not trip over each other.
- **sim-lib-operation-gate** -- Domain-neutral capability and exact-approval gate for effectful SIM operations.
- **sim-lib-pattern** -- It takes data apart by its shape and handles each case, warning you when a case is missed.
- **sim-lib-sequence** -- It works with collections of items -- even endless ones -- without copying them over and over.
- **sim-lib-standard-core** -- It is the batteries-included default bundle that makes SIM useful the moment it starts.
- **sim-lib-study** -- Domain-neutral durable study lifecycle over sealed coordinates.
- **sim-lib-world** -- Ask which supplied facts matter, compare their semantic effect, and receive an exact causal path without granting observation or mutation.
- **sim-artifact-facet** -- Preserve independent edits while changing only the exact artifact region owned by the caller.
- **sim-lib-journal** -- Domain-free atomic content journal contract for SIM.
- **sim-lib-relation-cli** -- Loadable, checked relational command surface for SIM.
- **sim-list-cell** -- A classic linked-list store that holds items in order so a program can keep and change sequences.
- **sim-list-lazy** -- A list that figures out its contents only when you ask, so huge or endless sequences cost little until read.
- **sim-mutual-projection** -- Two-key copied projections without shared archive authority.
- **sim-relation-site** -- Bounded provider-neutral relation effect site for SIM.
- **sim-storage-port** -- Portable host-directory port contracts for SIM storage.
- **sim-table-db** -- A file-cabinet style store that keeps named values in a tree of folders you reach by path.
- **sim-table-hash** -- A quick name-to-value lookup store that finds any entry by its key almost instantly.
- **sim-table-http** -- It lets a trusted host treat direct HTTP resources as table entries under explicit network permission.
- **sim-table-lazy** -- A lookup table whose values are worked out the first time you ask and then remembered.
- **sim-table-mount** -- It turns several Table and Dir backends into one predictable namespace without weakening each backend's authority checks.
- **sim-table-override** -- A stack of lookup tables where the top layers can cover entries in the ones beneath.
- **sim-table-relation** -- Relation-backed Table/Dir namespace and keyed read-only relation views for SIM.
- **sim-table-sealed** -- Authenticated encryption decorator for SIM Table and Dir backends.
- **sim-ledger** -- clear yearly books with exact money values and balance checks at the center.
- **sim-ledger-cli** -- a direct terminal path from exported books to checked yearly reports.
- **sim-ledger-odb** -- bring LibreOffice Base bookkeeping exports into the ledger model without changing the books by hand.
- **sim-ledger-store-port** -- Provider-neutral relational year-file port for SIM ledger.
- **sim-ledger-test-support** -- Deterministic model mounts for ledger conformance tests.
- **sim-lib-ledger-books** -- a review desk for bookkeeping drafts before they enter the books.
- **sim-lib-ledger-close** -- exact year-end statements from local ledger files.

### stream

- **sim-lib-rank** -- A way to give every item in a well-defined space an exact number, so collections can be ordered and searched.
- **sim-lib-stream-audio** -- The part that turns raw sound samples into observable streams and back again.
- **sim-lib-stream-clock** -- The part that lines up a stream of data with real time or musical beats.
- **sim-lib-stream-combinators** -- The building blocks for reshaping and combining streams of data as they flow.
- **sim-lib-stream-core** -- The shared shape for a run of changing data, so anything that moves can be watched packet by packet.
- **sim-lib-stream-device** -- A hardware-free device sample lane, so sensors can be modeled and tested before any real device is attached.
- **sim-lib-stream-prelude** -- The ready-made bundle that makes SIM's whole streaming toolkit available in one install.
- **sim-lib-stream-wrist** -- Watch and wearable sensor streams that are strict enough for tests without requiring a real wrist device.
- **sim-lib-stream-xr** -- Repeatable glasses sensor streams for XR work without needing a Viture or Halo device on the test bench.
- **sim-lib-topology** -- The part that turns a described network of connected steps into a checked, ready-to-run plan.
- **sim-lib-stream-halo** -- Halo glasses receive compact, timely glance updates while local sensor routes stay private and hardware-independent.
- **sim-lib-stream-host** -- It plugs SIM's live streams into the real audio and MIDI gear on your machine and across your network.
- **sim-lib-stream-viture** -- A local VITURE glasses bridge turns headset pose and display controls into SIM device-stream records.
- **sim-lib-stream-wristbridge** -- A local wrist bridge turns watch exports into SIM worn events without cloud accounts.

### surface

- **sim-cli-core** -- Give command libraries and their dispatcher one shared naming agreement without pulling a bootloader into every command library.
- **sim-lib-hotload** -- Structured offline sandboxed native library builds for SIM.
- **sim-lib-index** -- sim-lib-index lets the SIM command answer what exists, where it lives, and which examples prove it.
- **sim-lib-repl** -- The interactive prompt where you type a line and SIM answers back.
- **sim-run** -- The `sim` program you launch from a terminal to start a SIM session.
- **sim-run-core** -- The part that reads your command line and sets up the SIM session.
- **sim-run-loaders** -- The pieces that let SIM pull in source files, packs, and outside plug-ins.
- **sim-view-tty** -- The library that draws SIM in your terminal and reads your keystrokes.
- **sim-conformance** -- the runnable checklist that proves SIM actually behaves the way its architecture promises.
- **sim-conformance-packs** -- Run named SIM conformance checks over explicit facts and receive exact, reproducible evidence identities.
- **sim-nest** -- the single starting point a developer adds to reach every part of the SIM runtime.
- **sim-projection-admission-protocol** -- Bind each message between a projection producer and its parent to the admission attempt they share.
- **sim-codec-odf** -- LibreOffice files can carry local office documents without hiding what falls outside the portable model.
- **sim-codec-ooxml** -- Office file packages can move through SIM without hiding what the portable model cannot keep.
- **sim-lib-deck** -- presentation content stays portable before it enters a slide file or hosted editor.
- **sim-lib-doc-core** -- the small document spine that office codecs, stores, views, and sites share.
- **sim-lib-doc-ledger** -- a careful handoff from office evidence to accounting reviews.
- **sim-lib-doc-markup** -- article files enter the office document flow through the same markup body.
- **sim-lib-doc-site** -- the office bridge that makes external document places loadable without making them the frontend.
- **sim-lib-doc-store** -- a local office document cache that keeps edits tied to the ledger that produced them.
- **sim-lib-doc-surface** -- a suite-facing document surface that turns office records into renderable panes and checked edits.
- **sim-lib-doc-web** -- Durable web-capture evidence adapters for SIM office documents.
- **sim-lib-gantt** -- local project schedules that can be checked and reopened without a vendor system.
- **sim-lib-mail** -- mail and calendar records stay useful without carrying private bodies around.
- **sim-lib-office-pack** -- It packages a closed ledger year into review-ready office exports without sending anything live.
- **sim-lib-sheet** -- spreadsheets keep exact local values before any vendor file format enters.
- **sim-site-libreoffice** -- LibreOffice automation stays optional, permissioned, and outside the runtime process.
- **sim-site-msgraph** -- Microsoft Graph documents can enter SIM through a modeled-first office site.
- **sim-site-sharepoint** -- SharePoint lists and drive folders become reviewable SIM office records.

### tooling

- **sim-check-pack** -- Invoke an exact native SIM conformance pack without serializing the checker owner's authority.
- **sim-check-pack-ubuntu-pc** -- Turn only a platform owner's verified Ubuntu native evidence into the exact conformance-pack input the checker accepts, or refuse atomically and name what is missing.
- **sim-check-pack-xtask** -- Run a native SIM conformance-pack check as its own isolated command, without pulling checker dependencies into the shared xtask build.
- **simdoc** -- Regenerate and check a repository's generated documentation from a toolchain and dependency closure that is verified byte for byte before it runs.

### web

- **sim-lib-intent** -- it turns a click, drag, or typed edit into a clear request the system can check before anything changes.
- **sim-lib-scene** -- it is the portable picture of what should appear on screen, saved as plain data you can inspect and share.
- **sim-lib-view** -- it decides how any value should be shown and edited, and always has a sensible default ready.
- **sim-lib-view-agent** -- it lets you wire up and watch a network of agents on a canvas, live, alongside the agents themselves.
- **sim-lib-view-bridge** -- it lets people review and change BRIDGE packets in the same form agents use.
- **sim-lib-view-codec** -- it shows one value written several ways at once and lets you inspect how it matches a shape.
- **sim-lib-view-continuity-phone** -- Replayable phone interaction surface for SIM continuity turns.
- **sim-lib-view-daw** -- it brings a full music studio -- timeline, mixer, effects, and synths -- into the browser workspace.
- **sim-lib-view-device** -- it turns open surface claims into a clear device envelope, so small screens and wearable edges degrade honestly.
- **sim-lib-view-doc** -- it is a writing surface where article structure, equations, figures, source text, and live results stay together.
- **sim-lib-view-estate** -- Reversible SurfaceCodec scenes for the SIM estate organ.
- **sim-lib-view-interference** -- it opens a solved interference field as an honest heatmap you can inspect, edit, and recompute without losing the evidence behind the picture.
- **sim-lib-view-math** -- it turns numbers, scalar fields, matrices, and formulas into bounded plots and grids you can see and adjust.
- **sim-lib-view-search** -- Offline, evidence-preserving search audit surface for SIM Web.
- **sim-lib-view-spatial** -- Glasses surfaces get the right SIM Scene form for stereo panels, mono HUD cards, and simple mirrored displays.
- **sim-lib-view-wasm-frame** -- it is the local helper that renders a value to a screen picture, folds your gestures into edits, and commits them in place.
- **sim-lib-view-worktable** -- Rebuildable projection for reversible expedition products.
- **sim-lib-view-wrist** -- Round watch glance budgets that reuse the shared device glance path for haptic wrist feedback.
- **sim-lib-web-bridge** -- it is the pipe that carries your edits out and the fresh pictures back, no matter where the runtime actually runs.
- **sim-lib-web-layout** -- it holds the whole arrangement of your workspace -- panes, tabs, and docks -- as data you can save and restore.
- **sim-web-shell** -- Host-neutral routing and reversible-session library for the SIM WebUI shell.

## Every crate at a glance

### sim-agent-net

#### sim-lib-agent

The part of SIM that lets an assistant use tools, remember things, and pick which model answers.

This is the home base for agents inside SIM. It brings together the pieces an assistant needs to do real work: the tools it can call, the memory it keeps between turns, the patterns that shape its behavior, and the fixtures for trying things out safely. It also decides where a model request actually runs, choosing from a catalog of placements you have set up, whether that is a model on your own machine or one reached across a network. When a request has been answered once, it can keep that reply and hand back the same result for the same question, so you are not paying to ask twice. Everything stays fair and orderly when many requests arrive at once.

#### sim-lib-agent-conduct

Validated agent-conduct profile over SIM topology packages.

Turn a delivered `.simtopo` package into an agent conduct without inventing a second workflow engine. Certification proves the public frame boundary, Card coverage, outcome routes, roles, capabilities, and finish-or-stop admission. Execution remains the job of SIM's topology engine, including exact stepping and resumable continuations. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-agent-conduct-core

Pure, codec-stable agent conduct records for SIM.

Build resumable agent protocols without importing an agent runtime. Open symbols keep steps, roles, outcomes, events, usage, and stops extensible. Integer, unit-qualified usage avoids floating-point accounting. Pointwise limits compose safely across caller, agent, and conduct layers. Canonical SHA-256 journal records detect gaps and divergent duplicates. Citizen registration supplies Shapes and codec-stable read constructors. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-agent-runner-core

The shared rulebook that lets any model, from any provider, plug into SIM the same way.

This crate sets the common ground that every model connection in SIM agrees on. It describes what a request to a model looks like, what a finished reply looks like, and how progress can arrive piece by piece while an answer is still being written. It also describes how a model announces what it can do and how the system picks one model over another when several could answer. None of this is tied to a particular company or service. Because the shape is fixed and neutral, one place can swap a local model for a hosted one, or route between several, without any of the surrounding code needing to learn a new set of terms.

#### sim-lib-agent-runner-http

The connector that lets SIM reach hosted and local models through provider-shaped HTTP profiles.

This crate lets SIM talk to a model that lives behind a web address. You point it at a service, and it handles the back-and-forth: sending your request, reading the reply, and passing along partial text as it streams in so you do not wait for the whole answer. It understands hosted OpenAI and Anthropic services, local Ollama, LM Studio, and Lemonade servers, and other OpenAI-compatible endpoints. It also takes care to keep sensitive parts of a request, such as keys and private content, from leaking into logs and traces. From SIM's point of view, each provider becomes just another runner it can call.

#### sim-lib-agent-runner-local

The piece that lets SIM run a model right on your own machine, in the same process.

This crate installs a modeled local runner inside SIM, registered under a local placement so agents can send work to it. It needs no model files and makes no outside contact, which makes it a safe, predictable default for trying things and for tests where you want the same answer every time. Real local execution uses the subprocess runner, loopback HTTP runner profiles, or a sandboxed wasm model guest loaded only after capability checks pass. The runner announces what it offers, including whether it can stream and whether replies can be reused.

#### sim-lib-agent-runner-process

The connector that lets SIM use a model or tool that runs as a separate program on your computer.

This crate lets SIM drive a model by launching a local program and talking to it through its input and output. SIM sends the request in, the program does its work, and SIM reads the result back. It supports both a plain text conversation and a structured exchange where the request and reply are passed as JSON, and it can read the program's output line by line so streamed answers arrive as they are produced. This is the natural way to wire in a command-line model tool, a script, or any local helper that reads a request and prints a reply, without that tool needing to know anything about SIM.

#### sim-lib-bridge

It keeps model-facing BRIDGE packets from leaving or entering SIM unless their local checks agree.

This crate is the runtime guard around BRIDGE packets. On send, it stamps a stable identity, proves the line form can be read back, checks that every byte belongs to the packet, and runs the same receive checks the other side will use. When an answer comes back, it reads the final model content as another BRIDGE packet and checks the move, parts, capabilities, and declared return contract before accepting it.

#### sim-lib-capability-pack

Content-addressed, authority-bounded runtime capability-pack composition for SIM.

Compose loadable SIM behavior as a content-addressed graph, not a hard-coded room type. Imports only diminish authority and the complete closure is checked before load. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-continuity

Pure, replayable continuity planning for intermittent SIM sessions.

`sim-lib-continuity` turns an intermittent multi-role session into durable, replayable data. Plans declare services, fallbacks, freshness, retention, disclosure, and network limits. A pure reducer then emits intents for a host to interpret; candidate routes never become capabilities. Fenced journal appends make restart and hostile replay deterministic without introducing another log. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-cookbook

A built-in collection of worked recipes you can browse, search, and actually run inside SIM.

This crate turns SIM's recipe collection into live commands you can use while the system is running. You can list the books and chapters, look up a specific recipe, search across them, and step to the next one in a sequence. Recipes are more than reading material: a recipe can be run, and when it runs SIM reads its setup, carries it out, and checks that the results match what the recipe promised. That makes each recipe a small, self-checking example rather than a snippet you copy by hand and hope works. The same shared collection feeds the command line, the web view, and the help and browse surfaces, so everyone sees one consistent set of examples.

#### sim-lib-forge

It compiles a plain-English task into a reusable, checked model program you can trust and cache instead of re-prompting.

FORGE turns prose into a named, verified artifact. You hand it a task in ordinary language; it lifts that prose into a BRIDGE packet, confirms the packet is well-formed and types its own output, then checks the answer contract with real verifiers before the result is trusted. A task that passes becomes a golden artifact with a stable identity, so the next caller fetches the compiled program instead of asking a model to interpret the same words again. It also routes work to a cheap model first and only escalates when a check fails, and it can measure whether compiling actually helped.

#### sim-lib-mcp

Library-only MCP surface projection for SIM.

The Model Context Protocol is a common way for assistants to discover and invoke tools and resources. This crate takes SIM's internal catalog, browse cards, and skill descriptions and presents them through one immutable application service. Each decoded request arrives with a fresh execution context and complete caller, negotiation, and cache facts. The same canonical path performs lookup, argument Shape checking, execution, content validation, and result mapping without retaining connection state. SIM's tools and skills become visible to any assistant that speaks this common protocol. Sensitive internals are filtered out. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-mcp-client

Modern-first, transport-neutral MCP client for SIM.

Start modern, fall back safely before application traffic, and project HTTP or stdio peers into the same SIM runtime objects. `sim-lib-mcp-client` brings validated discovery, Card import, one callable path, bounded MRTR, checked subscriptions, cancellation, deadlines, ledger events, and principal-scoped caching without duplicating transports or credentials. It is deliberately boring where security matters: no speculative replay, no icon fetches, no cache of partial or effecting results, and no ambient input or persistent-storage authority. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-mcp-http

Final-protocol Streamable HTTP adapter for SIM MCP services.

Put the stateless SIM MCP service behind a real HTTP boundary while retaining the same typed application outcome as direct invocation. The adapter validates origin and wire authority before dispatch, supports backpressured JSON or SSE, and cancels exactly the request whose delivery disappears. Client traffic uses SIM's bounded, policy-complete HTTP organ with credentials marked sensitive. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-mcp-legacy

Initialize-era MCP compatibility adapter for SIM.

The adapter retains initialize-era negotiation and shutdown facts, then constructs a complete immutable request context and calls the canonical stateless MCP service. compatibility behavior is isolated and removable. Modern and compatibility clients share the same service dispatch and validation path. Connection state cannot leak into the reusable service object. Use this package at an old MCP connection boundary. New integrations depend directly on `sim-lib-mcp`. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-mcp-stdio

Bounded request-lifetime stdio adapter for stateless SIM MCP.

Run modern or compatibility MCP peers over real stdio while keeping the application service stateless. `sim-lib-mcp-stdio` supplies strict bounded JSON line framing, isolated request cancellation, out-of-order execution, one ordered writer, stderr-only diagnostics, discovery-aware process clients, and explicit compatibility construction policy. Use it when a bootloader or process host needs a trustworthy stdio boundary--not another protocol implementation or a connection-shaped authority cache. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-model-test

Loadable self-checking model tasks and honest candidate identity for SIM studies.

Know exactly which callable model product produced every study observation. SIM preserves seats, artifacts, routes, harness revisions, and hosted epochs in one canonical candidate revision while keeping credentials and endpoints out. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-model-test-packs

Immutable public and private-local task packs for SIM model tests.

Grow model-test task data without changing an engine. Each public pack binds licenses, toolchain, lockfile, complete source closure, graders, work bounds, and exact smoke-through-reproduction selections to an immutable epoch rebuilt from Git objects. Private task bytes stay behind a control-plane loader and cannot enter public registry or export records. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-oauth-core

Effect-free OAuth 2.1 resource and client state machines for SIM.

`sim-lib-oauth-core` validates resource and authorization-server metadata, builds PKCE S256 authorization requests, checks issuer/state/resource binding, and returns immutable verified principals. Secrets are opaque and redacted. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-oauth-http

Bounded OAuth metadata and JWK retrieval over SIM HTTP.

`sim-lib-oauth-http` makes every metadata/JWK byte cap, redirect decision, refresh interval, and stale-key generation visible. It accepts only HTTPS discovery targets and composes the constellation's one HTTP policy boundary. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-oauth-jose

Local JOSE access-token verification for SIM OAuth.

`sim-lib-oauth-jose` verifies signed JWT access tokens against bounded injected JWK sets with explicit algorithms, key ids, rotation generations, and clock skew. It performs no network or storage I/O and never formats token bytes. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-openai-server

A gateway that lets OpenAI-shaped clients reach SIM's model and agent surface.

Many programs already know the request and response shapes used by OpenAI-style model services. This crate gives SIM a gateway in that shape for chat, response, embedding, model listing, streaming, replay, and inspection flows. It also includes SIM fixture and subset routes for file records, audio transcription and speech, image references, and text-vector search, so tests and demos can exercise those object families without pretending to be a full media or multipart provider. Stored responses can be fetched again by id, replayed, or branched for inspection. The model listing reports the models SIM actually has available, so local, fixture, and remote model entries appear together when they are installed.

#### sim-lib-provider

Discover and select every model-provider seat without coupling provider setup to an agent.

Open family and seat cards describe provider identity, principals, endpoints, harnesses, and limits without baking a vendor list into SIM. A narrow adapter contract discovers available seats and opens a selected seat through the shared model runner interface.

#### sim-lib-provider-cli

Loadable provider command surface for the SIM bootloader.

Operator-facing parsing and rendering for provider inventory and status without copying registry, authentication, probing, opening, or fan-out behavior into the bootloader. Output is bounded and safe for terminals and automation. CLI behavior stays a thin projection over one provider authority. Credentials and private transport details never enter inventory output. New provider adapters remain discoverable without bootloader changes. This crate is the command surface for sim-lib-provider. The bootloader loads it; provider policy and installed adapters remain with their existing owners. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-roadmap

Bounded native SIM value faces for grounded work plans.

`sim-lib-work plan` makes work plan reading, grounding, planning, exact comparison, certified refinement, rendering, and bounded explanation ordinary SIM values. Every operation is pure and Shape-checked: callers retain the source bytes and host authority, while the library returns reviewable values or typed refusals. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-roadmap-runner

Durable journal adapter for SIM work plan executions.

One bounded, redacted, canonical record family captures every work plan execution decision. Cause-only semantic deltas avoid copied carry state, persistent evidence-set roots avoid linear reference lists, and verified snapshots bind exact reducer state to the covered head. Replay verifies identity, order, legality, retention roots, and complete object closure without repeating an effect. The same runner loads bounded plan-refiner and implementer conduct as content-pinned data while strict public validators retain authority over grounding, descent, promise coverage, limits, and admission.

#### sim-lib-search

Deterministic, policy-bounded federation and research bundles for SIM.

Search several open or local sources without letting timing, failure, or model influence disappear. SIM freezes authority and budgets before dispatch, keeps partial provider evidence, fuses exact URI clusters with an auditable shared RRF implementation, and turns only independently captured page selectors into research evidence. Every omission stays typed and replayable. The same product is loadable as `sim search` and projected from exact Skill Cards through MCP. Query, fetch, research, and store-only show return one canonical record identity across live-fake, cassette, and offline execution. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-search-http

Provider-neutral, policy-bounded HTTP transport for SIM search codecs.

Turn any safe `SearchWireCodec` into a discoverable Retriever and Tool without changing agents, CLI, or MCP code. Each configured site has explicit concurrency, interval, timeout, response, pagination, and egress limits. Live calls and cassette replay share stable search records, while secrets remain behind an opaque principal reference and never enter cards, cache keys, captures, or audit. The fixture recipe demonstrates the extension seam before any provider adapter is selected. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-server

The part of SIM that serves evaluation and agents to callers and streams the replies back.

This crate lets SIM act as a service. A caller can ask it to evaluate work, receive replies as a stream, and run agent loops, all across the runtime. It provides the places where work can run, whether locally, as a coroutine, through a pipeline, in a loop, or spread across a fabric, along with the routing, connections, and conversational drivers that carry requests in and answers out. By default it stays entirely in-process and opens no network at all, which keeps a plain setup simple and closed. When you actually want to accept requests over the network, an HTTP transport is available as an explicit opt-in, and inbound triggers are added the same deliberate way.

#### sim-lib-skill

The system that describes each thing an agent can do and lets it call that ability like any other command.

A skill is any capability an agent can reach for: a tool, a model, a stored memory, a retriever, a judge that scores answers, a router that picks a path, and more. This crate gives every skill a clear description that pairs a stable name with the shape of what it takes in and gives back, along with rules about caching, recording, and privacy, and the backend that actually runs it. Skills are gathered into a registry and then behave like ordinary callable objects, so an agent invokes an ability the same simple way whether it lives in a fixture, a web service, a local program, or another assistant. Optional pieces select which backends and integrations you want.

#### sim-lib-stream-fabric

The layer that lets SIM place work on other machines and share streaming results without minding where they run.

This crate lets SIM spread evaluation across a group of machines while the code asking for that work stays unaware of where it happens. It carries streams between peers, packing them into bounded messages for the trip and unpacking them on arrival, with control signals to open, advance, pause, cancel, and report on each stream. Its central idea is simple: a finished reply is saved by the exact question that produced it, so any machine that already holds that answer can serve it, and asking becomes a matter of finding who holds a given result rather than tracking a routing map. Because a saved answer never changes, the record of who holds what needs no central agreement and heals itself by replaying its log. Sensitive inputs are hidden before work is placed elsewhere.

#### sim-lib-web-fetch

Policy-gated immutable web capture for SIM.

Capture a landing page through explicit egress, robots, redirect, media, rate, and research-budget decisions. Keep the raw exchange and every normalized representation content-addressed in caller-owned storage, then replay it offline without touching DNS or a socket. Model-facing text is fenced to the exact evidence identity, so hostile page text remains data. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-mcp-server

A ready-to-run program that lets other assistants reach SIM through the common Model Context Protocol.

This crate is a standalone program that puts SIM on the other end of the Model Context Protocol, the shared way assistants discover and call tools. You start it, it reads its options, and it builds a running SIM with the protocol's codec and library already in place, then serves that protocol over a standard input and output channel. The result is a single command that exposes SIM's tools and skills to any assistant able to speak this protocol, with no extra assembly on your part. It is the packaged, launch-and-go form of SIM's protocol support, meant to be pointed at and used rather than built up from parts.

#### sim-roadmap-core

Pure content-addressed work plan specifications and implementation guides for SIM.

`sim-work plan-core` turns authored intent into small, immutable values. Each revision pins its imports, bounds its size, names its acceptance obligations, and gives implementers reviewed guidance tied to exact source evidence. The crate deliberately stops at meaning. Sketches are useful guidance, never proof; acceptance projects into SIM's shared Claim vocabulary without smuggling execution state into the work plan; canonical identities remain stable when unordered authored collections are inserted in a different order. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-roadmap-exec-core

Pure execution and reconciliation laws for SIM work plans.

`sim-work plan-exec-core` gives work plan runners and auditors one shared set of execution laws. It turns observations into deterministic state and explicit effect requests while keeping authority, adapter handles, and I/O outside the crate. Strict correlation checks and a forged-success-resistant receipt gate make reconciliation reusable across local runners, supervisors, and audits. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-roadmap-plan

Grounded, explainable compilation of immutable SIM work plans.

Turn authored intent plus exact source witnesses into a deterministic, inspectable plan. Every ready phase, blocker, invalidation, promise, and completion decision traces to bounded facts rather than scheduler state. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-roadmap-refine

Certified, immutable refinement of grounded SIM work plans.

Pure refinement admission derived from exact grounded phase facts. A valid proposal yields one content-addressed successor and a verifiable strict-descent certificate; invalid rank, scope, or acceptance changes return structured refusals without mutation. Refinement cannot manufacture its own complexity evidence. Every accepted split preserves the parent acceptance boundary. Failure is effect-free and leaves the original work plan untouched. This crate owns refinement mathematics and records only. Models may propose, adapters may store, and runners may execute, but none of those authorities live here. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-source-deck

Immutable bounded source-context values for SIM.

Build compact source decks whose declarations, excerpts, and specimens are tied to exact immutable bytes. Every relationship is checked before an identity is minted, limits are explicit, and incomplete syntax evidence stays visibly incomplete. The value is deterministic and portable across hosts and checkouts. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-table-remote

The piece that makes a table living on another machine look and act like a local table in SIM.

This crate lets SIM treat a table that actually lives somewhere else as if it were right at hand. It presents a remote table as an ordinary table object, so the code that reads and works with it does not need to know the data sits on another machine. Alongside the table it provides a small record that describes what the remote table is, and the adapter that connects the local view to the remote source behind it. The effect is that distance disappears from the caller's point of view: you work with the table through the same everyday moves you would use for one held locally, and the crossing of the gap is handled underneath.

#### sim-transport-ports

Host-neutral socket, DNS, and local IPC ports for SIM transports.

Run unchanged SIM protocols over deterministic modeled networks or an explicitly bound platform capsule. Script fragmentation, loss, pressure, resolution failures, collisions, cancellation, and half-close without touching the host. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

### sim-audio-daw

#### sim-audio-ports

Provider-neutral native audio device and plugin realization ports for SIM.

One strict boundary keeps native media APIs out of audio semantics while making device and plugin failures, realtime budgets, and lifecycle behavior testable. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-audio-dsp

Realtime-safe sound sources, sample-rate conversion, and ready-made shaping blocks for an audio signal path.

This is a stocked shelf of the signal tools an audio project reaches for again and again. It supplies PolyBLEP bandlimited oscillators and a fixed-state polyphase resampler alongside level and pan controls, click-free smoothing, one-pole, biquad, and state-variable filters, delay, chorus, flanger, vibrato, compression, gating, limiting, soft clipping, and waveshaping. Every callback component is plain math with its storage prepared in advance, so it behaves the same in a preview and a live graph.

#### sim-lib-audio-graph-core

The patch bay that connects your sound-shaping blocks into one signal flow and renders it start to finish.

This is the wiring layer that turns separate processors into a working chain. You add nodes, say how many audio channels each one carries, connect them, and prepare the whole graph for a chosen sample rate and block size. Then you can render a stretch of sound offline, one block at a time, and get exactly the same result every run. There is no sound card involved and no timing luck: it is a clean, repeatable way to describe a signal path and hear what it produces. That makes it ideal for building effect chains, testing them, and previewing mixes before any hardware is in the picture.

#### sim-lib-audio-graph-live

The engine that runs your effect chain in real time, feeding a sound card without stutters or dropouts.

This is the piece that takes a prepared signal path and runs it live, inside the tight timing window a sound card gives you. It sets up its memory ahead of time so the steady playback path never stops to allocate, which is what keeps audio free of clicks and gaps. Control changes and audio blocks travel through bounded queues, so a slow moment in one part cannot flood the others. It also carries a transport snapshot tied to the stream clock, so playback position stays honest. In short, it is the bridge between a designed chain and the moment-to-moment callback that actually makes sound.

#### sim-lib-plugin-clap

A way to shape a SIM effect so it looks and behaves like a CLAP plugin, and to run CLAP-shaped effects inside SIM.

This crate lets a SIM audio processor wear the CLAP plugin format. By default it works entirely in Rust, with no external SDK and no compiled binary: it builds CLAP-style descriptors that spell out an effect's identity and parameters, and it hosts a SIM processor shaped to that descriptor so it runs in-process. That keeps the whole thing testable on any machine, with no plugin scanning or native hosting required. An optional host feature adds a provider seam for capability-checked loading through an explicit host, so you can extend toward outside CLAP content without pulling an SDK binding into the core.

#### sim-lib-plugin-core

The shared language for describing an audio plugin -- its name, its knobs, and the settings you save and recall.

This is the common ground every plugin format in SIM stands on. It describes a plugin in plain terms: what it is, how many channels it handles, and the list of parameters it exposes. Each parameter carries its range and a default, and it can translate between the plain value a musician reads and the normalized value a host expects. It also holds plugin state, so a patch of settings can be captured, written out, and loaded back exactly as it was. Because it adapts a plugin onto the audio graph node contract, a described plugin can take its place in a signal chain like any other block.

#### sim-lib-plugin-lv2

A way to shape a SIM effect so it looks and behaves like an LV2 plugin, and to run LV2-shaped effects inside SIM.

This crate lets a SIM audio processor take on the LV2 plugin format, the open standard common on Linux. By default it works purely in Rust, with no external SDK and no compiled binary: it builds LV2-style descriptors, complete with the audio and control ports that describe how sound and parameters flow, and hosts a SIM processor shaped to match so it runs in-process. That keeps everything testable without an LV2 development package installed. On Linux, an optional host feature adds a provider seam for capability-checked loading through an explicit host, so you can reach toward outside LV2 content without adding an SDK binding to the core.

#### sim-lib-plugin-vst3

A way to describe a SIM effect in the shape of a VST3 plugin, worked out entirely in Rust with no native binary.

This crate lets a SIM audio processor be laid out in the VST3 plugin format, the standard many studios rely on. It works as a modeled tier: pure Rust, no external SDK, no compiled `.vst3` file. From a SIM effect it produces VST3-style descriptors, including the audio buses that carry sound in and out, and it translates those into the shared plugin description SIM uses everywhere else. Native hosting and binary export are not part of this crate; a scope report spells out plainly what an outside native provider would need. What you get today is a clean, testable way to express an effect in VST3 terms without any SDK or platform hosting in the loop.

#### sim-lib-plugin-wasm

A way to load audio plugins packaged as WebAssembly and run them as ordinary SIM effects.

This crate lets SIM host audio plugins that ship as WebAssembly modules -- small, portable, sandboxed programs that run the same across machines. The default build reads a plugin's manifest and exposes its type surface, so you can inspect what a module offers without pulling in any runtime. Turning on the runtime feature adds a wasmtime-backed host that instantiates the module and runs it as a SIM plugin instance and audio graph node, taking its place in a signal chain like any built-in block. An optional feature also allows a capability-checked fallback that hands loading to an explicit host provider, keeping control over what is allowed to run.

#### sim-lib-stream-alsa

A stand-in for the low-level Linux ALSA sound system that lets SIM audio run and be tested without real hardware.

This crate models ALSA, the direct sound layer beneath most Linux audio, entirely in Rust. It does not touch a real sound card; instead it serves steady, made-up PCM devices that behave predictably every run. It understands the device names Linux users know -- `default`, `hw:` and `plughw:` -- reports what those devices can do, hands back a plan for opening them, and bridges playback into the audio graph while recording captured sound as stream packets. Because there is no real driver and no library to install, an audio project can be built and checked anywhere, and a native adapter can later fill the same model from actual hardware.

#### sim-lib-stream-asio

A stand-in for the Windows ASIO low-latency sound system that lets SIM audio run and be tested without real drivers.

This crate models ASIO, the low-latency driver interface Windows studios rely on, entirely in Rust. It links to no SDK and touches no real driver; instead it serves steady, made-up driver enumeration that behaves the same every run. It reports the ASIO drivers a host would see, hands back a plan for opening a stream, and bridges ASIO-style process callbacks into the audio graph. Because the same graph code can run against this model under Linux testing and against a native driver on Windows, an audio project keeps one code path across very different machines. A native adapter would target Windows and fill the same model from real driver enumeration.

#### sim-lib-stream-coreaudio

A stand-in for Apple's CoreAudio sound system that lets SIM audio run and be tested without a Mac or its frameworks.

This crate models CoreAudio, the sound layer beneath macOS, entirely in Rust. It binds to none of Apple's frameworks and touches no real device; instead it serves steady, made-up PCM devices that behave the same on every run. It presents those devices in the shared stream-host shape SIM uses across backends, and bridges host callbacks into the audio graph so playback and capture flow through the normal path. This exists for native CoreAudio coverage in cases where the portable PortAudio path is not enough, while keeping the build free of Apple hardware and toolkits. It handles sound only; MIDI is left to a separate adapter so this crate stays focused on audio devices.

#### sim-lib-stream-cpal

A cross-platform sound-card connection for SIM, with a hardware-free default lane and an optional path to real devices.

This crate connects SIM audio to cpal, a cross-platform layer that speaks to whatever sound system a machine happens to have. By default it runs a modeled audio site through a shared fake backend, so a project builds and validates with no real sound hardware and no surprises between runs. Turning on the hardware feature adds the native cpal boundary that reaches an actual device on Windows, macOS, or Linux. That native edge is the one place the crate uses low-level buffer handling, and it documents each such step so the risky part stays small, contained, and easy to review.

#### sim-lib-stream-jack

A stand-in for the JACK audio routing system that lets SIM connect and be tested without a running JACK server.

This crate models JACK, the pro-audio routing system that patches sound and MIDI between programs on Linux, entirely in Rust. It links to no library and needs no server; instead it serves a steady, made-up client with routable ports that behave the same every run. It models the JACK client, its audio and MIDI ports, sample-frame transport, and the callback bridge that drives an audio graph. Because none of this depends on a live JACK daemon, an audio project builds and validates anywhere, and a native adapter can later fill the same model from real JACK client and port registration.

#### sim-lib-stream-jack-provider

A registrable JACK sound provider for SIM, modeled by default and hardware-gated when real JACK is available.

This crate packages the JACK sound connection as a registrable provider that a host can add on demand. By default it is pure Rust and registers a steady, modeled JACK-shaped audio site through the shared provider registrar, so a project gains a JACK placement without linking to JACK or opening any hardware. The hardware feature enables the native JACK module for hosts that register the Rust provider entry directly. It is the seam that lets JACK support stay separate and swappable rather than baked in.

#### sim-lib-stream-pipewire

A stand-in for PipeWire, the modern Linux sound server, that lets SIM connect and be tested without a running daemon.

This crate models PipeWire, the sound and media server behind current Linux desktops, entirely in Rust. It binds to no library and needs no running daemon; instead it serves steady, made-up nodes and ports that behave the same every run. It presents provider-reported PipeWire nodes and the visible SIM client ports, folds quantum, sample-rate, and latency details into the shared stream configuration, and bridges made-up process callbacks into the audio graph and its PCM queues. Because none of this leans on a live PipeWire session, an audio project builds and validates anywhere, while native adapters use the same model for real PipeWire registry events.

#### sim-lib-stream-portaudio

A stand-in for PortAudio, the portable sound layer, that lets SIM play and be tested without a PortAudio install.

This crate models PortAudio, a widely used portable sound layer that runs across many operating systems, entirely in Rust. It binds to no library and touches no real device; instead it serves a steady, made-up default output that behaves the same every run. It presents PortAudio devices in the shared stream-host shape SIM uses across backends, bridges host callbacks into the audio graph, and records the backend priority the sound bootstrap follows when choosing a device. Because there is nothing to install and no hardware to open, an audio project builds and validates anywhere, while a native adapter can later fill the same model from a real PortAudio installation.

### sim-auto

#### sim-auto

A modeled auto-bay command that boots through SIM's loader.

It gives technicians and tests a simple way to open the public modeled bay, read the primary fault, and inspect the available bay actions from a command line. The command is backed by a loaded SIM library instead of a private runtime path, so it follows the same contract as other product commands.

#### sim-codec-uds

a safe diagnostic byte-frame reader for automotive UDS and OBD-II data.

It turns small diagnostic byte frames into SIM records that tools can inspect, compare, replay, and encode again. Read-DID requests, OBD-II mode requests, and trouble-code responses all become structured data with explicit status bits instead of opaque byte strings.

#### sim-lib-auto-core

the automotive vocabulary SIM uses to name vehicles, shop lanes, effects, and access rules.

It gives automotive work a shared set of names for modeled vehicles, diagnostics, status bits, service channels, shop capabilities, transport endpoints, and diagnostic sessions. That shared vocabulary makes experiments easier to compare and easier to review because every piece describes the same kind of thing in the same way.

#### sim-lib-auto-diag

a safe diagnostic fabric that lets SIM read modeled vehicle data and replay it exactly.

It gives automotive tools a vehicle-shaped eval target with synthetic ECUs, trouble codes, PID values, freeze frames, and replayable diagnostic answers. A session chooses modeled data, a cassette, or a named local bridge, while capability checks decide which operations can actually run.

#### sim-lib-auto-info

a modeled repair-information layer that turns safe workshop fixtures into ranked SIM documents.

It gives automotive workflows a shared way to ask for repair guidance without copying vendor manuals into the public tree. Modeled WIS, ISTA, VIDA, ESI[tronic], HaynesPro, and shop-authored entries are ordinary SIM documents, so they can be selected, inspected, and rendered like other document values.

#### sim-lib-auto-order

a safe modeled work order that shows a whole automotive job without private shop data.

It gathers vehicle identity, diagnostics, repair information, parts lookup, supplier ordering, coding review, and flash review into one session record. Every step is modeled and every outcome is written into a small ledger that a tester or reviewer can inspect.

#### sim-lib-auto-parts

a modeled parts catalog and ordering layer that keeps supplier effects reviewable.

It gives automotive workflows a shared way to find safe, synthetic replacement parts and place modeled supplier orders without reaching into a live account. Catalog data behaves like ordinary SIM directory tables, while ordering uses the same effect gate as other shop operations.

#### sim-lib-auto-vehicle

a vehicle identity lookup layer that keeps workshop data sources behind explicit network contracts.

It gives SIM a safe way to turn a plate label or VIN label into the shared vehicle identity used by diagnostics and vendor sites. Modeled records cover tests and examples, while host-owned bridges can stand in for HaynesPro or biluppgifter.se without putting live endpoints or private vehicle data in the crate.

#### sim-lib-auto-vendor

a manifest-driven vendor engine that keeps vehicle-side actions behind explicit proof gates.

It turns an automotive site manifest into a runnable SIM site without linking a proprietary SDK. A modeled bridge answers requests for tests and fixtures, while the same request shape can point at a host bridge outside the crate.

#### sim-lib-view-bay

A modeled repair bay Scene with checked operator actions.

It gathers the vehicle, selected site, faults, repair note, parts cart, coding state, flash gate, and job timeline into one value a SIM surface can render. The same package also names the operator actions the bay accepts, so a tablet, TUI, or browser can drive the modeled shop flow through checked Intent values.

### sim-citizen

#### sim-citizen

The layer that lets a domain's own data types show up as first-class, well-behaved values inside SIM.

A citizen is any value that SIM treats as a proper public thing: it can be read in from text, written back out, checked for correct behavior, and listed in a running system's inventory. This crate holds the shared support that makes a type into a citizen. It records each type in a registry, installs it into a running library and context, runs a conformance check that reads a value in and confirms it comes back out unchanged, compares two values for real meaning rather than surface bytes, and produces both a browse card and a census row so anyone can see what lives in the system. It is the practical machinery that turns a plain Rust type into something SIM can host, list, and trust.

#### sim-citizen-derive

A one-line marker that writes all the wiring needed to make your data type a full SIM value for you.

Making a type into a proper SIM value takes a fair amount of repetitive support: a registry entry, install steps, a conformance check, field handling, and equality comparison. This crate lets you skip writing that by hand. You place a short marker above your type and describe it with a few plain attributes -- its public name, its version, and how its fields behave -- and the marker generates the matching support for you. It also offers a second marker that stamps a type as a deliberate, named exception when it should not be a hosted value at all, so the exemption is explicit and on the record rather than a silent gap.

### sim-codecs

#### sim-codec

It is the shared workshop that lets every SIM format read text or bytes in and write them back out.

This is the common ground that all the other formats stand on. It sets the rules for turning written or stored data into a checked value, and for turning a value back into text or bytes. It also decides where a piece of output is going -- something to run, something to quote, plain data, or a pattern to match against -- so the same value can be written the right way for each setting. Because every other format in this family shares these rules, they all behave alike, guard against oversized or hostile input the same way, and register themselves the same way. You get one dependable foundation instead of a dozen slightly different ones.

#### sim-codec-algol

It lets you read and write values in familiar infix notation, the ordinary style where symbols sit between their operands.

This is the everyday, math-like surface for SIM. It reads text written in the usual style -- values and operators laid out left to right, with the operator in the middle -- and turns it into a checked value the runtime can work with. It knows the ordinary precedence rules, so it groups things the way a reader expects without extra fuss. Going the other way, it writes any value back out in the same readable form, adding parentheses only where they are needed to keep the meaning clear. Because it covers the whole range of values rather than one narrow kind, anything the runtime can hold can travel through this surface and come back unchanged in meaning.

#### sim-codec-binary

It packs any value into a small, tagged stream of bytes and reads it straight back.

This is the compact byte form for SIM values. Instead of readable text, it writes a tight, tagged frame: a short header, a few shared tables that record repeated names once, and a body that lays out the value efficiently. It can also carry the source position of each part, so values that remember where they came from survive the trip. Reading is guarded by strict limits, so a broken or hostile stream is refused rather than followed. This is the form to reach for when size on disk or over the wire matters, or when you want a value stored and recovered exactly. Arbitrary bytes are treated as untrusted data, never as instructions to run.

#### sim-codec-binary-base64

It carries the compact binary form as plain text, so it can travel anywhere only text is allowed.

Some channels only accept plain text -- an email body, a web field, a log line, a config value. This lets the compact binary form ride along on those channels. It takes the same tight byte frame the binary format produces and wraps it as an ordinary run of readable characters, and it unwraps that text back into the exact bytes on the other side. Nothing about the value changes; you simply get a text-safe envelope around it. That means you can drop a full value into a place that would otherwise reject raw bytes, then recover it later without loss. Text that is not a valid envelope is refused rather than guessed at.

#### sim-codec-bitwise

It writes any value in the smallest, most predictable string of bits, the same value always giving the same result.

This is the tightest packing in the family. Where the ordinary binary form works a byte at a time, this one works bit by bit, so no space is wasted rounding up to whole bytes. Lengths and numbers are written using only as many bits as they truly need, and whole numbers of any sign shrink to their bare significant bits. The result is not just small but canonical: one value always produces one exact string of bits, and one string always reads back to one value. That steadiness makes it a natural fit when you want to name or look something up by its content, since identical values always share an identical form. Measured on real data it comes out about forty to fifty percent smaller than the byte format on everyday records and numbers, for a little more packing work; plain text is the one case that gains nothing, so reach for the byte format there. As with the other byte formats, broken input is refused rather than followed.

#### sim-codec-bitwise-base64

It carries the canonical minimal bit-packed form as plain text, so it can travel anywhere only text is allowed.

Some channels only accept plain text -- an email body, a web field, a log line, a config value. This lets the smallest canonical form ride along on those channels. It takes the tight bit-packed frame the bitwise format produces and wraps it as an ordinary run of readable characters, and it unwraps that text back into the exact bytes on the other side. Nothing about the value changes; you simply get a text-safe envelope around it. That means you can drop a full value into a place that would otherwise reject raw bytes, then recover it later without loss. Text that is not a valid envelope is refused rather than guessed at.

#### sim-codec-bridge

It gives SIM, people, and model seats one checked packet format for requests, replies, reviews, and receipts.

BRIDGE makes an exchange inspectable from the first byte. A packet names who speaks, who receives it, what move it makes, what parent move evidence it cites, and what typed parts it carries. This crate reads and writes the strict line form for that packet and checks the book of allowed parts, moves, derived profiles, and warrants before the packet is trusted. The result is a narrow entry point where collaboration messages have stable identity, clear structure, and no hidden side channel.

#### sim-codec-chat

It reads and writes model conversations -- prompts, replies, and events -- in one neutral, provider-independent form.

Conversations with a model come in many shapes: a request you send, the answer that comes back, events along the way, and the record cards that summarize them. This gives all of those a single, tidy text form that does not belong to any one provider. It also understands native provider payloads for OpenAI, Anthropic, Ollama, LM Studio, Lemonade, and OpenAI-compatible local servers, while keeping the saved conversation in the same neutral record. You can capture a whole exchange, store it, move it, or read it later, and it means the same thing regardless of which service produced it. Because the form is consistent, transcripts from different sources line up the same way, so they can be compared, replayed, or archived without special handling for each origin. It keeps the parts of a conversation clearly separated -- who asked, what answered, what happened -- so the record stays legible.

#### sim-codec-classfile

It turns JVM classfiles into bounded, lossless SIM data that can be inspected, edited, and written back without running Java code.

This codec reads the complete byte-oriented structure of a Java Virtual Machine classfile into explicit SIM values. Constant-pool entries, methods, fields, attributes, stack maps, annotations, modules, records, bootstrap data, and every opcode retain the evidence needed to understand their original layout. Instruction rows carry absolute byte offsets, modified UTF-8 preserves code units that ordinary text cannot represent, and bounded readers reject malformed or oversized inputs predictably. A validated shell supports controlled edits while tracking which offsets and nested layouts must be rebuilt. Encoding restores a retained projection to classfile bytes instead of silently discarding unfamiliar data.

#### sim-codec-compare

the honest scoreboard that tells you when the bit-packed wire format actually beats the plain one, and when it just wastes your time.

A ready-to-run comparison between the two general-purpose SIM wire formats: the byte-oriented one and the bit-packed one. It carries a built-in gallery of sample data shaped like the things a real program stores -- small numbers, big numbers, decimals, names, text, deep trees, wide records, and repeated blocks -- and for each one it reports two plain facts: how many bytes each format takes, and how long each takes to write and read. A single command prints the whole table. A set of built-in checks pins the headline conclusions in place, so if a later change quietly makes the bit-packed format worse, a test fails instead of a promise silently breaking. Here is the shape of a run (size is the packed format against the plain one, so below one is smaller and better; effort is how much longer the packing takes): kind of data size vs plain write effort everyday records 0.6 1.1x lots of small numbers 0.5 1.5x repeated blocks 0.07 (packed) 1.2x plain text 1.0 9x Read left to right that is the whole story: the packed format roughly halves ordinary data for a little more work, shrinks repeated data to a small fraction, and does nothing at all for plain text while costing many times the effort. Run the report yourself for the current numbers on your own machine.

#### sim-codec-config

It turns small SIM configuration files into ordinary runtime maps and writes those maps back as clean text.

SIM libraries often need a few plain settings: enabled helpers, preferred defaults, limits, and load lists. This crate gives those settings a compact text format that decodes into the same map values the rest of the runtime already understands. A library can read its own table, while a launcher can read one shared file that groups many library tables by id.

#### sim-codec-doc

It reads and writes Markdown, Typst, AsciiDoc, and LaTeX as one structured document value.

This treats a document as more than a flat wall of text. It reads Markdown, Typst, AsciiDoc, and LaTeX into one organized value with real parts -- blocks, sections, math, tables, source fragments, and chunks -- that the runtime can hold and hand around. It can write that structure back out through the supported markup formats. Along the way it can split a document into chunks while keeping track of where each piece came from, so a passage always remembers its place in the whole. That makes it easy to pull a document apart for review, search, or processing and still trust the origin of every fragment. It names any loss or preserved raw material instead of pretending everything translated cleanly.

#### sim-codec-feed

Bounded inert RSS, Atom, and JSON Feed codec for SIM.

Interpret RSS, Atom, and JSON Feed as one bounded `FeedDoc`, retaining identity, authorship, time, content, attachments, extensions, dialect, and warnings without fetching a byte. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-codec-index

It gives the SIM Index one checked wire surface instead of many ad hoc readers.

The SIM Index describes features, examples, surfaces, and routes across the whole constellation. This crate gives that graph a single codec that reads the canonical index form, validates every reference through the shared index model, and writes the same facts back as s-expression or JSON text.

#### sim-codec-index-vault

Pure v2 Markdown bundle codec for complete SIM Index vault projections.

Turn one checked SIM Index projection into deterministic portable, Obsidian, Seqlog, or Logseq Markdown bundles. Every canonical row is retained, links and metadata use explicit v2 dialects, and semantic identity stays independent of presentation bytes. The library is pure: callers decide where bytes go. It reads bounded historical v1 bundles for checked schema evolution and rejects valid Markdown whose semantic claims were corrupted. Decode never imports notes or writes a vault. Compatibility covers CommonMark, Obsidian Markdown, SeqLog Markdown files, and Logseq file graphs -- not Logseq DB graphs. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-codec-javascript

It gives SIM a bounded, lossless ECMAScript 2026 frontend whose source evidence survives every downstream decision.

The crate parses both Script and Module goals into a runtime-independent concrete tree. Byte spans, comments, trivia, parser-controlled division-versus-RegExp choices, and automatic-semicolon evidence remain attached, so diagnostics and source tools do not have to reconstruct what the parser knew. The loadable `codec/javascript` lowers accepted syntax to stable `javascript/*` expressions and offers plain, located, and recursively located tree lanes. Canonical encoding uses JavaScript text where the language can carry an expression and the shared tagged fallback where it cannot.

#### sim-codec-json

It reads and writes any value as JSON, so SIM data flows through the world's most common interchange format.

JSON is the shared language of the web and of countless tools, and this brings SIM into it fully. It can write any value the runtime holds as JSON and read it straight back with nothing lost, using a tagged form that keeps every detail exact. When you need to hand data to an outside program that expects plain, ordinary JSON, it also offers a simpler untagged view, plus a compact description of a value's shape. So you get two modes from one place: a faithful round-trip for your own data, and a friendlier surface for talking to systems that were not built for SIM. Either way, values move in and out through a format almost everything already understands.

#### sim-codec-lisp

It reads and writes values in parenthesized s-expression text, the plain nested form where structure is spelled out with brackets.

This is the bracket-and-list surface for SIM. It reads text written as nested parenthesized forms and turns it into a checked value, and it writes any value back out in that same clear, nested style. When it writes, it pays attention to the setting -- whether the value is meant to be run, quoted, kept as plain data, or used as a pattern -- and shapes the text to suit. Because it covers the full range of values rather than one narrow kind, anything the runtime can hold travels through it and comes back with the same meaning. The nested form makes the shape of a value visible right on the page, which is why it doubles as a faithful, readable way to store and inspect data.

#### sim-codec-lua

It lets SIM read Lua chunks into shared expression forms with source identity kept nearby.

This crate recognizes Lua chunks, preserves the spelling of source-level values, and groups operators with Lua precedence. It covers the statement shapes builders expect in real scripts: local attributes, assignment, conditionals, loops, function declarations, returns, labels, and gotos. Plain, located, and tree lanes keep comments and source spans available for diagnostics, conformance checks, and faithful replay.

#### sim-codec-mcp

It reads and writes the message envelopes of the Model Context Protocol, checking each one is well formed.

The Model Context Protocol is a standard way for tools and models to exchange messages -- requests, notifications, replies, and errors, each wrapped in a JSON-RPC envelope. This reads one such envelope at a time and turns it into a checked value, and writes a value back out as a proper envelope. Its whole job is that envelope: confirming it is complete and correctly shaped, and translating faithfully between the wire message and the runtime's own form. It deliberately leaves the bigger questions -- how a message is routed, how it travels, what it triggers -- to other parts of the system. That narrow focus means you can trust that any envelope passing through has been validated, with mistakes caught at the door.

#### sim-codec-pratt

It gives SIM codecs one shared way to group infix tokens into expression trees.

This crate keeps precedence parsing in one place for text surfaces that use infix operators. A codec supplies its own lexer and operator table, then receives a located expression tree with the same grouping rules, source spans, and resource limits each time. That keeps language-specific crates focused on their syntax while the common parser handles binding strength, calls, prefixes, postfixes, and nested input.

#### sim-codec-python

It admits Python 3.14.6 source into SIM as bounded, lossless syntax without importing a Python runtime.

`sim-codec-python` tokenizes and parses modules into a concrete tree that retains exact text, comments, layout, literal spelling, byte locations, f-strings, template strings, and soft-keyword decisions. Its loadable `codec/python` lowers accepted syntax to stable `python/*` expression forms while preserving origins and marking runtime support separately. Plain, located, and recursively located tree lanes share one limits contract. Encoding emits canonical Python-compatible forms when possible and uses the established tagged expression fallback when ordinary Python source cannot represent a SIM value.

#### sim-codec-robots

Bounded RFC 9309 robots.txt parser and matcher for SIM.

Make deterministic RFC 9309 allow decisions with grouped agents, percent-aware case-sensitive paths, longest-match precedence, wildcards, end anchors, and allow-on-equal rules. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-codec-search-searxng

Pure bounded SearXNG request and response codec for SIM.

Connect the generic SIM search contract to an operator-selected SearXNG site without giving provider syntax ownership of transport, ranking, fetching, or citations. Requests default to private form-encoded POST; responses preserve raw JSON, provider claims, open fields, and honest partial-failure notices. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-codec-sql

Bounded SQL projection for admitted SIM relational plans and schema evolution steps.

Project admitted relational queries, mutations, and schema evolution steps to SQLite or PostgreSQL with deterministic text, explicit dialect capabilities, sealed fragments, ordered bindings, and cache-complete identities. Inspect bounded DDL as an untrusted draft without turning arbitrary statement text back into plans. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-codec-typescript

It layers bounded TypeScript 7.0.2 and TSX syntax over SIM's JavaScript frontend while keeping compiler-dependent decisions explicit.

The crate reuses the public JavaScript token and node model for ECMAScript identity, then adds TypeScript declarations, annotations, modifiers, type nodes, and JSX metadata. Exact source, trivia, byte locations, and extension context survive in the returned tree. Direct lowering erases only syntax that needs no compiler judgment and builds `javascript/*` expressions through `JavascriptBuilder`, retaining annotation references and derivation origins. Checker-dependent assertions, code-producing constructs, decorators, and JSX transforms remain located `EvaluationGap` values instead of receiving approximate semantics.

#### sim-test-support

It is the shared set of helpers the SIM formats use to test that they read and write values correctly.

Every format in this family needs to prove the same thing: that a value written out and read back comes home unchanged. Rather than each one carrying its own copy of that checking machinery, this holds a single shared set of helpers they all draw on. It offers a ready-made practice runtime to test against, a round-trip helper that sends a value out and back and confirms it matches, and small search helpers for inspecting results. Keeping this in one place means the checks stay consistent across every format, and a fix or improvement lands everywhere at once. It is used only while testing, so it never becomes part of anything shipped, and it stays deliberately light so it never tangles the formats it serves.

#### sim-wasm-abi

It is the shared handshake that lets SIM pass values to and from sandboxed WebAssembly modules.

WebAssembly lets code from elsewhere run safely inside a sandbox, and this is the agreed way for SIM and such a module to talk. It defines the exact byte frames that carry values, descriptions, and lists of what a module offers, so both sides read and write them the same way. With that handshake in place, a guest module can be brought in and its offerings surfaced to the runtime as if they were part of it, ready to be called. This handles only the crossing itself -- the framing and the passing of values back and forth -- and leaves what the guest actually does inside its own walls. The result is a clean, well-defined border between the host and any code loaded into the sandbox. For semantic projection, it also supplies a closed admission route. The verifier inspects exact module bytes before instantiation, compares the complete import set with policy, rejects every ambient or nondeterministic host surface, binds fuel and memory/table limits, checks start behavior, and identifies the module content. The projection driver creates and drops a fresh Wasmi instance for every call so mutable guest state cannot cross requests.

### sim-compute

#### sim-lib-compute-auto

`sim-lib-compute-auto` gives SIM a stable automatic tensor placement surface that chooses an available compute site without changing the caller's tensor program.

`sim-lib-compute-auto` provides `site/compute/auto`, the automatic placement entry point for tensor execution. A caller can supply bounded profiles through any Table/Dir backend, let the library select the modeled provider only when the evidence is fresh, compatible, conclusive, `physical-device`, and not caller-renamed, and fall back to local CPU behavior for absent, stale, incompatible, inconclusive, modeled, host-emulated, or renamed evidence. The result is a durable handoff point for higher-level numeric code: tensor semantics stay in `sim-numbers`, provider fixtures stay in compute libraries, and the runtime sees one ordinary loadable site.

#### sim-lib-compute-cli

`sim-lib-compute-cli` gives SIM a loadable `compute` command for inspecting modeled, automatic, and hardware providers without adding another product binary.

The crate exports the `cli/main/compute` surface used by bootloaded SIM command sessions. It reports installed compute sites, renders machine-readable provider evidence, exposes modeled fallback behavior, and validates profile operations through caller-supplied Table storage instead of raw host paths.

#### sim-lib-compute-cuda

`sim-lib-compute-cuda` gives SIM an NVIDIA-backed dense tensor site that is loaded only when the local CUDA stack proves it can run.

It discovers CUDA at runtime, opens the driver and cuBLAS through checked ABI bindings, records device and library evidence, and exports a dense matrix provider for SIM tensor placement. The crate keeps every hardware claim tied to probe results, so machines without a usable NVIDIA stack fall back to the CPU or portable provider path without inventing a fake accelerator.

#### sim-lib-compute-femm

`sim-lib-compute-femm` gives SIM a provider-neutral resident sparse linear solver that still has to pass f64 FEMM certificate checks.

The crate implements a loadable FEMM `LinearSolver` over CSR matrices. It routes factor upload reuse, resident f32 Krylov work vectors, sparse matvecs, dot/norm reductions, and vector updates through the selected compute provider, then keeps the bounded CPU f64 refinement and certificate checks.

#### sim-lib-compute-model

`sim-lib-compute-model` gives SIM a deterministic tensor execution site for proving provider behavior before real hardware is involved.

`sim-lib-compute-model` models resident tensor handles, bounded submissions, flush evidence, counters, and explicit failure cases such as out-of-memory, device-loss, and readback errors. It does that without owning tensor semantics: the actual tensor value, shape, dtype, and arithmetic rules remain in `sim-numbers`. The crate is useful for recipes, conformance, and provider development because a host can exercise placement, residency, counters, and failure reporting with stable offline evidence.

#### sim-lib-compute-rocm

`sim-lib-compute-rocm` gives SIM an AMD-backed dense tensor site that is admitted only after HIP and rocBLAS prove the device contract.

It discovers compatible ROCm devices at runtime, loads HIP and rocBLAS through checked bindings, records `gfx*` target evidence, and exposes dense matrix execution as a SIM compute site. The provider keeps unsupported machines on the ordinary CPU or portable GPU path and reports why ROCm was unavailable instead of silently changing tensor semantics.

#### sim-lib-compute-wgpu

`sim-lib-compute-wgpu` discovers portable GPU adapters and exports probe-backed compute sites with retained-device pointwise dispatch.

It checks adapter identity, requested and granted limits, transfer and map behavior, bounded allocation attempts, timestamp support, f16 support, portable f32 element-wise arithmetic, transcendentals, fixed-tree reductions, transpose, dot, and tiled matrix multiplication. A site appears only when those probes succeed, so placement receives bounded adapter evidence instead of a vague hardware promise. Retained physical probes dispatch add, subtract, multiply, divide, negation, sqrt, exp, log, sin, and cos on the selected device; reductions and linalg keep the portable resident path.

### sim-construction

#### sim-codec-mspdi

project schedules can cross the Microsoft Project XML boundary with clear loss reporting.

`sim-codec-mspdi` gives construction project-control workflows a file exchange path for local Gantt plans. It reads and writes the schedule pieces people need to inspect first: task ids, names, dates, progress, and dependency links.

#### sim-lib-construction-office

construction evidence becomes reviewable in office documents without losing its authority boundary.

This crate connects a construction control fact to the office document where a team reviews it. The link keeps the exact project, control, fact, document, and source reference together while using the existing office evidence store.

#### sim-lib-construction-project

the construction control spine that keeps project facts tied to evidence.

`sim-lib-construction-project` gives a construction team a narrow control record: project identity, customer intent, delivery model, currency, acceptance, changes, and source references. It can replay the project as it looked at a chosen point and say exactly what changed between two points.

#### sim-site-dalux

Dalux project items become construction evidence behind API identity gates.

This crate gives construction project data a Dalux boundary that reads items into local office documents and keeps live service access behind a bearer token from an API identity. It gives hosts a small, named place to connect Dalux without changing the construction or office document models.

#### sim-site-powerproject

Powerproject and Project for the web become permissioned places for SIM Gantt plans.

This crate gives schedule work a vendor boundary without changing the local plan model. It names Powerproject as a live desktop placement, names Project for the web as a Dataverse placement, and keeps both paths tied to the same task and dependency records.

### sim-discrete

#### sim-lib-discrete

one front door to the whole discrete-math family, where you switch on only the parts you need.

This is the single entry point that gathers the discrete-math pieces under one roof. Rather than tracking several separate packages, you reach for this one and turn on exactly the capabilities your task calls for: the shared calculation core, the graph tools, the counting and enumeration helpers, the component-analysis instruments, and the ranking adapters. Anything you leave switched off simply does not come along, so a small job stays small and a large one pulls in only what it truly uses. On top of that gathering, this crate supplies the wiring that lets these tools show up as live operations inside the running SIM system, plus a browsable index so people can find what is on offer.

#### sim-lib-discrete-algebra

one calculation core that answers many discrete-math questions by changing what "add" and "multiply" mean.

This is the shared spine the rest of the family stands on. It lets you treat a grid of numbers as a single object and ask deep questions about it: what can reach what, what is the cheapest way across, how many distinct paths exist. The trick is that all of these are the same computation with a different notion of combining values. Swap in plain counting and you count routes. Swap in "keep the smaller" and you get cheapest connections. Swap in true-or-false and you get pure reachability. Because one engine handles every case, results stay consistent and the same trusted machinery is reused instead of a fresh, separately checked routine for each question.

#### sim-lib-discrete-comb

count and list every way to arrange or choose things, and give each arrangement its own exact number.

This crate answers the everyday "how many ways" questions and then goes further. It counts arrangements, selections, and orderings exactly, with no rounding and no ceiling, so even enormous totals stay precise. When you want the arrangements themselves and not just the tally, it can hand them to you one at a time without building the whole pile in memory. Best of all, it gives every possible arrangement a unique position number and lets you go both directions: name a position and get the exact arrangement, or hand it an arrangement and learn its position. That pairing turns a vast space of possibilities into something you can index, sample, and step through on demand.

#### sim-lib-discrete-graph

model anything as a network of connections and find out how the pieces link, reach, and cost.

Whenever your problem is really a set of things joined by links -- roads between towns, dependencies between tasks, friendships between people -- this crate turns it into a graph you can question. You can walk it to see what is connected to what, check whether the whole thing hangs together or splits into islands, find the cheapest set of links that still joins everything, trace the shortest route between any two points, pair unequal collections while forbidding illegal matches, optimize a choice through staged layers, and align sequences under explicit window, gap, endpoint, and memory policies. Just as useful, these optimization answers arrive with evidence you can independently re-check instead of taking a result on trust.

#### sim-lib-discrete-rank

turn a discrete object into a position and a grade so you can place it, score it, and compare it.

This crate connects the discrete-math family to SIM's ranking machinery. It takes concrete objects -- a set of chosen items, an ordering, a small network, a on-or-off signal, a bundle of flags -- and gives each one a clear place within the full space of possibilities. From there you can measure how far apart two objects are, so "similar" and "very different" become numbers you can act on. It also compiles a grade from an object's own structure: how tightly a network holds together, how heavy its cheapest connecting skeleton is, how spread out its component pattern is. The result is a single, comparable score drawn straight from meaningful traits rather than an arbitrary label.

#### sim-lib-discrete-search

Search a finite decision space with explicit budgets and a receipt that says exactly what happened.

This crate gives discrete algorithms a common way to explore choices without silently running forever or hiding partial answers. A caller supplies a state, ordered choices, pruning rules, propagation, and optional cost bounds. The engine charges work for expansion, scoring, propagation, and output, then stops deterministically when it completes, proves infeasibility, hits a bound, or is cancelled.

#### sim-lib-discrete-spectral

break a pattern over on-or-off choices into its building blocks and read how it is really shaped.

When your data is a pattern indexed by yes-or-no combinations -- which switches are on, which features are present -- this crate lets you look at it in a second, revealing way. It rewrites the pattern as a blend of simple underlying components, so you can see which broad tendencies dominate and which fine details barely register. From that view you can measure how concentrated or how spread out a pattern is, combine two patterns by their toggled differences, and roll information up or down across every subset of choices. It moves between the plain view and the component view quickly and exactly, so nothing is approximated away.

### sim-estate

#### sim-estate-acceptance

Bounded physical-controller acceptance driver for SIM estate operations.

Exercise the integrated estate stack against an explicitly selected controller and private project root while emitting only sanitized, digest-bound acceptance evidence. The driver composes discovery, compiled operations, bounded process execution, durable history, read-only projections, model refusals, and offline verification. Fixed program and artifact registries keep arbitrary shell, path, and environment authority outside the test surface. Read-only capture proves provider wiring without making an estate change or claiming a private operational outcome.

#### sim-estate-core

Pure portable estate records and provider contract for SIM.

Represent plans, approvals, runs, verification, reconciliation, leases, quarantine, and outcomes with one deterministic vocabulary. Provider implementations share the same records and typed failure boundary, so a modeled site and a physical site can be compared without translating between private control formats. Content identities bind evidence to the exact operation it describes. Bounded fields and closed states keep malformed or ambiguous input from becoming authority. The crate carries portable facts only: host access, command execution, and product policy remain with higher layers.

#### sim-estate-project

Pure closed exposure compiler for SIM estate operations.

Compile a reviewed operation description into a closed, typed exposure without handing callers a shell-shaped escape hatch. Strict schemas and deterministic encoders bind provider, target, risk, input, and output identities while rejecting unknown fields and unsafe combinations. The result can be inspected, hashed, stored, and compared before any effect-capable site sees it. Extensible identities preserve room for new providers and risk classes while the executable shape stays deliberately narrow.

#### sim-lib-estate

Guarded plan, apply, and reconcile organ for SIM estates.

Preview and review a content-bound change, then apply it exactly once through a capability-checked organ. Durable history records intent before dispatch and captures verification, cleanup, and reconciliation afterward. Target exclusion prevents conflicting work from proceeding concurrently. Ambiguous dispatch, controller loss, and unverifiable outcomes enter quarantine rather than being reported as success. The organ composes provider contracts, approvals, the durable book, and policy without baking host-specific behavior into its core.

#### sim-lib-estate-book

CAS-backed durable evidence for SIM estate operations.

Audit an estate operation from its content-bound plan through approval, dispatch, verification, cleanup, reconciliation, and final outcome. Compare-and-swap storage makes approval consumption and state transitions atomic across competing processes. Events remain append-only, while readable projections are rebuilt from canonical records instead of trusted as mutable summaries. The Table boundary keeps storage portable across memory, files, and other durable implementations without moving policy into the storage adapter.

#### sim-lib-estate-serve

Read-only estate Dir projection and capability-shaped organ calls.

Inspect providers, inventory, plans, review state, runs, events, quarantine, and rebuilt summaries through one coherent directory surface. Rows are projections of durable records, so readers do not gain hidden mutation authority. Effects remain explicit typed calls into the guarded organ, with capability checks and exact arguments at the boundary. Terminal, visual, SDK, and automation surfaces can therefore share the same product model without each growing a private command protocol.

#### sim-site-estate-ansible

Sealed Ansible provider site for SIM estate operations.

Discover and operate an estate through sanitized identities and durable typed evidence while keeping private provider material behind a narrow site boundary. Raw inventory, task arguments, facts, diffs, exceptions, and human logs stay in caller-owned private artifacts rather than portable records. Fixed operation bindings and bounded process requests prevent product callers from selecting arbitrary programs, paths, environment variables, or shell syntax. Dispatch uncertainty and controller loss remain explicit provider outcomes.

#### sim-site-estate-command

Sealed ProcessPort adapter for compiled SIM estate operations.

Run declared estate operations through the canonical bounded process port without granting callers shell, path, program, or environment authority. The adapter accepts only compiled operation bindings and maps them to fixed program references, project roots, argument atoms, budgets, cancellation, and private artifact references. Process receipts retain bounded output and exact dispatch evidence, including the unknown-after-dispatch case. This keeps command execution reusable while preserving the estate organ's stronger review and reconciliation rules.

#### sim-site-estate-model

Deterministic host-free model site for SIM estate providers.

Script stale plans, disappearing targets, unsupported previews, ambiguous dispatch, malformed events, cancellation, verification failure, controller loss, and reconciliation without host variability. The model implements the same provider contract as a physical site, so the guarded organ can be tested against exact state transitions and failure evidence. Deterministic scenarios make difficult races repeatable and let conformance tests prove that uncertainty enters quarantine instead of being silently accepted.

### sim-expr-tree

#### sim-expr-tree

the `sim-expr-tree` binary crate provides the product entrypoint for expression-tree commands.

It is the thin executable surface for the expression-tree family. The binary keeps command ownership in the product repo while delegating behavior to the loadable runtime and serve libraries, so command entrypoints can boot through the standard SIM loader instead of constructing a private runtime.

#### sim-expr-tree-calc

`sim-expr-tree-calc` connects expression-tree names to dependency-aware refresh behavior.

It observes expression evaluation, records which named paths were read, and uses the incremental query substrate to dirty dependents when names are created, renamed, moved, listed, remounted, or governed by a changed policy. The crate is the calculation layer for the expression-tree family, not a separate language or parallel store.

#### sim-expr-tree-core

`sim-expr-tree-core` gives expression trees stable names, immutable identities, inherited policy, and crash-safe reservation.

It owns the finite namespace records for expression-tree storage: path references, generated-name reservation, rename and move semantics, mount epochs, source-control stamps, typed adapters, read-only mounts, and policy inheritance. The crate keeps table leaves as table leaves, detects corrupt state, and makes finite reads safe without allocating new namespace state.

#### sim-lib-expedition-book

Editable semantic expedition books over immutable SIM evidence references.

Turn an evolving investigation into a durable, editable decision book without copying its evidence. Optimistic revisions expose stale edits, seals refuse mutation, and replay reports missing content identities instead of silently reattaching substitutes. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-expr-tree

`sim-lib-expr-tree` gives any SIM runtime a checked, loadable expression-tree engine.

Load one library and receive the stable `expr-tree/*` operation family, per-operation Shapes and Cards, explicit read/write/calculate/mount capabilities, durable source and policy Citizens, bounded receipts, and a standard change stream. The same surface creates finite namespaces, composes mixed storage, calculates dependencies, applies inherited codec policy, and reopens named trees.

#### sim-lib-expr-tree-serve

`sim-lib-expr-tree-serve` owns the loadable serve entrypoint for expression-tree sessions.

It is the serving library that product commands can load when expression-tree behavior needs to run as a session surface. Keeping this as a library leaves the binary thin, lets bootloader dispatch own startup, and gives server-oriented behavior a clear place to grow beside the runtime and view crates.

#### sim-lib-expr-tree-server

`sim-lib-expr-tree-server` gives expression trees a real, loadable, authority-preserving home on SIM's standard server fabric.

The crate turns the reusable expression-tree runtime and reversible outline codec into authoritative long-lived sessions. One site answers ordinary `EvalFabric` requests, standard `ServerFrame` requests, checked surface operations, and generic server-backed web-session requests. Sessions have opaque ids, optimistic revisions, logical-time idle expiry, bounded directory continuations, cancellable bounded watches, overflow evidence, and structured errors. Optional injected wall observations make human timestamps useful without making clock rollback a correctness event.

#### sim-lib-view-expr-tree

`sim-lib-view-expr-tree` is a bounded reversible SurfaceCodec for expression-tree sessions.

It projects one revisioned expression-tree snapshot into an expandable standard Scene outline and decodes the matching standard Intents back into existing `expr-tree/*` operations. A cell row can expose source and result faces, freshness, revisions, optional human timestamps, policy badges, receipt evidence, and actions without stringifying an unbounded runtime value.

### sim-femm

#### sim-lib-femm-assembly

It gathers every small piece of your model into one big system the computer can actually solve.

A finite-element model is chopped into thousands of tiny triangles, each with its own little share of the physics. On its own, each piece knows almost nothing. This step walks the whole meshed model, asks the physics what each element contributes, and stitches those contributions into one connected system that describes the entire object at once. It keeps track of how the pieces overlap and share edges so nothing is double counted and nothing is dropped. The result is the single, complete set of relationships a solver can work through to find the answer everywhere in your model.

#### sim-lib-femm-codec

It writes your model and its results out as readable text and reads them back without losing anything.

A model, its solution, and the fields it produces all need a way to be saved, shared, and inspected. This turns those things into tidy text summaries you can read, store in a file, or send somewhere else, and it reads them straight back into working objects again. The round trip is faithful: what you write out is what you get back, so a saved model rebuilds exactly and a reported result means the same thing tomorrow. It speaks the shared text forms the rest of the system understands, so your finite-element work travels alongside everything else through the same channels.

#### sim-lib-femm-core

It is the shared vocabulary and foundation every other finite-element piece builds on.

Before you can describe a magnet or a heated part, everyone involved has to agree on the basic words: what a physics kind is, how a parameter is named, what an error looks like, and how limits are expressed. This provides that common ground. It holds the shared names, the stable identifiers, the error reporting, and the small building blocks that all the other finite-element libraries reach for. Because these definitions live in one place, every part of the stack means the same thing by the same term, and a model described in one library reads correctly in the next.

#### sim-lib-femm-field

It reads a solved model and tells you the field values anywhere you point.

Once a model is solved, the answer lives spread across the whole shape as a raw solution. This turns that raw result into the field quantities people actually care about: the potential, the flux density, the field strength, and the flow through a region. You can sample those quantities at the spots that matter to you and read them as clear values rather than as internal numbers. It knows how the solution relates to each of these derived pictures, so you ask for the quantity you want and get a faithful reading, wherever in the model you choose to look.

#### sim-lib-femm-fixtures

It is a set of ready-made test problems whose right answers are already known.

Trusting a solver means checking it against problems where the correct answer is not in doubt. This provides a fixed collection of small, carefully chosen finite-element problems, one for each kind of physics the system handles, each paired with a reference result worked out by hand. You can run any of them through the machinery and compare what comes back against the known truth. Because the problems never drift and their answers are pinned, they make a dependable yardstick: if a solve on one of them starts disagreeing with its reference, you know something changed and needs a look.

#### sim-lib-femm-flow

It patiently drives a stubborn, nonlinear model to a settled answer and tells you how it went.

Some models do not give up their answer in one clean step, because the material behaves differently as the field grows and the problem keeps changing under you. This library handles that. It eases the model toward its answer gradually, taking measured steps and letting the solution settle rather than forcing it, until the whole thing stops moving and a real solution is in hand. Along the way it keeps a running record of what happened: how each step went, whether things were calming down, and when convergence was reached. So you get both the settled result and an honest account of the journey to it.

#### sim-lib-femm-function

It turns a whole model into a simple knob-in, answer-out function you can call.

Instead of treating a model as a big thing you set up and run by hand each time, this wraps it as a plain function: you hand it the settings you care about, and it hands back the quantity, field, or full solution you asked for. Ask for a result and, if you want, it also reports how much to trust that result and how the answer would shift as you nudge the settings. That makes a model behave like any other callable value in the system, so you can plug it into searches, sweeps, and tuning loops as easily as calling a formula.

#### sim-lib-femm-geometry

It is where you draw the two-dimensional shape you want to study.

Every simulation starts with a shape, and this is where that shape is described. You lay down points, connect them with straight lines and curved arcs, close off regions, and label the areas so each one can be told what it is made of. It lets you build the cross-section of the object you care about in clear, named terms. When the drawing is complete, it works out the exact coordinates and hands off a clean, concrete outline ready to be divided into a mesh. In short, it is the drawing board that turns your idea of a shape into something the rest of the tools can act on.

#### sim-lib-femm-material

It is where you say what each part is made of and what is pushing on it.

A shape is only half a model; the other half is what fills it and what acts on it. This is where you spell that out. You assign materials to the regions of your drawing, set the conditions along its edges, place the sources that drive the physics, and choose how finely and how thoroughly the model should be handled. It gives you a clear, named way to attach all of that to a shape. With these descriptions in place, an outline stops being an empty picture and becomes a real physical situation the solver can reason about.

#### sim-lib-femm-mesh

It divides your shape into a fine web of triangles and checks the model makes sense first.

A solver cannot work on a smooth shape directly; it needs the shape broken into many small triangles it can handle one at a time. This does that dividing. It takes the assembled model and covers it with a triangular mesh, fine where detail matters and coarser where it does not, so the physics has somewhere to live. Before it meshes, it looks the model over and flags problems: a region with nothing assigned, an edge that does not close, a setting that cannot hold. Catching those early saves you from a solve that would only fail later, or worse, quietly give a wrong answer.

#### sim-lib-femm-ode

It follows your model through time as the world around it keeps changing.

Not every question is a single frozen snapshot. Sometimes a model is tied to something that moves or shifts, and you want to watch how the whole thing evolves as the clock runs. This lets you do that. It treats the model together with the outside state it is coupled to as a system that changes moment to moment, and it steps that system forward through time, working out where everything stands at each instant. You supply the model and how it connects to the changing world, and you get a trace of how the physics unfolds rather than one still image.

#### sim-lib-femm-physics

It holds the actual laws of nature the simulation obeys, one set per kind of problem.

A simulation is only as trustworthy as the physics behind it, and this is where that physics lives. It carries the governing rules for each kind of problem the system handles: magnets and their steady and alternating fields, static electric fields, heat spreading through a part, and steady electric current. For every small piece of the mesh, it says what that piece must satisfy and what is driving it. By keeping each kind of physics stated clearly and separately, it lets the same machinery study very different situations simply by choosing which laws apply. This is the part that makes a result mean something real.

#### sim-lib-femm-post

It turns a finished solve into the real-world numbers you actually wanted to know.

Solving a model produces a mass of internal values before it becomes an answer to your question. This is the step that reads that finished solution and works out the quantities engineers actually ask for: the energy stored, the force on a part, the flow through a region, the inductance, and field readings at the spots you choose. You point it at a solved model and ask for what you need, and it computes those meaningful figures for you. It bridges the gap between a technically complete solve and the practical numbers that let you make a decision about your design.

#### sim-lib-femm-prelude

It switches on the whole finite-element toolkit in a single step.

The finite-element domain is made of many separate libraries, each doing one job. Wiring them all into a working session by hand would be tedious and easy to get wrong. This spares you that. It is one entry point that installs the entire stack at once, along with the number tools underneath it, so that geometry, materials, meshing, physics, solving, and reporting are all present and ready together. You bring in this one thing, and everything you need to describe, solve, and inspect a model is set up for you. It is the light switch that brings the whole room on.

#### sim-lib-femm-query

It keeps every FEMM answer path speaking the same model-query language.

FEMM models can be asked for many kinds of answers: a scalar result, a field, or a full solution. This library holds the shared request shape for those questions and the callable wrapper that resolves model inputs the same way every time. That means the function layer and the sensitivity layer both work from the same payload, the same defaults, and the same query meaning instead of carrying separate copies of the rules.

#### sim-lib-femm-sensitiv

It tells you how much your result would shift if you nudged each design setting.

Knowing the answer to a model is useful; knowing which settings most affect that answer is what lets you improve a design. This works out exactly that. For a chosen result, it reports how sensitive that result is to each of the settings you can control, so you can see which knobs matter and in which direction to turn them. It reaches those sensitivities the most trustworthy way each case allows, and it labels every reading with how it was found, so you always know whether a slope is an exact figure or a careful estimate. You get direction and honesty together.

#### sim-lib-femm-solve

It takes a described model all the way to a solved answer and hands you proof it was done right.

This is the engine that actually produces the answer. Give it a model and it carries the whole job through: it meshes the shape, gathers the pieces into one system, and works that system out to a settled solution. It knows more than one way to crack the system and falls back sensibly when the first path does not suit. Every completed solve comes with a certificate, a short honest record of how it was done, whether it converged, how close it got, and how much to trust it. So you finish not just with a result but with evidence you can check that the result is sound.

#### sim-lib-femm-space

It works out the fine geometric details inside each triangle so the solver knows how values vary across it.

A mesh gives you triangles, but a solver needs more than their corners; it needs to know how a quantity changes as you move across each one and how the pieces knit together into a smooth whole. This supplies that inner machinery. For every element it works out the local shape, how a value is interpreted between the corners, and how steeply it changes from place to place. It also keeps track of which unknowns belong where across the whole model. This is the quiet groundwork that lets the physics be expressed cleanly on top of a plain grid of triangles.

#### sim-lib-femm-tape

It remembers work already done so repeated solves do not start from scratch every time.

Solving a model is real effort, and much of that effort is wasted when you solve the same or a nearly identical model again and again, as happens during a design sweep or when computing how results change. This keeps a memory of the heavy work. It stores the expensive intermediate results and finished solutions, tagged by a fingerprint of the model, its mesh, and its settings, so that when the same situation comes around again it can reuse what it already has instead of redoing it. It keeps that memory to a sensible size, holding on to what is worth keeping and letting go of the rest.

### sim-foundation

#### sim-cancel

Executor-neutral hierarchical cancellation for SIM request lifetimes.

One bounded, race-safe request-lifetime primitive: idempotent terminal reason, child propagation, and prompt dropped-waker removal. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-config

layered SIM settings stay inspectable because every source becomes the same table-shaped data before it is merged.

`sim-config` gives SIM a common base for configuration without inventing a second settings world. Built-in defaults, probed defaults, home files, working-directory files, and explicit overrides all land in one directory of library tables. The merge result carries where each effective field came from, so a loader, command line, report, or agent can show why the current setting has that value.

#### sim-conformance-core

Keep every conformance claim tied to its exact owner, subject, scope, evidence, and revocation authority.

`sim-conformance-core` gives systems a durable vocabulary for declaring who owns a rule, which checks may judge it, and what a passing result actually covers. It keeps design activation separate from delivered behavior, prevents narrow evidence from being reused as a broader claim, and detects circular support before work begins. Canonical owner-issued revocation sets bind the exact source, checker, subject, implementation, pack, policy, and head; missing decisions fail closed, and fresh lookup observations make post-issue revocation effective without invalidating unrelated current receipts. Exact identities make repeated checks comparable while preserving the difference between semantic meaning and stored bytes.

#### sim-cookbook

The engine behind SIM's built-in lessons that teach each library from the inside.

Learning a system is easiest when the lessons live next to the thing they explain. This crate powers that library-owned teaching lane. A lesson -- a setup file paired with a short note on its purpose -- ships inside the library it teaches. When that library loads, its lessons register themselves, and this engine gathers them into books and chapters that any SIM surface can show: the command line, the web view, the in-product help, or an assistant. It reads and checks each lesson collection, embeds it at build time, keeps a searchable store, works out what to read next, and lets a person layer their own notes on top in a steady, repeatable way. The result is one consistent library of examples drawn from across the whole system.

#### sim-cookbook-build

Portable host build tool for embedding SIM cookbook recipes.

A portable build-script helper that checks recipe books, setup files, and purpose notes before packaging their exact bytes for sim-cookbook. Invalid trees fail the build; runtime libraries consume supplied data and never acquire filesystem authority. Broken or incomplete lessons fail before release. Embedded recipes stay byte-identical to their reviewed sources. Host build mechanics remain outside product runtime code. This is foundation-owned build tooling. It prepares cookbook assets at compile time; sim-cookbook owns their runtime model and projection. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-host-core

Neutral host-port contracts for SIM domain libraries.

Open provider and service identities, explicit mechanical limits, sanitized provenance, stable refusals, and lexical environment binding. Domain crates can request opaque ports as data while platform libraries choose and realize the concrete service. Domain behavior stays portable and testable. Missing or over-capable host services fail explicitly. Provenance can be inspected without exposing native handles or secrets. This crate is the shared vocabulary between portable libraries and platform adapters. It performs no operating-system calls and owns no provider or product policy. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-index-core

the checked map that lets every SIM surface describe the same features, examples, and routes.

A shared home for the SIM Index's facts: what each feature is, where it lives, which surfaces expose it, which runnable specimen proves it, and which route helps a reader reach it. The graph is checked before other tools build pages, cards, or search views from it.

#### sim-index-vault-core

Pure, complete vault projection and exact claim certificates for the SIM Index.

Project every canonical SIM Index fact into a deterministic note plan without copying its schema. Exact claim certificates distinguish missing, duplicate, unknown, and derived-only claims, including later row families exposed by the canonical inventory. Build later projections from `IndexDoc::inventory()` and `IndexRowRef`; admit later note targets only through the closed claim certificate. Syntax, profile selection, decoding, and filesystem writes remain separate owner layers. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-net-core

The quiet reading room that turns raw web traffic into clean, understandable pieces.

When SIM talks to web services, the bytes arriving over the wire are messy: addresses to pick apart, response headers to read, a body whose length is signalled in one of several ways, and streams that dribble in one line or one record at a time. This crate does that careful reading and nothing else. It splits addresses, parses the head of a response, works out how the body is delivered, frames incoming lines even when a line is cut across two arrivals, and decodes the common streaming formats that live services push. It touches no socket, opens no connection, and makes no decisions about what a message means; the caller keeps full control of the network and the meaning, while this crate handles the fiddly framing correctly and the same way every time.

#### sim-lib-net-http

Policy-complete blocking HTTP client for SIM capsule transports.

`sim-lib-net-http` gives storage, model runners, bootloaders, OAuth, and MCP one auditable client: bounded streaming, injected capsule transport, explicit authority, cancellation, deadlines, hostile framing rejection, and redaction-safe types. Applications keep their domain APIs without growing private HTTP stacks. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-protected-state

Bounded, binding-authenticated opaque state envelopes for SIM protocols.

Carry opaque continuation state without inventing protocol-specific cryptography. Stable, strictly bounded, versioned XChaCha20-Poly1305 envelopes. Exact purpose/audience/subject/context/expiry binding. Injected key ring, rotation policy, cryptographic RNG, and platform clock. Uniform rejection diagnostics that disclose no key, binding, or parse detail. Optional atomic single-use claims over the canonical Table compare-exchange contract. Serialization stays with the caller. Keys stay with the host. Replay guarantees exist only when the consumption ledger is used. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-search-core

Pure open search, observation, ranking-evidence, and research bundle records for SIM.

`sim-lib-search-core` keeps provider claims distinct from retrieved observations and exact citations. It carries ranking contributions without choosing a rank algorithm and exposes a pure object-safe wire boundary with stable identity. The records can cross any installed general-purpose Datum Lisp or JSON codec. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-surface-card

The shared name-translator that presents SIM's tools cleanly to outside systems and people.

Inside SIM a tool carries a structured name with a group and a dotted path. Outside systems each want that name in their own style: one tool platform allows only letters and underscores, while a human reading a menu wants the natural slashed-and-dotted form. This crate holds the single agreed rule for that translation, so a given SIM name always turns into the same external name for the same audience. It also carries a plain description spine -- a codec-neutral record of what a surface offers -- built only from core types. Concrete surfaces draw their outward names through this one door, which keeps a single source of truth for the naming rules instead of each surface bending them a little differently.

#### sim-lib-web-core

Pure web capture, representation, selector, policy, and receipt records for SIM.

`sim-lib-web-core` separates retrieved bytes from normalized text and gives each its own canonical identity. A quote is usable only when its Unicode-scalar range and exact text still match that immutable representation. Complete typed policy receipts make missing authorization a denial, never an ambient default. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-macros

A set of labels that let an author declare SIM building blocks in plain Rust and have the wiring written for them.

Adding a new capability to SIM normally means writing a pile of repetitive registration code so the runtime can find and call it. This crate lets an author skip that chore. You mark your items with simple labels -- this is a class, this is a function, this is a constructor, this is a codec, and so on -- and then point one wrapper at the module holding them. The wrapper reads the labels, checks that each declaration is complete and consistent, and generates the connecting code and, when needed, the native bridge for other languages. Mistakes such as a malformed shape or a class missing its constructor are refused right when the code is built, so a broken contract never slips through quietly.

#### sim-relation-core

Open relational domain, row, and canonical identity records for SIM.

`sim-relation-core` gives tables, domains, cells, and rows stable vocabulary while retaining SIM's ordinary data and content identity. Providers can add a logical domain without changing this crate, and every record remains visible to Card and Lisp surfaces as a canonical `Datum`. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-relation-migrate

Checked schema schema evolution programs and adoption attestations for SIM.

schema evolution programs whose every step names exact input and output schemas, plus adoption attestations for existing stores. Lossless additions may be derived; destructive or ambiguous changes must be authored and admitted explicitly. Schema drift becomes a typed refusal instead of a surprise. Providers advertise the transactional and introspection support a schema evolution needs. Canonical identities make schema evolution evidence reproducible. This foundation crate defines schema evolution data and admission. Relation sites and storage providers execute admitted programs; they do not reinterpret them. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-relation-plan

Admission and sealed checked logical relational plans for SIM.

A typed algebra for queries and mutations whose admission resolves every field, binding, domain, and operation against an exact schema. Successful admission yields opaque plans with canonical identities suitable for provider requests and evidence. Invalid bindings and type mismatches fail before provider execution. One logical plan works across installed relation providers. Canonical plan identity supports caching, receipts, and replay. This crate owns pure relational planning and admission. Schemas and domains come from foundation records; relation sites execute only checked plans. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-relation-schema

Validated logical and normalized physical relational schemas for SIM.

`sim-relation-schema` captures portable relational intent separately from a normalized observation of a provider catalog. It preserves meaningful column and key order, canonicalizes unordered collections, and rejects broken schema graphs before they cross a codec or provider boundary. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-study-core

Pure canonical study identity, evidence, transition, and decision records for SIM.

`sim-study-core` gives every SIM domain the same small vocabulary for naming a subject revision, a study coordinate, its outcomes, measurements, evidence, decisions, and selections. Records have deterministic kernel `Datum` identities and fail-closed privacy/export rules, without pulling in a database, statistics engine, runtime, or AI stack. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-table-core

The shared rulebook for naming and requesting table data across SIM.

Many parts of SIM store and fetch data arranged as tables, and they need to agree on three things: which names are allowed for a location, how relative references resolve, and how a request to read or change a table is spelled out on the wire. This crate is the single home for those rules. It checks that a path segment is a real, safe name -- not empty, not a sneaky parent escape, not carrying a stray separator -- and it resolves absolute and relative references into one canonical path. It also describes each table request in one agreed form and translates it to and from SIM data using the exact spellings the remote backends already use, so a local store and a distant one understand each other without guesswork.

#### sim-text

One lossless home for exact text that may contain code units which ordinary Unicode strings cannot represent.

Some language and file formats must preserve UTF-16 code units exactly, including lone surrogates and NUL. `sim-text` gives those formats a shared, dependency-light value instead of making every runtime or codec invent its own.

#### sim-value

A friendly toolkit for building and reading the small data shapes that flow through SIM.

SIM moves information around as compact data forms -- numbers, words, lists, and named fields. On their own those forms are bare and awkward to work with. This crate gives you a tidy, consistent set of helpers for making them and reading them back: build a value, look up a field by name, replace one field while leaving its siblings untouched, or walk into a nested spot by a simple address. Everything is done by copying rather than altering shared state, so a change never surprises code that still holds the older value. One shared home means every part of SIM speaks the same small vocabulary instead of each corner inventing its own.

#### sim-work-core

Turn a bounded change request into deterministic work whose inputs, limits, dependencies, and finish condition are explicit.

`sim-work-core` gives orchestrators one precise envelope for local code work, model work, and other bounded tasks. It verifies exact declared inputs, keeps intended targets distinct from trusted dependencies, measures full input before dispatch, and records what counts as completion. Host authority stays outside the envelope, so an implementation proposal remains reviewable data until an authorized adapter acts on it.

### sim-interference

#### sim-lib-interference-compute

accurate coherent-wave geometry is reduced on the host so ordinary portable `f32` Tensor operations can evaluate it without large-world phase loss.

- Complete fail-closed preflight before the first executor submission. - Bounded physical tiles selected from phase, element, segment, and byte limits. - Host `f64` point and forward-plane constants with a local `f32` residual. - A recorded geometry/roundoff prediction for every source and tile. - Only canonical open Tensor arithmetic and transcendental requests. - Stable deterministic pairwise accumulation of source contributions. - A canonical dense CPU baseline with executor, tile, segment, flush, phase, and predicted-error evidence. - One fixed differential report for components, amplitude, above-floor wrapped phase, and squared magnitude against the deterministic `f64` oracle. - The same differential report for dense, modeled, and materialized wgpu results. - Sanitized adapter/profile evidence with an explicit measured/not-measured boundary and a 100-repeat same-profile determinism gate. - Scoped compute-site routing that leaves the CPU registry default untouched. - Pre-submission CPU selection for absent or ineligible providers. - Resident real/imaginary Studies with upload, submission, segment, readback, adapter, profile, and tolerance evidence. - Fail-closed OOM, deadline, device-loss, execution, and readback behavior with no CPU restart after provider selection. - Explicit unavailable-wgpu refusal and automatic pre-submit CPU-choice evidence.

#### sim-lib-interference-core

this crate validates scalar-wave physics, sampling truth, and bounded work before solving begins.

Focused `f64` wrappers feed one coherent source model and exact Green-function convention. `SamplingPlane` defines finite pixel centres; `SamplingCertificate` records carrier, power-fringe, and point-envelope adequacy; `RequestPreflight` applies sampling policy and `WorkBudget`.

#### sim-lib-interference-physics

Interference observation adapter for shared physics audits.

Carry certified wave samples into a common physics audit without relabeling a normalized wave observable as physical intensity or power. Provider evidence, sampling evidence, model assumptions, origin, and influences remain visible. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-interference-runtime

this crate makes certified interference studies ordinary, Shape-checked SIM values without giving up tensor residency or provenance.

- Citizen records for problems, planes, fields, studies, evidence, and projections. - A loadable `InterferenceLib` with Shape-checked constructors, provider-routed solve, propagation-free project and analysis, bounded scenarios, and multi-tone composition. - A narrow `StudySolver` provider seam resolved from the child environment before the registry, with the deterministic reference CPU solver as default. - Two canonical Tensors for phasor components and one canonical Tensor for a scalar projection. - Fail-closed Shape and codec boundaries for dimensions, physical units, evidence counts, and phase masks. - An exact checked Lisp recipe for a 1024-by-1024 two-source cancellation study through the local evaluation fabric.

#### sim-lib-interference-solve

this crate turns an admitted coherent wave problem into a deterministic host phasor field with inseparable solve evidence.

`ReferencePhasorSolver` produces separate row-major real and imaginary `f64` component planes. `SolveEvidence` retains the sampling policy, certificate, and complete work estimate that admitted the request. `project` and `reduce_for_view` derive certified scalar fields without rerunning propagation. `analyze_fringes` adds deterministic statistics, strict local node/antinode candidates, and Michelson contrast while retaining sampling and projection identity. `ScenarioBuilder` provides bounded canonical point, plane, phased array, and discrete-aperture fixtures.

### sim-kernel

#### sim-kernel

the small, steady center that lets every SIM piece connect.

One dependable place that holds only the shared contracts -- values, expressions, symbols, capabilities, events, libraries, and dispatch records -- so everything else can grow as libraries around it. You get a runtime you can actually keep in your head, where a new codec, number kind, view, or model joins the system without becoming a special case, and where the rules that let those pieces talk to each other are named once, in one place, instead of being re-invented by every part.

### sim-ledger

#### sim-ledger

clear yearly books with exact money values and balance checks at the center.

`sim-ledger` gives SIM a plain model for personal and small-organization accounts: yearly account lists, vouchers, posting lines, and amounts stored as exact hundredths. The pieces are simple enough to inspect directly and strict enough to catch the accounting mistake that matters first, a voucher whose lines do not add back to zero.

#### sim-ledger-cli

a direct terminal path from exported books to checked yearly reports.

`sim-ledger-cli` lets a person create a ledger set, bring in exported books, see which years are present, and print balances without writing a custom importer. It keeps the workflow close to the files on disk, so every step is easy to run again and easy to inspect.

#### sim-ledger-odb

bring LibreOffice Base bookkeeping exports into the ledger model without changing the books by hand.

`sim-ledger-odb` reads the table layout and id counters that LibreOffice Base stores beside a personal ledger, then turns the familiar account, voucher, and posting exports into the shared ledger input format. It keeps the source numbering visible and lets the ledger importer enforce the same balance rules as every other path.

#### sim-ledger-store-port

Provider-neutral relational year-file port for SIM ledger.

`sim-ledger-store-port` lets a platform materialize per-year relational files behind opaque mounts while ledger code retains schema, plans, and accounting policy. Applications receive narrow ledger methods rather than driver access. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-ledger-test-support

Deterministic model mounts for ledger conformance tests.

Exercise ledger persistence and commands against supplied content without host filesystem, temporary-directory, environment, or clock access. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-ledger-books

a review desk for bookkeeping drafts before they enter the books.

This crate gives ledger workflows a place to check a proposed entry before it is written into a year. It keeps the money exact, makes the supporting references visible, and keeps local tax choices in data so tests and hosts can swap the profile without changing the ledger model.

#### sim-lib-ledger-close

exact year-end statements from local ledger files.

This crate closes a fiscal year without changing the accounting facts. It reads the ledger year, checks that the trial balance nets to zero, groups accounts by their reporting codes, and returns tables that an office workflow can review or export.

### sim-music

#### sim-lib-daw-session

A recording-studio session you can build, arrange, and bounce to audio without opening any studio software.

This gives you a headless workstation session as plain, portable data: tracks, buses, clips, transport position, plugin-chain state, and recording notes all live in one object you can save, share, or hand to a helper. It carries an audio graph patch so the whole arrangement knows how to sound. Because it needs no sound card, it can render an exact offline audio buffer for previews, checks, or review, and the same session always bounces to the same result.

#### sim-lib-midi-ble

A way to find and talk to wireless Bluetooth MIDI controllers, or to rehearse that link from saved fixtures when no adapter is around.

This handles the fiddly parts of Bluetooth Low Energy MIDI: spotting nearby devices, framing the timestamped packets they send, and wiring them in as ordinary MIDI sources and sinks. By default it runs from recorded device fixtures, so discovery can be exercised and checked without a live Bluetooth radio. Turn on the hardware option and it reaches real BlueZ adapters and places wireless endpoints as playable rows in a stream host.

#### sim-lib-midi-core

The shared vocabulary of MIDI -- notes, timing, and control messages -- that every other music tool in SIM speaks.

This is the common ground for MIDI across the whole music stack. It defines tick-based timing, the small bounded numbers MIDI uses for bytes and channels, and the event model covering note messages, meta events, and system-exclusive data. It also gives you in-memory ways to read and write streams of events, a simple note-echo transform, controller-number names, and tempo math. Because everything agrees on these types, higher tools can pass music around without translating between private formats.

#### sim-lib-midi-live

Fast in-and-out buffers that let live MIDI flow through your setup without stalling when things get busy.

This gives you fixed-size ring buffers that sit between incoming real-time MIDI and the tools that consume it. One buffer acts as both a place to write events and a place to read them back in order; another tags each event with the track it belongs to. If a consumer falls behind and a buffer fills, the oldest event is dropped and counted rather than blocking the live input, so a slow reader never freezes a live player.

#### sim-lib-midi-rtmidi

A bridge to the MIDI ports on your computer, with a stand-in mode for testing when no gear is plugged in.

This connects the SIM music stack to the ordinary MIDI ports your operating system exposes through the well-known RtMidi backend. By default it serves predictable fake ports, so you can develop and check MIDI routing with nothing physically attached. Switch on the hardware option and it enumerates real ports and opens them, while the opened streams still behave as the same MIDI sources and sinks the rest of the stack expects, including precise conversion of backend timestamps into tick time.

#### sim-lib-midi-shapes

A tidy text form for MIDI so events, tracks, and whole files can be written down, read back, and handled as first-class objects.

This gives MIDI a readable text skin. Its encode and decode functions round-trip events, channel messages, meta events, system-exclusive data, raw bytes, tracks, and full Standard MIDI Files through a compact bracketed form, reporting any trouble as clear errors. It also wraps each canonical form as a runtime citizen, so a MIDI note or track becomes an object the SIM runtime can hold, name, and reason about, published under a documented set of shape values.

#### sim-lib-midi-smf

Reads and writes ordinary .mid files, the standard way music moves between programs.

This handles the on-disk Standard MIDI File format in both directions. It parses .mid and .smf bytes into an in-memory song model and serialises that model straight back to bytes, reusing the shared MIDI event types. It preserves all three file formats, metrical and SMPTE time divisions, unknown valid meta and system events, variable-length timing, and running-status compression. Defensive read limits bound files, tracks, chunks, events, and payload allocation before untrusted sizes are copied.

#### sim-lib-midi-sysex

Makes sense of the maker-specific MIDI messages that carry synth patches and tuning tables, turning raw bytes into readable settings.

System-exclusive messages are the private channel where instruments send patches, tunings, and device settings as opaque bytes. This crate reads those payloads as structured, named messages and writes them back. It covers the universal messages every device shares, the MIDI Tuning Standard, and Yamaha's own messages including full DX7 voice and bank patches, with packed and unpacked voice conversion and correct checksums. Every data byte is validated, so bad input is flagged instead of trusted.

#### sim-lib-midi-wasm-frame

Compact, frame-safe descriptions of MIDI data ready to hand across to a browser or plugin boundary.

This packages MIDI into simple, self-contained frames that survive a trip across an interface boundary. Despite the name it does not compile any WebAssembly or ship browser glue; instead it defines the data descriptors that a web or plugin adapter can serialise and pass along, and each event frame round-trips exactly through its byte form. It is the neutral shape MIDI takes when it needs to leave the Rust core and be received elsewhere.

#### sim-lib-music-analysis

Looks at a piece of music and reveals its structure -- what chords are sounding, where the pulse is, how passages relate, and which patterns return.

This studies music material and produces structural views you can read. It turns a piano roll into per-moment frames showing which pitches are sounding, starting, ending, or held over, then segments that timeline into chord-bearing stretches with pitch ranges and pitch-class masks. Its harmonic feature adapter decodes built-in key/chord profiles or caller-declared templates through the shared finite HMM, retaining transition rows, likelihood, confidence, posterior alternatives, and bounded-work evidence. Exact metrical quantization globally aligns identified notes to a declared tempo, meter, swing, and tuplet lattice without hiding any movement. Named melody and rhythm extractors compare passages through reusable dynamic-time-warp and correlation engines while stating transposition and time-scale invariances. Bounded repeated-pattern discovery hashes candidates, exact-verifies them, and returns occurrence identities, spans, transforms, costs, support, overlap policy, and search receipts. Its Tonnetz analyst finds bounded P/L/R paths between canonical major and minor chord identities with reusable shortest-path certificates, while keeping Riemannian names as display-only projections. With its spectral option it adds a Walsh-Hadamard analysis of melodies, contours, and pitch-class windows, giving another angle on repetition and shape. It also supplies the loadable `music/algorithm-plan` application seam. A plan selects independently loaded stages by their argument Shapes, checks each result Shape, and retains the chosen implementation metadata plus every intermediate value. That makes a complete music-analysis application editable as data without turning this crate into a catch-all for MIDI, harmony, counterpoint, rendering, or realtime providers.

#### sim-lib-music-combinators

A shelf of generative players -- arpeggiators, basslines, drum patterns, step sequencers -- that turn simple inputs into steady streams of notes.

This layers reusable players on top of the core music types. Feed each one musical raw material -- chords, scales, drum kits, step lanes -- and it renders a deterministic stream of play events with matching trace data, so the same settings always give the same performance. The collection covers arpeggiation in a couple of flavours, walking basslines, drum patterns including a Euclidean generator, polyphonic step sequencing, and multi-stream note generation. It also joins editable harmony rules to the named pitch, ratio, sonance, and voice-leading measures, then applies exhaustive, factored, certified layered, or beam planning without hiding bounds, failures, cost, or optimality evidence. For higher-order composition, a music carpet arranges the same exact music values on named finite axes, delegates cell edits to transform chains, and converts pitch and time to audited relative forms. Bounded rewrite catalogs add context-aware musical grammars, scale-following pitch-map data, and stable progression-tree identities while retaining every limit and derivation.

#### sim-lib-music-consonance

Explains exact score-window sonance and proposes reversible additions without losing musical evidence.

This library splits a canonical score, identity-bearing staff, or fully realized MIDI timeline at every exact onset and release. Each half-open window retains duplicate pitches as distinct events together with voice, note, event, onset, release, velocity, channel, articulation, and source evidence. Each window reports pitch, acoustic, exact-ratio, commonality, and voice-leading metrics separately. Roughness mass and normalized density remain different named components. There is no default weighted average hiding which model made a musical judgment. The loadable `music/consonance/evaluate` function returns the same structure as Lisp data, including exact rational spans and every retained identity. For completion, callers supply typed note, ornament, chord, pedal, doubling, and voice candidates together with named per-window metric thresholds, protected spans and identities, pitch ranges, style limits, and ordinary `SearchControl`. The selected `ConsonancePatch` is bound to the source staff's kernel content identity. Applying it only adds material; removing it verifies every added value before restoring the exact source, including all ids.

#### sim-lib-music-core

The heart of the music world in SIM: notes, chords, melodies, and scores, plus the timeline they live on.

This supplies the concrete music domain the rest of the stack works with. It defines the music object model -- notes, chords, melodies, and scores -- along with the piano roll and time grid they sit on, identity-bearing staffs, exact snapshots and change streams, events and lanes, players and playables, performances and takes, an arranger, freeze surfaces, and trace data. Its conversion lattice moves between catalog score forms with stable voice, note, and event identities; unrepresentable labels, rests, lanes, grids, or voice choices are returned as typed losses instead of disappearing.

#### sim-lib-music-counterpoint

Explains contrapuntal mistakes, maps thematic overlap, and generates bounded reversible companion voices.

This library aligns every voice at exact rational note boundaries and checks inspectable species or caller-authored rules for intervals, motion, range, crossing, overlap, duration, and prepared or resolved dissonance. Each failure names the involved voices and notes, the exact time span, the rule, and the measurement that failed. Its stretto side derives bounded delayed and transformed entries, records legal pairs in the shared graph model, finds pairwise-compatible cliques and chains, and offers fused counterpoint views with transform provenance. These are analysis candidates, never silently presented as generated composition. Its generation side compiles the same rule set to inspectable finite CSP variables and pitch domains, then delegates propagation, scoring, deterministic seed order, work/frontier/result limits, and cancellation to the shared bounded search engine. Each legal result is a strictly additive, content-bound patch whose checked inverse restores the fixed cantus byte-for-byte.

#### sim-lib-music-lift

Raises a plain MIDI file into something richer -- a readable piano roll, a chord progression, or separated voices.

Lifting takes a low-level recording and pulls more meaning out of it. This crate reads a parsed MIDI file and raises it into a structured music view: a piano roll, a moment-by-moment analysis roll, a chord progression, or a counterpoint of separated voices. Each lifter reports back not just the result but diagnostics that explain any lossy or ambiguous choices it had to make, so you can trust what you got and see where it guessed. Convenience entry points make each lift a single call.

#### sim-lib-music-lower

Takes a structured piece of music and renders it back down into a playable MIDI file.

Lowering is the reverse of lifting. This crate takes a structured music object or a full score and turns it into a concrete, playable Standard MIDI File, then serialises that file to bytes ready to save or send. Options let you set the timing resolution, supply a tempo map, and decide how voices are spread across MIDI tracks, so the rendered file lands in the shape a sequencer or player expects.

#### sim-lib-music-notation

Moves canonical SIM scores through readable LilyPond and bounded, security-reviewed MusicXML partwise notation.

This is the notation surface for SIM music. It converts between the canonical `Score` and two deliberately bounded exchange forms: a human-writable LilyPond subset and a MusicXML 4.0 `score-partwise` profile. MusicXML parsing rejects DTDs, entity declarations, unknown extensions, and resource overruns. Stable part/event ids travel in the report sidecar, and every accepted loss is named without introducing another score model. The loadable surface is one Shape-described `music/notation/import` function. Its result carries the existing `music/Score` citizen read-construct, retained ids, and losses; MusicXML is a profile of the notation organ, not a new codec family.

#### sim-lib-music-serial

keeps serial plans immutable, explicit, and honest through realization.

This library is the structural source for serial practice. A plan retains exact row identity, stable event identity, role/origin provenance, parent evidence, voice identity, simultaneous groups for chords, and a validated precedence DAG for what must happen before what. It never fabricates a total onset order just to make a chord easy to store.

#### sim-lib-music-shapes

Gives every music object a readable text form and makes it a first-class object the SIM runtime can hold and match.

This applies the SIM shape protocol to the music types. It provides read-and-construct citizen descriptors that round-trip music objects through canonical text forms, a bracketed codec that encodes and decodes every music representation, and a loadable library that registers documented shape values for the music namespace. The codec is the canonical text bridge: encode functions render a music value to its text form, and decode functions parse that text straight back into the matching type. The same library now exposes a deliberately narrow symbolic-serial bridge. A `#(SerialSeries ...)` value is decoded into `sim-lib-serial-core`, checked against its alphabet and aggregate rule, and returned through `music/serial/validate` with ledger and shared permutation-rank evidence. Shape code adapts the value; it does not copy serial policy or discrete algorithms.

#### sim-lib-music-synth

A kit of software synthesizers -- from a DX7-style FM engine to modular System 55 and 700 rigs -- that you can play entirely in code.

You get a full bench of playable synth building blocks: oscillators, filters, envelopes, LFOs, modulation routing, and voice allocation for polyphony. On top of those parts sit several recreations of classic instruments, including a Yamaha DX7-style FM voice, a Korg PS-3300-style machine, and the big System 55 and 700 modular systems, each with ready patches and render fixtures. Everything is pure software, so you can dial in a sound, hear it, and reuse it without owning a rack of vintage hardware.

#### sim-lib-music-transform

Reworks musical material with classic and exact score-aware moves, with an identity-addressed edit report every time.

This applies transformations to music. It covers the classic operations a composer reaches for -- transpose, invert, retrograde, augment, and diminish -- plus exact staff sustain, slur, expansion, delayed-note voice separation, register unwrapping, progression multiplication/overlay/slice/repeat, periodic rhythm masks, configurable remaps of pitch and time, pattern mutators, and a gated custom event-filter pipeline. Certified voice leading works directly over stable voice, note, and event identities, including unequal voice counts, doubling, crossing policy, deterministic ties, and adjacent-path evidence. Exact staff transforms keep rational time and report every duration, onset, articulation, pitch, voice, removal, and repeated-identity edit.

#### sim-lib-music-wasm-frame

Frame-safe descriptions of music objects, ready to carry across to a browser or plugin without dragging the whole engine along.

This packages music into simple frames that travel cleanly across an interface boundary. Despite the name it compiles no WebAssembly and ships no browser glue; it defines frame-safe music descriptors and the stable string names that wasm-engine entrypoints go by, so a browser or plugin adapter has fixed identifiers to bind against. It carries no compiled engine and runs nothing itself -- it is purely the settled shape music takes at the edge.

#### sim-lib-pitch-chord

Builds chords from notes, scale degrees, or jazz symbols, voices them, and can harmonize a melody for you.

This is the chord workshop. It builds chords from raw pitches, from scale degrees, or from jazz-style symbols, then reshapes them with voicing and velocity policies to sit and sound the way you want. Chord and voicing palettes remove exact duplicates while keeping stable identities. Complete harmony programs stay as editable data: cadence chains, hard rules, weighted preferences, voice changes, and render settings travel together with evidence for every decision. Optional learned-transition preferences are transparent finite counts with smoothing, held-out scores, stable serialization, and corpus provenance; they never become legality gates. The same finite harmonization problem runs through exhaustive, factored-backtracking, certified layered-DP, or beam strategies under explicit controls. Generative players harmonize incoming pitches against a chosen scale, and a chord-progression sequencer plus a roman-numeral-aware suggester carries a progression forward.

#### sim-lib-pitch-core

The basic alphabet of pitch -- notes, note names, octaves, and the distances between them -- that the rest of the theory tools share.

This defines the foundation pitch types every other pitch crate builds on: the twelve pitch classes counted mod-12, octave-aware pitches, spelled notes with letter and accidental, and intervals measured in semitones. It follows the familiar conventions where C is zero and middle C is MIDI note 60, so the numbers line up with what musicians and MIDI both expect. Higher crates lean on these types instead of inventing their own.

#### sim-lib-pitch-dissonance

Scores how tense or restful a group of notes sounds, from several theoretical points of view at once.

This rates a collection of pitch classes for dissonance against a set of interchangeable models. It offers an interval-vector weighting, a Forte-style complexity measure, a key-relative model that weighs how notes function in a key, and a tritone-density ratio. It also compares contextual pitch windows with separately named roughness, commonality, leading, motion, pseudo-partial, multiplicity-aware interval-vector, and exact-ratio components. Each result keeps roughness mass, normalized density, harmonic context, and provenance separate, with explicit interval-difference, merge, context-window, duplicate, voice-identity, normalization, and weighting policy. The historical tritone-density binning is still available, but only as a named compatibility dialect. A registry runs every model at once so you can compare readings, and the whole set installs as a runtime library you can call on demand.

#### sim-lib-pitch-namer

Names a group of notes in every musical language at once -- and translates a name from one school to another.

This is the aggregator over the pitch-naming schools. It defines the shared naming interface and the taxonomy of schools, then drives every built-in one -- Forte set-class names, functional roman numerals, plain prime forms, neo-Riemannian labels, and jazz chord symbols -- through a single registry. That registry can label a set of notes in every school at once and translate a label from one school into another, so a chord can carry many names side by side.

#### sim-lib-pitch-namer-forte

Gives any group of notes its Forte set-class name, the standard label set theory uses.

This implements the Forte naming school. It maps a group of pitch classes to its Forte set-class name -- for instance 4-27 for a dominant seventh -- through a lookup table of prime-form patterns. Before matching, it normalises the set to prime form, so any transposition or rotation of the same shape resolves to one name. The result is a stable, standard label that scholars and analysis tools recognise.

#### sim-lib-pitch-namer-jazz

Reads and recognises jazz chord symbols, turning names like Cmaj7 or Am7/G into chords and back.

This implements the jazz naming school. It parses jazz chord symbols such as Cmaj7 or Am7 over a G bass into a structured symbol, realises them as concrete chords, and works the other way too: given a group of notes it recognises which jazz chord they form by trying every root and quality. It speaks the shorthand working jazz musicians actually write on a chart.

#### sim-lib-pitch-namer-riemann

Labels a triad by its function -- major or minor tonic -- in the neo-Riemannian style.

This implements the Riemannian naming school. It labels a triad by its functional quality relative to its root, telling a major triad from a minor one through case -- an upper-case letter for the major function, a lower-case letter for the minor. It rotates a group of notes so the root sits at zero, matches the major or minor triad pattern, and returns nothing for sets that are not triads, keeping its answers honest.

#### sim-lib-pitch-namer-roman

Reads a chord in the context of a key and names its scale degree -- I, V7, and so on -- the way theory class does.

This implements the functional roman-numeral naming school. Given a key, it labels a chord by its scale degree from one through seven and by its quality, using upper-case numerals for major chords, lower-case for minor, a small circle for diminished, and seventh suffixes -- so a dominant seventh in a major key reads as V7. It needs a key to work against and returns a plain diagnostic when a chord will not fit.

#### sim-lib-pitch-ratio

Keeps just-intonation style intervals as exact reduced ratios.

It validates positive ratios, reduces them to canonical identity, optionally folds them into one octave, exposes bounded prime-factor vectors, ranks finite prime-limit vectors with the discrete mixed-radix machinery, searches for nearby ratios under explicit `SearchControl` bounds, analyzes exact chord interval matrices, and walks cycle-safe ratio relation trees.

#### sim-lib-pitch-scale

Defines scales and modes and can snap incoming notes onto the scale you choose.

This gives you scales and modes as working objects. It defines the diatonic and symmetric modes, anchors a mode to a tonic to make a concrete scale, and provides the diatonic operations built on them -- degree lookup, moving notes up and down within the scale, and mapping chord tones to scale tones. Performance-oriented players go further, quantizing, filtering, or remapping incoming pitches onto a chosen scale so a part stays in key.

#### sim-lib-pitch-serial

turns one exact chromatic aggregate into trustworthy P, I, R, and RI families without losing provenance.

`sim-lib-pitch-serial` accepts only rows containing each of SIM's canonical twelve `PitchClass` values exactly once. It reuses the general serial aggregate validator, so malformed rows fail with typed evidence while pitch identity stays shared with the rest of the music stack.

#### sim-lib-pitch-set

Packs a group of pitches into a compact bit pattern and runs the set-theory operations on it fast.

This models unordered groups of pitches as compact bitmasks. A twelve-slot mask packs the pitch classes into a small integer and supports transposition by rotation, inversion, numeric normalisation, conventional normal-order and prime-form classification, complement and inclusion checks, symmetry scans, Z-relation checks, and the interval-vector census that set theory leans on. Its typed relation report retains every exact Tn/TnI operator and keeps conventional T/TI equivalence, inclusion, common tones, complement classes, interval vectors, and Z-relations distinct. A wider mask does the same across the full 128-key range. Companion types pair a mask with an optional root and encode chords as stacks of thirds, giving analysis tools a quick, exact representation.

#### sim-lib-pitch-shapes

Gives pitches, scales, chords, keys, and strict tone rows a readable text form and makes them objects the SIM runtime can hold.

This is the text and runtime surface for the pitch theory tools. It provides string round-trips for pitches, intervals, pitch-class masks, scales, keys, chords, chord symbols, and strict twelve-class tone rows, wraps each canonical form in a citizen descriptor for read-and-construct evaluation, and exposes the types as SIM shapes through a loadable library. In short, a scale, chord, or row becomes something you can write down, read back exactly, and hand to the runtime as a named object.

#### sim-lib-pitch-wasm-frame

Frame-safe descriptions of pitch data, ready to carry across to a browser or plugin boundary.

This packages pitch data into simple, self-contained frames that survive a trip across an interface boundary. Despite the name it compiles no WebAssembly and ships no browser glue; it defines the data descriptors that a web or plugin adapter can serialise and pass along. It is the neutral shape pitch information takes when it needs to leave the Rust core and be received by some other surface.

#### sim-lib-serial-core

builds serial technique over the symbols the work actually uses.

`sim-lib-serial-core` validates and transforms ordered series over any finite alphabet, from pitch classes to gestures, durations, dynamics, registers, or a project's own symbol vocabulary. Aggregate intent remains explicit data: exactly-once, no-repeat, declared multiplicity, declared omissions, projected classes, or free order. Every accepted series carries an `AggregateLedger` showing what was observed and expected.

#### sim-lib-sound-audio-lift

Listens to raw audio and works out the notes hiding inside it.

This analyses raw recorded audio and lifts it into pitched note candidates and reviewable musical features. The loadable `sound/lift/pitch-track` call and matching Rust API run YIN and probabilistic YIN to recover a monophonic contour with confidence, frequency bounds, voiced probability, rejected alternatives, explicit interpolation policy, and exact frame provenance. The composed `sound/lift/analyze` call adds bounded onset strength and latency-aware peak picking, certified varying-tempo beat paths, meter hypotheses, zero-crossing rate, mel/Bark/ERB filterbanks, policy-complete MFCCs, chroma, and key/chord sequences with posterior alternatives. For polyphonic material, the existing spectral-peak and harmonic-comb candidates continue into identity-bearing partial tracks through certified assignment and DTW continuity evidence, with explicit birth, death, gap, crossing, work, and track-limit policy. Phase-preserving STFT and checked overlap-add reconstruction make those frames reusable, while tuning-anchored constant-Q and explicit chroma folding turn them into octave-independent musical evidence. With its music option turned on, note results convert straight into piano rolls, diff rolls, and counterpoint you can work with.

#### sim-lib-sound-bridge

Connects MIDI notes to actual sound, deciding which instrument, tuning, and voice each note plays through.

This is the junction between the MIDI world and the sound world. It consumes MIDI events and produces scheduled tones, resolving each note's program through a bank of timbres, its pitch through a tuning, and its polyphony through a pool of voices. Per-channel settings and state let it track and shape behaviour independently on each channel, and it installs as a runtime library so the whole bridge is available on demand.

#### sim-lib-sound-core

The basic building blocks of sound -- frequency, loudness, and the ingredients of a tone.

This defines the foundation acoustic types the whole synthesis layer shares: frequency, amplitude, and phase quantities, and the partial, envelope, and tone models that build a spectral tone out of sinusoidal components. It also includes helpers for sensible default envelopes and for converting equal-temperament pitches to frequencies. These are the small, shared pieces every sound crate assembles into something you can hear.

#### sim-lib-sound-dissonance

Estimates how rough or smooth two or more sounds are together, using established psychoacoustic models.

This scores the sensory roughness of sound using a family of well-known psychoacoustic estimators -- Plomp-Levelt, Sethares, Helmholtz beating, and harmonic entropy. Results keep roughness mass, normalized density, harmonic context, curve family, and partial-policy evidence separate, including skipped inaudible pairs. A registry lets you look models up by name and run them, and a runtime surface installs the whole set as a library. Unlike theory-based scoring, these models work from the actual spectral content, so they judge how a combination genuinely sounds to the ear.

#### sim-lib-sound-gm

The standard General MIDI instrument and drum set, so program numbers map to the sounds everyone expects.

This provides the General MIDI sound set. It includes the standard drum map, naming each percussion key and resolving its label, and a mapping of the 128 standard melodic programs onto concrete timbres in a timbre bank. In short, it makes the familiar General MIDI numbering -- where a given program means a particular instrument -- resolve to real sounds the SIM stack can play.

#### sim-lib-sound-render

Renders sound, transforms time and pitch, and reports loudness, true peak, and normalization decisions.

This renders tones into playable audio, then handles the policy-heavy offline work around that PCM. It can stretch duration and shift pitch independently through the existing phase-preserving STFT, measure EBU R128 momentary and integrated loudness with ITU-R BS.1770 K-weighting and true peak, and normalize through one fully reported gain. Its float output is never silently clipped or limited.

#### sim-lib-sound-shapes

Gives every sound ingredient -- tones, spectra, timbres, tunings -- a readable text form and makes it a runtime object.

This gives the sound layer a text skin. Its encode and decode functions round-trip the sound types -- frequency, amplitude, phase, partial, envelope, tone, spectrum, timbre, filters, tuning descriptors, dissonance models, and the bridge and renderer options -- through their bracketed text forms. Citizen descriptors wrap those forms as first-class objects, and a runtime surface installs the shape definitions as a library, so a timbre or tuning becomes something you can write, read back, and hand to the runtime.

#### sim-lib-sound-spectrum

Breaks a sound into its frequencies and measures its character -- brightness, peaks, and how it changes.

This gives you the frequency-domain view of a sound. It builds a spectrum -- a magnitude picture across frequency -- either from a synthesized tone or from recorded samples, then measures the common descriptors that summarise timbre: the peaks, the spectral centroid that tracks brightness, flatness, rolloff, and flux that tracks change over time. It turns a raw sound into a handful of readable numbers about its character. Recorded-sample transforms reuse the generic numbers-signal real FFT. This sound crate keeps the public `Spectrum` API, physical hertz bins, amplitude descriptors, and source provenance without maintaining a second Fourier implementation or convention.

#### sim-lib-sound-timbre

A library of instrument voices and the filters that colour them, from pure sines to plucked strings and bells.

This defines timbre -- a named synthesis recipe with a default envelope, descriptive metadata, and a chain of filters. Its recipes cover pure sine, sawtooth, square, and triangle waves, organ pipe, plucked Karplus-Strong strings, FM, and inharmonic bell sounds, and its filter family shapes their spectra. A runtime surface installs the built-in timbre cards as a library, so a set of ready voices is available to play the moment you need them.

#### sim-lib-sound-tuning

A collection of tuning systems, from modern equal temperament to historical temperaments, that decide the exact pitch of every note.

This provides tuning systems and temperaments as interchangeable objects. It includes equal temperament, just intonation, Pythagorean, quarter-comma meantone, Werckmeister III, Young, and arbitrary Scala cents tables, each mapping pitches to and from frequencies. A serialisable descriptor can build any of them, and a runtime surface installs the built-in tuning cards as a library, so switching how an instrument is tuned is a matter of choosing a different system.

#### sim-lib-sound-wasm-frame

Frame-safe descriptions of sound data, ready to carry across to a browser or plugin boundary.

This packages sound information into simple frames that travel cleanly across an interface boundary. Despite the name it compiles no WebAssembly and ships no browser glue; it defines frame-safe sound descriptors and the stable string names that wasm-engine entrypoints go by, so a browser or plugin adapter has fixed identifiers to bind against. It carries no compiled engine and runs nothing itself -- it is the settled shape sound data takes at the edge.

#### sim-lib-stream-bridge

Converts flowing streams between MIDI and audio so one kind of stream can feed the other.

This adapts finite streams of data packets between MIDI and PCM audio, leaning on the existing sound and audio-lifting crates to do the actual conversion. It lets a MIDI stream become an audio stream, or audio become notes, as a step in a pipeline. It deliberately does not talk to host audio or MIDI devices itself; it only reshapes the data as it passes through.

#### sim-lib-stream-file

Owns accountable stream files plus bounded, auditable channel mapping and PCM16 conversion.

This provides source and sink adapters backed by the filesystem, so a stream can be fed from a file or written out to one. Every read and write stays behind an explicit file capability and is recorded as a filesystem effect. Its WAV owner also maps finite channel layouts and quantizes float PCM with explicit clipping evidence and reproducible TPDF or first-order noise-shaped dither.

#### sim-lib-stream-midi

Wraps live MIDI sources and sinks so they plug into the SIM streaming pipeline as ordinary packets.

This adapts the existing MIDI memory, source, and sink pieces into the stream system's packet form, so MIDI can flow through a streaming pipeline like any other material. It keeps to the shared MIDI contracts rather than adding new device backends, so it works with whatever MIDI plumbing is already in place. It is the connector that lets MIDI join the stream world without changing how MIDI itself behaves.

### sim-numbers

#### sim-lib-numbers-ad

It works out how fast a calculation changes without you ever doing calculus by hand.

When you have a formula and you want to know how sensitive its answer is to each input, this gives you those slopes automatically and exactly. It tracks the rate of change alongside every value as your computation runs, so you get precise derivatives instead of the shaky estimates you would get from nudging numbers and comparing. It handles both quick single-input cases and large calculations with many inputs at once, and it works across the different kinds of numbers the system understands. You write the formula once; the sensitivity information comes along for free.

#### sim-lib-numbers-arith

It lets you add, subtract, multiply, and divide numbers of different kinds together and always get the right answer.

Real work mixes number types: a whole number here, a fraction there, a decimal somewhere else. This handles the everyday operations across all of them so you never have to stop and convert by hand. When you combine two different kinds, it quietly widens both to a shared kind that can hold the result without losing anything, then does the sum. If one of your inputs is a symbol rather than a concrete value, it hands the work to the algebra layer instead of failing. Plus, minus, times, divide, and running totals over a list all just work.

#### sim-lib-numbers-bigint

It handles whole numbers of any size, far beyond what an ordinary calculator can hold.

Ordinary computer numbers have a ceiling; go past it and they quietly wrap around to nonsense. This removes the ceiling entirely. You can multiply enormous values, count things that run into the billions of billions, or work through problems where the numbers keep growing, and every digit stays exact. There is no rounding and no silent overflow. When a result naturally becomes a fraction, it flows smoothly into the exact-fraction world so precision is never dropped along the way. Big whole-number math simply behaves the way a careful person with unlimited paper would expect.

#### sim-lib-numbers-bool

It gives you plain true-and-false values that slot neatly into the rest of the math.

Yes-or-no answers are everywhere: a test passed, a box is checked, a condition held. This treats those true and false values as first-class members of the number family. Because it sits at the very bottom of the ladder of number kinds, a true or false can rise naturally into a whole number or a decimal whenever your calculation calls for it. That means a simple flag can be counted, summed, or averaged without any awkward conversion. You get clean logical values that also cooperate with ordinary arithmetic when you need them to.

#### sim-lib-numbers-cas

It lets you work with math as symbols and formulas, not just crunched-down numbers.

Sometimes you want to keep the x in your equation rather than pin it to a value right away. This gives you that: you can hold expressions in their algebraic form, carry unknowns through a calculation, and tidy them up. It knows the common cleanups, so adding zero disappears, and messy expressions shrink to their simplest equivalent. You can move freely between a symbolic formula and the ordinary values it represents, so nothing is trapped in one world. It is the foundation that lets the system reason about the shape of an equation, not only its final number.

#### sim-lib-numbers-cas-diff

It does calculus on your formulas, finding derivatives and integrals as tidy new expressions.

Give it a formula and ask for the derivative, and it hands back the answer as a clean formula you can read, reuse, and simplify further. It also works the other way, finding integrals symbolically. This is the calculus you remember from school, done automatically and exactly on the algebraic form rather than on approximate numbers. Because the set of rules it follows can be extended, you or the system can teach it how to differentiate new operations, and it will apply them wherever they appear. The result is real, symbolic calculus you can trust rather than a numerical guess.

#### sim-lib-numbers-cas-eval

It takes a symbolic formula and works out its value once you supply what the unknowns stand for.

You hold a formula with names like x and y in it, and eventually you want an answer. This is the part that plugs in the values you provide and computes the result. It can run in two ways: give it every value and it produces a concrete number, or leave some blanks and it keeps those parts symbolic, returning a partly-worked expression instead of complaining. An unknown you never filled in survives as itself rather than causing an error. That flexibility means you can evaluate as much as you know now and finish the rest later.

#### sim-lib-numbers-codec

It is how a new kind of number announces itself so the system knows how to read and write it.

When someone wants to add a fresh kind of number to the system, that new kind needs a way to introduce itself: this is my name, here is how to recognize me when I appear in text, here is how to show me back. This provides the tidy paperwork for that introduction. It builds the small description a number provider hands to the runtime so the runtime can accept the new kind everywhere, reading it from what people type and printing it back out. The registration is uniform, so every number kind joins on equal footing.

#### sim-lib-numbers-complex

It gives you complex numbers, the two-part numbers that engineering and physics rely on.

Some problems, like waves, signals, and rotations, are far easier to describe with numbers that have both a real and an imaginary part. This gives you those complex numbers and the arithmetic that goes with them, so you can add, multiply, and combine them naturally. Just as importantly, ordinary whole numbers, decimals, and fractions can rise into complex form whenever a calculation needs it, so you can freely mix a plain value with a complex one and get a sensible answer. It is the meeting point where the everyday number kinds gain their extra dimension.

#### sim-lib-numbers-continuation

Bounded pseudo-arclength continuation with reviewable predictor/corrector evidence.

`sim-lib-numbers-continuation` follows a residual manifold through turning points using secant/tangent prediction and a bordered Newton corrector. Every accepted point carries its residual, tangent, normal, corrector report, and fold classification; rejected predictions and adaptive step decisions remain reviewable. Work, domain, and loop limits are explicit, so traces are bounded and a recorded pair of points can resume deterministically. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-numbers-core

It is the shared groundwork that lets every kind of number in the system behave consistently.

Every number kind, whether whole numbers, decimals, or fractions, needs the same basic scaffolding: a common way to be recognized when typed, a common way to be shown and browsed, and a shared understanding of how one kind grows into another. This provides that common ground once so each kind does not reinvent it. It carries the master registry of number kinds and the map of how they widen into one another, giving the whole family a single, agreed-upon backbone. The payoff is uniformity: numbers of different kinds all look, read, and promote the same predictable way.

#### sim-lib-numbers-exotic

It represents numbers to unlimited precision by unfolding them only as far as you actually need.

Some numbers, like certain famous constants, have digits that never end. This holds such values in a form that can, in principle, go on forever, yet it only computes the detail you ask for. You can request an ordinary decimal approximation and it will unfold just enough to give you one, without ever pretending the value was finite in the first place. Built-in constants come ready to use. It is a way to keep endlessly-precise real numbers around and draw from them on demand, so accuracy is a dial you turn rather than a limit you hit.

#### sim-lib-numbers-extended

Normalized double-double scalar and runtime number domain for SIM.

`sim-lib-numbers-extended` injects a normalized double-double scalar through SIM's shared numerical algorithm contract. It retains about 106 significant binary digits across cancellation-heavy work, preserves exact component bits in runtime records, and participates in the canonical promotion lattice. Use it when binary64 is almost sufficient and an arbitrary-precision engine would obscure bounded numerical work. The checked convergence specimen runs root, quadrature, ODE, polynomial, and decomposition kernels over both scalar types through the same generic implementations. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-numbers-f64

It gives you everyday decimal numbers, the fast, general-purpose values most calculations use.

Most practical math runs on decimal numbers: measurements, averages, prices, physics. This provides the standard double-precision decimals that strike the common balance of wide range, good accuracy, and quick computation. You get the ordinary arithmetic on them, and when a calculation reaches into the complex plane, these decimals rise smoothly into complex form so nothing stalls. This is the workhorse number kind, the one you fall back to when you just need to compute a real-world quantity without fuss. It is dependable, quick, and understood the same way across the entire system.

#### sim-lib-numbers-fixed

It offers whole numbers in specific sizes, so you can match the exact range and storage a task needs.

Not every count needs the same amount of room. Sometimes a small, tightly-bounded number is exactly right; other times you want a wider one. This gives you a whole family of sized whole numbers, both the ones that allow negatives and the ones that only count upward, across a range of widths. You pick the size that fits, and values step up into larger sizes along a clear widening path when a calculation grows. This lets you be deliberate about how much range a number holds, which matters when you care about compact storage or matching an outside format.

#### sim-lib-numbers-float

It provides compact decimal numbers that trade a little accuracy for smaller size and speed.

When you have a great many decimal values and do not need the fullest precision, a lighter decimal kind pays off. This gives you single-precision decimals: half the storage of the standard kind, which means more of them fit in memory and they move faster. You get the ordinary arithmetic on them, and whenever more accuracy is called for, they rise into the fuller decimal kind without any manual step. It is the right choice for large collections of measurements or graphics-style data where being compact matters more than the last few digits.

#### sim-lib-numbers-func

It turns a function itself into a value you can name, pass around, and call whenever you like.

A function, the rule that turns inputs into an output, becomes a thing you can hold in your hand here. You can define one, store it, hand it to another part of your work, and call it later with real inputs to get a result. The rule underneath can be a symbolic formula or a built-in operation, but from the outside it is simply a callable value. You can also ask for its slope, the direction and rate at which its output changes. That makes functions as easy to work with as ordinary numbers.

#### sim-lib-numbers-i64

It provides the standard whole numbers, positive and negative, that most counting and indexing use.

Counting, indexing, tallying, tracking positions: this is the ordinary whole-number kind that handles all of it. It covers a very wide range of positive and negative values and does the everyday arithmetic on them quickly. When a calculation turns a whole number into something that needs a decimal or an exact fraction, it rises smoothly into those kinds so precision is preserved rather than dropped. This is the go-to integer for typical work, the dependable middle ground that is roomy enough for almost any count yet fast and simple to use.

#### sim-lib-numbers-implicit

Evidence-carrying Radau IIA integration for stiff ODEs and index-1 DAEs.

`sim-lib-numbers-implicit` advances stiff ODEs and genuine index-1 DAEs with three-stage, fifth-order Radau IIA. Every result explains where its Jacobian came from, why it was rebuilt, how often its factor was reused, whether Newton failed, and what rank and conditioning the accepted linear systems exhibited. Collocation polynomials provide continuous output and event location. Dense output is never manufactured from an unconverged stage, while singular Jacobians and work exhaustion are explicit refusals rather than dubious values. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-numbers-interval

Sealed, evidence-carrying interval certification for SIM.

Make numerical proof a type boundary. `EstimateInterval` reports useful uncertainty without claiming containment. `CertifiedInterval` is issued only by reviewed kernels, carries replayable evidence, and is the only input accepted by definite threshold classification and verified root tests. Directed binary64 operations cover every exceptional case explicitly; exact rational intervals provide an independent oracle. Unsupported elementary functions refuse certification instead of dressing a library approximation as proof. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-numbers-method

Validated bounded numerical method plans and canonical cross-domain evidence.

`sim-lib-numbers-method` gives every numerical algorithm the same durable answers to the questions that matter: which registered method ran, what bound admitted it, why it stopped, which exact criterion converged, what error it achieved, at what precision, and under which execution identity. Success cannot be forged from a boolean. Convergence must name a requested criterion and carry an achieved value within its threshold. Work counters saturate safely. Canonical `Datum` projections preserve every finite binary64 bit--including signed zero--and reject ambiguous NaNs. Existing dense-solve, statistics, and signal reports remain the authoritative domain evidence. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-numbers-numeric

It solves the hard calculus problems by careful number-crunching when a neat formula is out of reach.

Many real problems have no tidy formula answer: you still need the slope of something, the area under a curve, or how a changing system evolves over time. This computes those by numerical means. It can estimate rates of change, add up areas through integration, and step a system forward through equations that describe motion or growth. Better still, it lets you assemble these into a small pipeline: pair a function with a method and a task, and get back a runnable job you can inspect and execute. Because the underlying methods are interchangeable, you can pick the approach that suits your accuracy and speed needs.

#### sim-lib-numbers-optimize

Bounded optimization and evidence-carrying least squares for SIM.

Minimize scalar and smooth multivariate objectives, fit nonlinear models, and solve bounded linear least squares without hiding bounds behind clipping. SIM returns brackets, active sets, rank, residuals, covariance availability, termination, and resource use. Optional assignment conversion delegates to the single certified discrete solver and preserves its certificate and work receipt. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-numbers-poly

Evidence-carrying dense coefficient polynomials for SIM.

`sim-lib-numbers-poly` provides ordinary, Laurent, and Puiseux coefficient records without confusing their exponent domains. It evaluates by Horner with error bounds, performs exact rational division and GCD, recovers complex roots with multiplicity and backward-error evidence, and constructs Pade approximants only when their defining system is numerically full rank. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-numbers-prelude

It switches on the whole math toolkit in a single step, so everything is ready at once.

Rather than turning on each number kind and capability one at a time, this brings the entire standard set to life together. In one move you get the everyday numbers, exact fractions, arbitrary-size whole numbers, complex numbers, symbolic algebra, functions, grids of numbers with their specialized versions, and the numerical solving tools. It is the convenient bundle: install it and the full number stack is loaded and cooperating, with no need to remember which pieces to include or in what order. For most work this is the one thing you reach for to get a complete, working math environment.

#### sim-lib-numbers-quad

It measures the area under a curve and estimates slopes by clever, careful sampling.

When you need the total accumulated by a quantity, the area beneath its curve, this works it out by sampling the curve and adding up the pieces. It offers both steady, evenly-spaced approaches and smarter adaptive ones that spend extra effort only where the curve is tricky, so you get accuracy without wasted work. It also estimates how fast a quantity is changing by comparing values at nearby points. These are the practical tools for integration and slope-finding when the shape is known only by the values it produces, and you can choose the rule that fits your precision and cost.

#### sim-lib-numbers-quantity

Exact semantic dimensions, units, and generic physical quantities for SIM.

`sim-lib-numbers-quantity` keeps magnitude, dimension, semantic kind, unit, and measurement role separate. Exact unit conversions stay in the installed scalar domain, affine temperature points obey affine laws, and energy cannot be silently accepted as torque merely because both have the same SI exponents. Use it for durable scientific APIs, checked physical data exchange, and runtime values that must survive Shape admission and general expression codecs without growing the SIM kernel. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-numbers-rational

It keeps fractions exact, so one-third really stays one-third instead of a rounded decimal.

Decimals quietly round fractions, and those tiny errors add up. This keeps fractions as fractions, an exact top number over an exact bottom number, so a third plus a third plus a third is exactly one, not a hair off. It always reduces to lowest terms, and because it is built on unlimited-size whole numbers, the fractions can be as fine or as large as needed with no loss. It moves cleanly between whole numbers and decimals as well, so you can slip into exact mode where precision matters and back out when you just want an approximation.

#### sim-lib-numbers-rk

It follows how a changing system moves over time, step by careful step.

Many things are described not by where they are but by how they change: how fast something cools, how a population grows, how an object swings. Given that description, this traces the actual path forward through time. It advances the system in small increments, and it offers both steady fixed-size steps and adaptive ones that shorten where the motion is delicate and lengthen where it is calm, so you get accuracy where it matters and speed where it does not. The result is a faithful trajectory you can follow from a starting point onward as the system evolves.

#### sim-lib-numbers-root

Bracketed and residual-carrying scalar and vector root finding for SIM.

`sim-lib-numbers-root` does not collapse every plausible answer into a bare number. Bisection and Brent-Dekker return a sign-changing bracket; safeguarded Newton and secant return a residual-certified estimate. Vector Newton reports SVD-derived rank and every damped step, while bounded Broyden reports exactly when it refreshed its Jacobian. Invalid brackets are rejected before iteration. Analytic, automatic, and finite-difference derivatives remain distinguishable. Non-finite values, discontinuities, flat derivatives, cycling, stagnation, rank loss, and exhausted budgets are separate outcomes. Execution identity and work counts make deterministic replay reviewable. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-numbers-signal

It transforms, combines, estimates, aligns, and safely unmixes sampled patterns with every convention stated.

This library separates a signal into Fourier, cosine, or sine components and puts it back together again. It also convolves, cross-correlates, and performs regularized deconvolution over canonical real tensors. Direct definitions stay beside FFT paths, and automatic convolution exposes the cost comparison that made its choice. Linear full, same, and valid spans cannot be confused with circular geometry; boundary, normalization, and lag-order policies remain typed and reviewable. Overlap-add and overlap-save plans state their retained span, latency, padding, and discarded boundaries. Deconvolution always carries a Tikhonov or truncated spectral guard plus singular-bin and residual evidence. For classical spectral estimation it supplies rectangular, Hann, Hamming, Blackman-family, Kaiser, and caller-defined windows with explicit endpoint and normalization policy. Periodogram, Welch, cross-spectrum/coherence, Slepian multitaper, and uneven-sample Lomb-Scargle reports retain their frequency grid, scaling denominator, degrees of freedom, segment/taper counts, and admitted work ceiling. A result can therefore be reconstructed without guessing whether power was folded, gain-corrected, density-scaled, or variance-normalized. Burg autoregressive fits reject singular or unstable reflection stages by default, can deliberately reduce to the last stable order, and select fixed, AIC, BIC, or final-prediction-error order with every candidate score retained. Maximum-entropy spectra reuse the same bounded frequency-grid evidence, while forward and backward predictions enforce horizon, work, and amplitude ceilings. Complete DFT bins can be evaluated or integrated between sample points under an explicit origin, period, endpoint, wrapping, Nyquist, sign, and normalization contract. Single-bin evaluation, Hilbert analytic signals, phase unwrapping, instantaneous frequency, and attack/release envelopes use those conventions too. Multilevel Haar and Le Gall 5/3 wavelets preserve the chosen periodic, symmetric, or zero boundary policy and retain every odd reconstruction length. Savitzky-Golay filters expose their polynomial fit and always scale derivatives by factorial and physical sample spacing. Structured Toeplitz inputs use shared scaled-pivot linear algebra and return pivot conditioning and residual evidence. Linear, natural-cubic, and monotone-cubic interpolation make duplicate samples and reject, clamp, or linear extrapolation explicit. The transform side handles ordinary real samples and paired complex samples, including awkward prime lengths, with explicit scaling, direction, packing, padding, stride, and output placement. Multidimensional views preserve declared axes and physical strides, while bounded plans transform tensors larger than memory through a caller-selected Table or Dir block store.

#### sim-lib-numbers-special

Evidence-carrying real special functions for the SIM number stack.

Compute error, gamma, beta, and complete elliptic functions while retaining the selected numerical region, iteration count, and an error estimate. Direct complements keep extreme probabilities meaningful instead of subtracting from one. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-numbers-stats

It summarizes streams and infers finite sequences without hiding memory, error, or convergence.

Point it at a set of numbers and it tells you the story they hold: the typical value, how spread out they are, and the shape of their likelihood. Seeded k-means and regularized Gaussian mixtures expose their centroids, assignments, covariance, convergence, repair, restart, work, AIC, and BIC evidence. Mergeable streaming quantiles state their rank-error and memory policy and stay exact for small inputs. Finite Markov and hidden Markov models expose their transition and emission rows, while normalized forward/backward, Viterbi, posterior decoding, and bounded Baum-Welch retain likelihood, convergence, repairs, work, seed, and termination evidence. It also computes fairness measures that flag when outcomes fall unevenly across groups. One public, versioned deterministic sampler now drives clustering, HMM fitting, and every bootstrap policy without hiding replay state or consumed work. Bounded Latin hypercubes and reviewed four-dimensional Sobol nets return sequence, stratum, boundary, duplicate, sampler, and caller-owned untested-region evidence. Standardized moment conventions and one-/two-sample Kolmogorov-Smirnov reports make finite-sample and asymptotic interpretation explicit.

#### sim-lib-numbers-tensor

It gives you grids of numbers, from simple lists to multi-dimensional blocks, as one kind of value.

Lots of real data comes in arrangements: a row of readings, a table of figures, an image made of pixels, a stack of layers. This gives you a single, uniform way to hold any such arrangement of numbers, from a plain list up to a many-dimensioned block, and to build them with simple constructors for vectors, matrices, and beyond. Because the shape is part of the value, everything that works on grids works the same regardless of how many dimensions you use. It is the common container that turns scattered numbers into structured data you can operate on as a whole, and `tensor/cast` makes dtype conversion explicit when storage precision changes.

#### sim-lib-numbers-tensor-bcast

It lets you combine grids of different shapes sensibly, stretching the smaller to match the larger.

Often you want to apply one small thing across a big one: add a single number to every cell, or combine a short row with each row of a table. This handles those combinations by the familiar broadcasting rules, matching up shapes and stretching where it makes sense so the operation just works. It applies math across grids cell by cell, whether both sides are full grids or one is a lone value spread over the whole. The upshot is that you write the natural operation and it figures out how the shapes should line up, sparing you manual reshaping and looping.

#### sim-lib-numbers-tensor-bit

It stores big grids of yes-or-no values tightly packed and combines them with logical operations.

When you have a large grid where every cell is simply on or off, storing each as a full number wastes room. This packs those true-or-false cells together so they take very little space, then lets you combine whole grids with the everyday logical operations: keep where both are on, keep where either is on, keep where they differ. It is built for masks, flags, and membership grids where the answer per cell is binary. If two grids do not have matching shapes, it refuses rather than quietly producing a misaligned result, so mistakes surface instead of hiding.

#### sim-lib-numbers-tensor-cmplxf

It holds grids of complex numbers efficiently, for signal and wave work done in bulk.

Fields like signal processing and physics work with whole arrays of complex numbers, each having a real and an imaginary part. This provides a grid specialized to carry exactly those two-part values compactly and to operate on them as a unit. Instead of scattering the pairs loosely, it keeps them in a tight, ordered arrangement suited to fast bulk work, and it converts cleanly to and from the system's general grid form so it stays fully compatible. If the number of values does not match the declared shape, it refuses rather than guess, so your data stays trustworthy.

#### sim-lib-numbers-tensor-decomp

Bounded, evidence-carrying dense matrix decompositions for SIM tensors.

Factor matrices without surrendering the evidence. QR supports optional column pivoting and numerical-rank reporting; symmetric eigen refuses unapproved asymmetry and returns ordered values with optional vectors. Both preserve their inputs, honor hard work and dimension limits, and certify their results. General real spectra use balanced Hessenberg reduction and bounded paired-shift Schur iteration, including canonical complex conjugate eigenvalues. Stable one-sided Jacobi SVD handles rectangular and rank-deficient matrices without forming normal equations. One explicit cutoff governs rank, two-norm condition, pseudoinverse, least squares, and null spaces. Exhausted factors are either rejected or explicitly. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-numbers-tensor-f32

It gives you compact single-precision grids for data and model math that do not need f64 storage.

Many numeric workloads want the shape discipline of tensors without the memory footprint of double precision. This provides a tensor backend that stores each cell as native `f32`, keeps the same canonical tensor interface as the rest of the stack, and can still round-trip through the uniform representation when a generic runtime component needs to inspect it.

#### sim-lib-numbers-tensor-f64

It gives you fast grids of ordinary decimal numbers, the common case for number-heavy work.

Most grid math, from data analysis to simulation, runs on plain decimal numbers. This provides a grid specialized to hold those decimals in a single tight, contiguous block and to run math across them at speed. Because the values sit together in memory rather than scattered, operations sweep through them quickly. It converts cleanly to and from the system's general grid form, so this fast version and the uniform one use the same interface. If the number of values you supply does not fit the shape you declared, it declines rather than proceed with mismatched data, keeping results sound.

#### sim-lib-numbers-tensor-half

It gives you compact half-precision tensor storage with explicit f32 widening for CPU work.

Model and GPU-oriented data often lives in `f16` or `bf16` buffers. This provides those two storage backends as ordinary SIM tensor descriptors while keeping CPU arithmetic honest: when a host-side helper computes over the compact cells, it widens them to `f32` first and returns an `f32` tensor or value.

#### sim-lib-numbers-tensor-i64

It gives you fast grids of whole numbers that never overflow into wrong answers.

For grids of counts and whole-number data, this gives you a compact, quick specialization that keeps the values in one tight block for speed. Its standout trait is safety: ordinary computer whole numbers can silently wrap around when they get too big, but this watches for that. As long as everything stays in range, it runs on the fast path; the moment a value would overflow, it widens the whole grid into unlimited-size whole numbers so no digit is ever lost. You get the speed of fixed-size integers for the common case and the correctness of unlimited ones exactly when it matters.

#### sim-lib-numbers-tensor-linalg

It does the matrix and vector math behind graphics, data science, and engineering.

This is the toolkit of classic linear-algebra operations that so many fields quietly rely on. You can multiply matrices, take dot and cross products, flip a matrix on its diagonal, find its determinant, compute its inverse, sum its diagonal, and measure the length of a vector. It also gives you quick ways to build common starting grids: an identity, an all-zeros, or an all-ones grid of the size you name. Together these are the moves behind transforming shapes in graphics, solving systems of equations, and reducing data. You get the standard vocabulary of matrix math ready to apply.

#### sim-lib-numbers-tensor-rat64

It gives you grids of exact fractions, so array math avoids rounding entirely.

When you need a whole grid of values to stay exact, decimals will not do; they round. This provides a grid where every cell is a precise fraction, a top number over a bottom number, kept compact for speed. Each cell is automatically reduced to lowest terms with a tidy, consistent sign, so equal fractions look the same and comparisons behave. It converts cleanly to and from the system's general grid form, staying fully compatible with the rest of the stack. If the count of values does not match the shape you declared, it refuses rather than proceed with mismatched data.

### sim-office

#### sim-codec-odf

LibreOffice files can carry local office documents without hiding what falls outside the portable model.

`sim-codec-odf` gives the office family local file boundaries for spreadsheets and slide decks. It creates ordinary ODF packages, reads them back into SIM documents, preserves exact sheet values, and keeps slide structure visible as portable document content.

#### sim-codec-ooxml

Office file packages can move through SIM without hiding what the portable model cannot keep.

`sim-codec-ooxml` gives the office family local file boundaries for spreadsheet and presentation documents. It creates ordinary workbook and slide packages, reads them back into SIM documents, and calls out styling, merged cells, transitions, or media that do not fit the portable local models.

#### sim-lib-deck

presentation content stays portable before it enters a slide file or hosted editor.

`sim-lib-deck` gives the office family a compact presentation model with slide titles, narrative bullets, tables, and external image references. A local deck can be inspected, transformed, archived, or exported through the same document boundary as the rest of the suite.

#### sim-lib-doc-core

the small document spine that office codecs, stores, views, and sites share.

`sim-lib-doc-core` gives every office layer the same basic record: what kind of document this is, which stable id names it, what runtime value carries its body, and which outside file or service record it came from. It also gives callers a shape value for a document kind, so selection and validation can stay open instead of depending on a closed list inside the kernel.

#### sim-lib-doc-ledger

a careful handoff from office evidence to accounting reviews.

This crate lets an office workflow review a bookkeeping entry or year-end statement before it touches the books or leaves the local review surface. A message, SharePoint file, task, or issue can support the entry as a reference, while ledger checks supply exact preview data.

#### sim-lib-doc-markup

article files enter the office document flow through the same markup body.

`sim-lib-doc-markup` lets Markdown, Typst, AsciiDoc, and LaTeX articles cross the office file boundary as ordinary article documents. The shared markup body stays portable, so one imported article can be exported through another supported markup format without leaving the office document contract.

#### sim-lib-doc-site

the office bridge that makes external document places loadable without making them the frontend.

This crate gives office integrations one place to register file services, helper processes, and modeled service doubles as document places. A caller can ask for data or preview a write through the same boundary, while the registered place carries its document kinds and required capabilities.

#### sim-lib-doc-store

a local office document cache that keeps edits tied to the ledger that produced them.

This crate gives office work a durable local place to remember document snapshots and the edit projections that came from committed ledger entries. It is useful for offline viewing, undo previews, and tests that need repeatable document state without calling a hosted service.

#### sim-lib-doc-surface

a suite-facing document surface that turns office records into renderable panes and checked edits.

This crate gives office documents a shared scene for screens, decks, tables, and embedded document panes. It makes document previews visible through the existing view stack and turns user intent into clear edit records that a host can inspect before it commits anything.

#### sim-lib-doc-web

Durable web-capture evidence adapters for SIM office documents.

`sim-lib-doc-web` turns an offline capture into a durable office citation. Every quote remains bound to exact Unicode scalar offsets in one content-addressed representation, while the raw bytes, codec version, policy receipt, source URI, retrieval time, provider claim, and fidelity warnings remain inspectable. The same checked anchor renders as text, Markdown, Lisp, or JSON and is revalidated after restart. Changed bytes, a changed representation id, or a stale selector fail closed instead of producing a plausible-looking citation. The same representation and selector contracts now admit offline public-domain or private editions for. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-gantt

local project schedules that can be checked and reopened without a vendor system.

This crate gives office work a durable Gantt plan model: tasks, dates, dependency links, progress, and a local database for reopening the same plan later. It also identifies the zero-slack tasks that control the schedule, using the shared graph toolkit instead of a private dependency engine.

#### sim-lib-mail

mail and calendar records stay useful without carrying private bodies around.

`sim-lib-mail` gives the office family a compact shape for messages, events, body previews, attendees, and attachment references. A mailbox item can be linked, reviewed, archived, or projected without turning the message body into ambient data.

#### sim-lib-office-pack

It packages a closed ledger year into review-ready office exports without sending anything live.

Annual statements become a coordinated pack: a spreadsheet, a presentation, a mail draft preview, and an archive preview. The package is built from exact ledger statement values, so the numbers in every output stay tied to the closed year.

#### sim-lib-sheet

spreadsheets keep exact local values before any vendor file format enters.

`sim-lib-sheet` gives the office family a small spreadsheet model with sparse cells, exact rational numbers, formulas, and document projection. A local sheet can be inspected and edited as SIM data before Excel, LibreOffice, or service placements appear.

#### sim-site-libreoffice

LibreOffice automation stays optional, permissioned, and outside the runtime process.

`sim-site-libreoffice` gives the office family a helper-process boundary for LibreOffice tasks such as opening a document and exporting a PDF. It keeps UNO automation behind a small command protocol while the ordinary ODF file codec remains the local default.

#### sim-site-msgraph

Microsoft Graph documents can enter SIM through a modeled-first office site.

This crate gives the office family a Microsoft Graph boundary that works with stable recorded answers by default and requires deliberate host permission for live service reads. It keeps the vendor connection outside the kernel while still fitting the shared document site shape.

#### sim-site-sharepoint

SharePoint lists and drive folders become reviewable SIM office records.

This crate turns SharePoint list rows into local sheet documents and drive children into external references that keep their web links and ETags. A host can read the Graph response, inspect the shape, and decide what to do before any write is attempted.

### sim-physics

#### sim-lib-physics-adapter

Domain-neutral conformance contract for physics model adapters.

Feed heterogeneous model results into one audit contract while retaining semantic quantities, explicit boundaries, provenance, influences, and solver certificates. Missing boundaries, evidence lanes, or required lumped ports are refused instead of inferred. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-physics-audit

Independent stored-energy audits with typed residual and uncertainty lanes.

Endpoint stored-energy evaluation and immutable energy-balance records with separate transfer, residual, uncertainty, and evidence lanes. Audits remain independent of the solver that produced the trajectory. Missing energy cannot hide inside one aggregate error number. Uncertainty stays explicit rather than being mistaken for residual. Evidence references make every verdict traceable. This crate consumes physics-core study records and numerical results, then produces audit evidence. It owns neither the model nor the solver. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-physics-core

Immutable boundary and event graph contracts for lumped physical systems.

A solve-independent graph of physical structure where every scalar carries a semantic quantity. Ordered events and explicit boundaries let solvers, audits, and power accounting agree on the same model without sharing implementation policy. Units and physical meaning travel with every scalar. Model identity is stable before any numerical method is chosen. Events and boundaries remain explicit across solvers and audits. This is the foundational data contract for SIM's lumped-physics family. Specialized crates add power, solving, proof, and audit behavior around these immutable records. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-physics-findings

Immutable branch-preserving histories for physics findings.

Turn a surprising sweep result into an immutable, content-identified record. Explanations, confirmations, reclassifications, resolutions, and withdrawals cite their evidence and predecessors, while competing branches remain visible. Swap injected storage backends or rebuild every query view without changing the history's identity. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-physics-influence

Proof-producing no-energy-selection audit for physical studies.

Know why a design choice is independent of energy--not merely that a token says so. Content-identified study graphs preserve energy, work, power, passivity, and balance-residual influence through arithmetic, adapters, branches, joins, loops, and dimension changes. The shared incremental engine supplies the completion proof and exact refusal path; opaque computation fails closed. Only a proven-clean sink can become `SelectionInput`. There is no privileged escape hatch that can relabel a different scientific policy as conforming. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-physics-power

Boundary-relative conjugate ports and event-split signed-work audits.

Immutable conjugate-port descriptions and boundary-relative signed-work audits. Continuous work is split exactly at declared events, retained per port, and kept separate from impulse transfers. Sign conventions are tied to explicit boundaries. Event discontinuities cannot masquerade as numerical spikes. Per-port evidence makes conservation failures diagnosable. This crate adds power and work semantics to physics-core records. Solvers provide trajectories and events; audit and proof crates consume the resulting evidence. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-physics-proof

Orthogonal numerical refinement and certified model verdicts for physical studies.

Orthogonal refinement plans, event-exact output meshes, independent numerical gates, continuation diagnoses, and immutable verdict records. Definite threshold claims require certified intervals; ordinary estimates remain unresolved. A plausible estimate cannot be promoted into a proof. Space, time, event, and solver refinements stay independently visible. Failed certification returns actionable diagnosis instead of false certainty. This crate sits above physical models and numerical solvers. It evaluates their evidence and emits certified or explicitly unresolved verdicts without owning either model construction or execution. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-physics-runtime

Loadable composition of SIM physics surfaces without domain-policy duplication.

Load exactly the scientific layers an application needs through the same SIM library mechanism used by every other domain. The runtime crate publishes discoverable layer-owned Cards while keeping solvers, certification policy, placement, persistence, and codecs in their proper owners. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-physics-study

Immutable physics study plans and placement-transparent sweep evidence.

`sim-lib-physics-study` turns a parameter sweep into immutable reviewable data. It preserves exact boundary cases, explicit untested regions, partition separation, sampler replay evidence, placement identity, partial failures, and provider-aware comparisons. Selection requires the existing proof-backed clean input, while energy audits remain useful after selection without becoming a hidden objective. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

### sim-platform

#### sim-lib-platform

Pure loadable-facing platform manifest API.

A closed thirteen-function platform facade over environment-bound `EvalFabric` sites. Portable SIM expressions bind canonical domain services, inspect public Cards, and request bounded effects without learning which host provides them. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-amazfit

Bounded Amazfit and Zepp OS proxy capsule.

Model a possible consent-bound Amazfit proxy without claiming that the delivered watch shell reaches Android Rust. Versioned frames, reconnect sessions, duplicate suppression, and hard queue and payload limits make the model predictable and fail-closed; physical watch-provider and worn-view roles remain explicitly unsupported until the missing local handoff is implemented and attested offline. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-android

Android AOT platform capsule and thin shell contract.

A thin Android shell hosts the same loadable SIM platform Card and native byte ABI used by desktop capsules, with bounded shared-document references and typed mobile lifecycle inputs. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-audio

Ubuntu native audio and plugin capsule adapters for SIM.

Explicit Ubuntu media bindings turn available native APIs into bounded audio ports and return `Unsupported` for everything the capsule does not provide. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-bootstrap

Bounded bootstrap rind for one content-bound SIM platform capsule.

The uniquely classified bootstrap package. OS5.00 reserves its narrow boundary but deliberately installs no host behavior. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-browser

Capability-honest browser Wasm capsule and byte-frame host membrane.

Run the same capability-honest SIM platform model in windows and workers. The browser capsule offers only detected storage, transport, clipboard, notification, permission, and wake-lock handles while `sim-web` retains every presentation decision. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-construction

Platform capsule realization for construction integration ports.

`sim-platform-construction` supplies bounded Dalux HTTPS and explicitly configured Powerproject desktop automation to portable construction sites. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-core

Pure manifest and package-role contracts for SIM platform capsules.

Parse and validate the closed package-role model and versioned capsule/bundle contracts. Validation uses discovered repository and dependency context, so a manifest cannot grant itself host authority. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-halo

Official-contract bounded Halo proxy capsule.

`sim-platform-halo` connects Brilliant Labs Halo through its official host SDK model while keeping behavior in the companion. Android, iOS, and browser hosts share one bounded codec; apps keep using SIM's ordinary glasses Device/Stream profile and Surface protocol. Deterministic model and emulator fixtures exercise the path without pretending that unregistered physical glasses were tested. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-ios

iOS AOT platform capsule and thin shell contract.

A thin iOS scene shell hosts the same SIM platform Card and native byte ABI as desktop and Android capsules, with explicit security-scoped document lifetime, closed service refusals, and no hidden background worker. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-linux

Bounded Linux mechanics for SIM platform capsules.

Explicit clocks, deterministic entropy, preopened XDG mounts, lifecycle, budgets, and an injected desktop portal behind the platform-capsule boundary. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-macos

macOS platform capsule and deterministic unsigned bundle.

One explicit macOS provider composes filesystem, process, loading, transport, desktop, permission, audio, MIDI, and compute ports behind SIM's stable native ABI. It produces reproducible unsigned development bundles for Intel and Apple Silicon while keeping every Apple framework detail out of portable crates. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-midi

Native MIDI realization for SIM platform capsules.

`sim-platform-midi` realizes ALSA/RtMidi and BlueZ BLE-MIDI endpoints behind the portable music port, with typed denial, loss, backpressure, reconnect, and cleanup. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-model

Fictional platform records for deterministic SIM tests.

Deterministic fictional capsule and bundle records for tests and examples. It does not claim a real provider, physical evidence, or host access. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-sqlite

Attesting SQLite relation capsule for SIM.

Run the same checked relational plans against memory or durable preopened SQLite files without making SQL or native paths part of the application. Schema state is re-introspected and content-attested, schema evolution steps are atomic, attached sources are named and bounded, and provider failures become stable relation errors. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-ubuntu-pc

Ubuntu PC reference platform capsule.

One bounded, physically evidenced membrane for Ubuntu desktop and headless PCs. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration. The capsule's `LocalCheckAdapter` connects exact runtime `CommandSpec` entries to the durable M5 operation lifecycle. It supports trusted `ProcessPort` mechanics and fully confined `BwrapLauncher` execution, while the released checker-facing port exposes no native paths or command construction. Each run binds an owned checkout, explicit inputs, outputs and scratch roots, a sealed environment, time and output limits, descendant cleanup, and an independent postcondition observation. `BwrapLauncher::confinement_status` separately reports whether the exact boot-resolved bubblewrap and limit mechanics are live. That record deliberately sets `purity_qualified` to false. Anonymous roots, namespace isolation, and bounded resources constrain effects; mounted inputs, `/proc`, `/dev`, and host process observations mean they do not prove a native function depends only on declared semantic inputs.

#### sim-platform-ubuntu-rpi

Ubuntu Raspberry Pi platform capsule.

Deploy the same provider-neutral SIM products to a headless Raspberry Pi with an exact, reviewable Card and fail-closed hardware bindings. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-wasi

Least-authority WASI component capsule for SIM.

Run portable components with an import list that says exactly which existing SIM services they may reach. Named Table/Dir preopens and explicit service bindings make the component reproducible, inspectable, and fail-closed. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-web-shell

Native Linux process capsule for the host-neutral SIM web shell.

This capsule is the Linux process rind for the host-neutral `sim-web-shell` library. It realizes socket and DNS transport, explicit mounted-file reads, monotonic time, entropy, and external URL opening. Reversible Surface, Scene, Intent, session, and layout behavior remains replaceable in `sim-web`. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-platform-windows

Windows platform capsule and content-bound package.

A content-bound Windows provider with bounded process trees, explicit preopens, capability-gated desktop/media services, and deterministic packaging. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-table-fs

Turns a folder on disk into a lookup table where each entry is a file and each subfolder is a nested table.

This exposes a host directory as a SIM table: every table key maps to a file, and nested tables map to subdirectories, so a folder tree becomes a structured store you can read and write by key. Access is gated by the kernel's table capabilities and passes through the configured codec. With its format options enabled, recognised extensions -- for example MIDI, music, tone, and tuning files -- round-trip automatically through their domain shapes.

#### sim-viture-ffi

A platform capsule keeps VITURE SDK transport behind a narrow physical device port.

The crate gives SIM one narrow place to find and open the VITURE glasses SDK at runtime. It checks explicit local configuration, ordinary dynamic-library lookup, and Linux USB device hints, then reports a clear unavailable result when no SDK is present. It also gives stream providers a safe physical port. Device sessions can ask for poses and device-control setup without carrying raw handles, linking vendor objects at build time, or spreading unsafe code through normal provider logic.

### sim-run

#### sim-cli-core

Give command libraries and their dispatcher one shared naming agreement without pulling a bootloader into every command library.

A command needs a name that its dispatcher recognizes. This library supplies that agreement as plain data, so independently built commands describe their entry points consistently. Describing a command does not start it, load its implementation, open a connection, or reserve a device. The description stays separate from the runtime that decides whether it can actually be called.

#### sim-lib-hotload

Structured offline sandboxed native library builds for SIM.

Build native SIM extensions without exposing a shell or mutable output path. `sim-lib-hotload` validates a sealed Cargo package, requires offline locked execution under proven sandbox controls, selects the single Cargo-reported `cdylib`, and publishes verified bytes by content identity. Before activation, candidates are re-verified, inspected through the loader membrane, checked against the managed generation and live dependency relation, and exercised with bounded conformance tests in an isolated shadow context. Operate the whole lifecycle without receiving shell or filesystem authority. Five loadable, Card-described functions share one typed record contract across Rust and. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-index

sim-lib-index lets the SIM command answer what exists, where it lives, and which examples prove it.

It turns the public SIM Index into an everyday command surface. A reader can look up features, packages, languages, surfaces, and examples from the installed runtime instead of hunting through generated pages.

#### sim-lib-repl

The interactive prompt where you type a line and SIM answers back.

This is the loadable back-and-forth prompt for SIM. You type one line, the system reads it, works it out, and prints the answer, then waits for your next line. It is the hands-on way to explore, try an idea, and see the result right away without setting up a whole program first. The prompt keeps a clear read-then-answer rhythm and stays out of your way. It does not carry a language surface or number handling of its own; instead it expects your session to already have those brought in, so the very same prompt works over whichever surface you loaded. That keeps it honest and small: it drives the conversation and lets the loaded pieces supply the actual meaning of each line you enter.

#### sim-run

The `sim` program you launch from a terminal to start a SIM session.

This is the small starting program that turns the SIM system on. You run one command, `sim`, and it reads the options you type, then hands control to whatever behavior you asked for. The program itself stays thin on purpose: it bakes in no language surface and no built-in tricks. It simply understands how to bring a library to life and pass your request along. You choose what gets loaded from the outside, so the same starting program serves many jobs. It stays quiet and honest: when you ask for something it cannot find, it tells you plainly instead of guessing. Think of it as the front door to everything else in the system. For semantic inspection, `sim world project`, `diff`, and `why` load the read-only world library through that same door. For a local work plan, status with the four content identities prints one stable line. That line names the outcome, the execution, the conduct, the model choice, the proof catalog, the runner generation, whether the journal was acknowledged, and the detail. A missing identity stops before any line is written. For one later change to an exported record, the world command prints one stable line. An independent change names a portable close, no further convergence, and no further delivery. That line leaves the seal unclaimed. A construction specimen, a warm checkout, or a reboot claim prints a gap line instead.

#### sim-run-core

The part that reads your command line and sets up the SIM session.

This is the reasoning behind the starting program. When you type a command, this piece figures out what you meant: which language surface to speak, which extra libraries you want, and where the payload of your request begins. It keeps your handoff details safe, chooses the right first library to bring in, and then passes your whole request across to that library. It also turns the result back into a simple yes-or-no exit signal your shell can read. If you point it at a file, it loads from there. If you seed a local store ahead of time, it can find pieces without ever reaching out over a wire. Nothing is assumed for you; every source is one you named.

#### sim-run-loaders

The pieces that let SIM pull in source files, packs, and outside plug-ins.

This is the set of loading mechanisms the starting program can switch on when you want to bring behavior in from outside the base build. It handles readable source files, compact library packs, compiled plug-ins built for your machine, and portable bundles that run the same way anywhere. Each path gives the command surface a consistent route from an artifact to registered behavior inside a running session. These loaders stay small and low-level on purpose, so the front door can add just the loading style you need without dragging in the whole system. When a loaded plug-in offers a placement point, this layer records it as an opaque item the rest of the system can pick up.

#### sim-view-tty

The library that draws SIM in your terminal and reads your keystrokes.

This is the terminal face of SIM. It takes a scene the system wants to show and paints it as plain text that fits your terminal, and it turns the keys you press into clear intentions the system can act on. Both directions are steady and predictable, so what you see and what you type behave the same way every run. It offers two settings: a keyboard-only plain view for a simple terminal, and a richer view that also understands pointer input and a wider palette. The terminal is treated as one kind of display among several, not a special built-in mode, so the starting program stays a plain front door while this piece handles everything about showing and reading in text.

### sim-runtime

#### sim-incremental-core

It remembers what a calculation read and names exactly which semantic facts can affect a conclusion.

This crate lets a runtime component register named queries, read other queries from inside a query frame, and record external observations such as missing names, directory listings, policy revisions, or backend epochs. The engine keeps reverse dependency edges, invalidates dependents deterministically, and reuses memoized values when dependency stamps and fingerprints still match. It also owns open semantic projection. A loaded provider receives only a Shape-checked immutable selection of canonical facts. Admission binds the exact provider code and policy through either reviewed native source plus dependencies or a closed deterministic Wasm universe. Semantic digests exclude diagnostic envelopes, while federated owner graphs return exact invalidation and causal paths. Explicit logical path, glob, and ignore rules reject host path aliases. The stage-one closure assay compares D1-D6 predictions with an independently frozen oracle. Each report states its declared-conclusion denominator, exact affected and unaffected sets, explanation paths, semantic journal delta, and declared starts without executing proof or claiming receipt reuse. Failed rows emit a canonical bounded repair set; a third unchanged failure requires an architecture review and maintainer direction before a higher rung can open.

#### sim-lib-binding

It keeps track of what every name in a program stands for, and exactly where that meaning holds.

This library is the part of SIM that remembers which value each name points to as a program runs. It supports names that stay put inside the block that created them, names whose meaning can be swapped for the length of a call and then restored, and names defined together so they can refer to each other. When you read a name, you get the right value for the place you are standing in the code. When a temporary setting ends, the earlier one comes back on its own, so surprises stay rare and behavior stays predictable.

#### sim-lib-class

It gives SIM language-neutral classes with bounded lineage, checked member views, and cache invalidation tied to real descriptor revisions.

This library turns class structure into an explicit runtime organ instead of leaving every guest language to invent its own hierarchy machinery. A descriptor names parents, members, construction policy, and revision evidence. Lineage can follow declared order or bounded C3 linearization, with typed failures for cycles, inconsistent precedence, missing nodes, and exhausted budgets. Derived member views are cached only while every parent and member revision still agrees. Managed ephemeron storage lets the collector reclaim both a class and its cached projection when the final strong root disappears. Subclass questions return evidence that callers can inspect rather than an unexplained boolean.

#### sim-lib-control

It manages how a running program moves -- pausing, resuming, retrying, and recovering when something goes wrong.

This library shapes the flow of work inside SIM. It lets a computation pause and pick up later, hand values back and forth as it goes, explore several possibilities and back out of the ones that fail, and jump straight out of deep nesting when that is the clearest thing to do. It also handles trouble in an orderly way, offering named ways to recover instead of simply stopping. Together these turn awkward control situations -- long-running steps, search, cleanup, and error handling -- into ordinary, describable pieces you can reason about. Every guest raises the same non-recursive `Raised` envelope. It obtains the raised class from the guest's class descriptor, keeps the ordinary guest object as the payload, and records causes, contexts, groups, and suppressed values as stable managed edges through `ManagedException`. The bounded class matcher then selects handlers from descriptor lineage. A new guest composes these three parts instead of declaring another throwable carrier or recursive relation chain.

#### sim-lib-core

It is the shared plumbing every SIM library uses to announce what it offers and get it installed once, cleanly.

This library is the quiet foundation the other libraries stand on. When a library wants to publish the values and behaviors it provides, it describes them as plain data and hands that description here. This crate installs those entries into the shared registry a single time, and doing it again changes nothing, so repeated setup never piles up duplicates or half-finished state. Because every library declares its offerings the same way, the whole collection stays consistent, easy to inspect, and easy to combine without each one reinventing the same bookkeeping.

#### sim-lib-dispatch

It picks the right version of an operation based on the kinds of things you hand it.

This library lets one named operation have many implementations and choose the fitting one automatically. You describe several versions of an operation, each meant for a particular kind of value, and when the operation is called this crate looks at the actual arguments and runs the version that matches best. It also supplies ordered own-property records and bounded receiver-aware data/accessor hooks while leaving inheritance order and precedence to each language profile. The result is that you can add new behavior for new kinds of data without editing the places that already call the operation, keeping code open to growth.

#### sim-lib-exec

It lets a trusted host run a specific outside process with clear permission and tight limits.

Some useful work belongs outside the runtime: a formatter, a compiler, a small command-line helper, or another tool the host already trusts. This crate gives that work a narrow gate. The caller supplies a boot-trusted program reference, whole arguments, an opaque project root, and an empty-by-default sealed environment. The physical capsule resolves native resources; portable callers never receive a host path. For implementation checks, an immutable `CommandSpec` binds the executable or interpreter, unchanged script bytes, cwd, environment, source and writable resources, timeout, output contract, network authority, and cleanup policy into one `CommandId`. A `LocalCheckRequest` names an installed id instead of carrying mutable command text, and `LocalCheckPort` is the portable seam used by packet tooling.

#### sim-lib-function

It separates reusable function shape and capture mechanics from the guest-language policy that executes a function body.

This library describes functions as checked plans and managed instances. A plan records positional, named, optional, rest, and keyword parameters together with capture descriptors, call mode, browse projection, and stable validation errors. Binding keeps argument origins visible and produces one ordered result that dispatch can consume without guessing how inputs arrived. Instances validate captured bindings before retaining them and delegate body behavior through an explicit policy type, so a Java lambda, Python closure, Lisp function, or native adapter can share mechanics without sharing semantics. The resulting callable body enters SIM through the ordinary method dispatch contract.

#### sim-lib-gc-tracing

It reclaims unreachable managed-object cycles with deterministic, explicitly bounded tracing work.

The crate supplies stop-the-world collection policy for `sim-lib-mutation`'s language-neutral managed arena. Marking is iterative rather than Rust-stack recursive, strong edges and ephemerons are handled in distinct phases, and object, edge, mark-stack, and total-work limits are admitted before sweeping begins. A refused collection produces a failure receipt before any destructive mutation. Successful receipts follow allocation order, making collection outcomes suitable for replay comparison and operational diagnosis.

#### sim-lib-incremental

It loads incremental calculation into SIM as a capability-gated runtime organ for expression values.

This crate wraps `sim-incremental-core` with SIM value conversion, runtime registration, Shape descriptors, and public callables. A library can register query functions, invalidate named keys, verify dirty roots, explain dependency edges, snapshot graph state, and read calculation metrics without importing a private calculation loop. The organ keeps the generic engine separate while presenting ordinary SIM expressions at the runtime boundary.

#### sim-lib-lang-cl

It lets you write for SIM in familiar Common Lisp style, with the parentheses and forms Lisp people expect.

This library gives SIM a Common Lisp face. If you are comfortable with the Common Lisp way of writing -- its list forms, its naming habits, its long-standing conventions -- you can express your ideas that way and have them run on SIM. It is a front for reading and writing in that style, not a separate interpreter hiding inside; the actual meaning is carried by SIM's shared expression graph beneath. So you keep the notation you know while everything you write joins the same runtime that every other SIM surface shares.

#### sim-lib-lang-clojure

It lets you write for SIM in Clojure style, using EDN data notation and an immutable, functional feel.

This library gives SIM a Clojure face. You can use the EDN data notation and the functional, data-first habits that Clojure programmers favor -- leaning on values that do not change and on plain data as the main shape of a program. It is a front for reading and writing in that style rather than a separate engine of its own; the meaning of what you write is carried by SIM's shared expression graph underneath. You keep the notation and the mindset you like while your code runs on the same runtime as every other SIM surface.

#### sim-lib-lang-genconf

It generates a steady, repeatable set of test inputs for confirming that language surfaces behave correctly.

This library builds the raw material for checking that SIM's language surfaces do what they should. It walks the space of possible expressions in a fixed, orderly way and produces inputs that the conformance checks then feed through each surface. Because the walk is deterministic, the same inputs come out every time, so a result today can be compared against a result later with confidence that only the system changed, not the test set. It concentrates the tricky job of producing thorough, reproducible examples in one place, keeping the checks themselves simple.

#### sim-lib-lang-islisp

It lets you write for SIM in ISLISP, the small standardized Lisp with a deliberately compact core.

This library gives SIM an ISLISP face. ISLISP is a trim, standardized member of the Lisp family, built around a small and clearly defined core rather than a sprawling set of features. Writing in this profile means working with that compact, dependable vocabulary, which many people value for its clarity and its stable definition. It is a front for reading and writing in that style, not a separate interpreter tucked away; the meaning is carried by SIM's shared expression graph beneath. You get the tidy ISLISP notation while joining the same runtime as every other SIM surface.

#### sim-lib-lang-javascript

It runs bounded ECMAScript over SIM's shared values and organs without smuggling in a browser, Node, or ambient event loop.

The loadable JavaScript profile evaluates lowered `codec/javascript` forms directly. Arrays, iterators, Map, Set, Symbol, descriptors, completions, modules, promises, and an exact UTF-16 string face compose the shared sequence, dispatch, control, namespace, mutation, and collection organs instead of forming a private VM. Promise and module work advances only at an explicit bounded drain-to-empty checkpoint. Hosts may deliberately supply capability-checked module roots and dynamic-source authority; source never acquires filesystem, process, network, timers, DOM, `fetch`, npm, CommonJS, or other host powers by implication. RegExp execution is deliberately narrower than parsing: literals, dot, anchors, simple classes, ASCII shorthand classes, and greedy or lazy `?`, `*`, and `+` use the bounded pattern organ. Flags and advanced ECMAScript pattern constructs fail explicitly rather than being approximated.

#### sim-lib-lang-julia

It lets you write for SIM in Julia style, the notation favored for technical and numerical work.

This library gives SIM a Julia face. Julia's notation is popular with people doing calculation-heavy and scientific work, and this profile lets you express your ideas in that familiar shape and run them on SIM. It is a front for reading and writing in the Julia style, not a separate engine copied inside; the meaning of what you write is carried by SIM's shared expression graph underneath. So you keep the clean, math-friendly look you already know while your code joins the same runtime that every other SIM surface shares, side by side with them.

#### sim-lib-lang-jvm

It executes explicitly supplied JVM classfiles through checked verification, linking, managed objects, and capability-scoped SIM runtime services.

The JVM profile consumes lossless classfile data and prepares it for bounded execution. It owns loader-local class spaces, verifier evidence, fields and arrays, initialization, invocation, exceptions, monitors, numeric instructions, bootstrap linkage, method handles, lambdas, string concatenation, frame pools, and guarded outcome caches. Every entry path carries resource limits and distinguishes admission, verification, linking, and execution failures. Class sources are supplied deliberately; there is no ambient classpath. Java strings retain exact code units, objects live in the shared managed heap, and guest failures use the common raised-value boundary. Browsing and fidelity reports expose what was proved and what the installed profile admits.

#### sim-lib-lang-lua

It lets SIM run Lua-shaped source on the shared runtime with clear boundaries around host effects.

This library gives SIM a Lua face that reads source, evaluates ordinary chunks, and shares the same runtime organs as the other language profiles. Tables, closures, metatables, coroutines, string patterns, package lookup, math, and safe debug reporting all land as common SIM behavior instead of a separate embedded interpreter. Host-facing calls are guarded by capabilities, so scripts stay useful without gaining ambient authority.

#### sim-lib-lang-matrix

It gathers every language surface and checks them all against one shared standard so they agree.

This library is the meeting point where SIM's language surfaces are held to a common bar. It assembles the surfaces together and runs them against a shared set of checks, so you can see at a glance whether each one reads and evaluates inputs the way it is meant to. When the surfaces all pass through the same examples, differences between them stand out plainly and agreement is confirmed rather than assumed. It gives the project one place to answer the question "do all our language fronts still behave consistently."

#### sim-lib-lang-prolog

It lets you write for SIM in Prolog style, stating facts and rules and letting the system find the answers.

This library gives SIM a Prolog face. In the Prolog way of working you do not spell out steps; you state what is true and what follows from what, then ask a question and let the system search for every set of values that fits. This profile brings that declarative style to SIM and connects it to the shared reasoning engine, so your rules and queries run alongside everything else. You get the familiar Prolog feel -- facts, rules, and questions with blanks to fill -- resting on a common foundation instead of a separate tool.

#### sim-lib-lang-python

It runs bounded, agent-authored Python over SIM values without importing CPython or granting ambient host authority.

The profile directly interprets stable `codec/python` lowering and composes shared runtime organs for dispatch, control, namespaces, numbers, managed mutation, and optional tracing collection. Checked classes, C3 method resolution, descriptors, bound methods, exceptions, synchronous context cleanup, generators, structural matching, and cyclic values use those common contracts rather than a private Python VM. Dynamic `eval` and `exec` pass through the canonical diminished read-eval broker. The caller must hold every required capability, provide trusted policy, and choose the smaller authority set visible to decoded code. Imports resolve only through a caller-supplied `Dir` and the shared namespace lifecycle; there is no host path search. `pip`, CPython bytecode, compiler IR, `asyncio`, ambient IO, and host modules such as `os`, `subprocess`, and `socket` are explicit absences.

#### sim-lib-lang-ruby

It lets you write for SIM in an expressive Ruby style, with the readable, block-friendly flavor Ruby is known for.

This library gives SIM a Ruby-flavored face. Ruby is prized for reading almost like plain description and for its comfortable use of blocks, and this profile brings that expressive feel to SIM as a small language surface. You can shape your ideas in that fluent style and have them run on the same runtime as everything else. It is a front for reading and writing in the Ruby manner, not a separate interpreter hidden inside; the meaning is carried by SIM's shared expression graph beneath, so the pleasant notation sits on a common foundation.

#### sim-lib-lang-scheme

It lets you write for SIM in Scheme, the small, clean Lisp dialect of the R7RS-small standard.

This library gives SIM a Scheme face, following the R7RS-small standard. Scheme is admired for being minimal and clear, giving you a small set of well-chosen forms rather than a crowded feature list, and this profile brings that tidy style to SIM. You can write in the familiar Scheme shape and have it run on the shared runtime. It is a front for reading and writing in that style, not a separate interpreter tucked inside; the meaning is carried by SIM's shared expression graph underneath, so the clean notation rests on a common foundation.

#### sim-lib-lang-typed-lazy

It lets you write for SIM in a typed, lazy style where values are checked ahead and computed only when needed.

This library gives SIM a typed, lazily-evaluated face. Here the kinds of your values are checked before the program runs, so many mistakes are caught early as clear messages rather than surprises during a run. And work is put off until its result is actually wanted, which lets you describe long or open-ended computations and still pay only for the parts you use. This profile brings that careful, on-demand style to SIM as a small language surface. It is a front for reading and writing in that manner, with the meaning carried by SIM's shared expression graph beneath.

#### sim-lib-lang-typescript

It lets SIM run faithfully erasable TypeScript through the existing JavaScript evaluator while preserving type notation for inspection.

The loadable profile installs `language/typescript-notation` over `codec/typescript`. Syntax whose erasure requires no checker or emitter becomes the same `javascript/*` graph used by ordinary JavaScript, so values, effects, modules, jobs, and capabilities retain one runtime meaning. Type annotations survive as browse-only, non-enforcing Shape metadata with source provenance. Constructs that need compiler judgment or produce JavaScript--such as checker-dependent assertions, enums, namespaces, parameter properties, decorators, and JSX transforms--remain located gaps and are never guessed into executable behavior.

#### sim-lib-logic

It lets you state facts and rules, then ask questions and get every answer that fits.

This library brings rule-based reasoning to SIM. You record facts and the rules that connect them, then pose a question with blanks in it, and the engine finds the values that make the question true. It works by matching shapes against each other and filling in the blanks consistently, and it can hold extra conditions that the answers must also satisfy. Results arrive as a stream you can take from one at a time, so a question with many answers stays manageable. It turns "what combinations satisfy all of this" into a direct thing you can ask.

#### sim-lib-machine

It gives guest runtimes one bounded instruction-machine skeleton while leaving opcode meaning and language policy to the guest.

This library defines the reusable mechanics of a decoded-instruction machine without baking in a particular bytecode. A guest supplies instruction and value types, logical width rules, frame behavior, handler lookup, and effect policy. The shared driver accounts for work, advances frames, records deterministic receipts, exposes safepoints, and keeps managed roots visible while execution is in flight. Effect-free preparation can be admitted separately from effectful work, so verification and optimization do not silently acquire runtime powers. Typed outcomes distinguish completion, suspension, raised values, budget exhaustion, and policy refusal.

#### sim-lib-mutation

It lets programs change data in place while keeping every change tracked and permitted.

Most of SIM favors values that do not change, but real programs sometimes need a spot they can update. This library provides those spots -- single-value cells, small holders, growable vectors, and lookup tables -- and every write to them passes through one guarded gate. That gate checks permission and records the change, so in-place edits stay auditable instead of happening in the shadows. You get the convenience of mutable state where it genuinely helps, without giving up the ability to see what changed, when, and under whose authority.

#### sim-lib-namespace

It organizes names into separate modules so large programs do not trip over each other.

As a program grows, many parts want to use short, natural names, and those names start to collide. This library keeps them apart. It lets each area of code hold its own set of names, decide which ones to share, and pull in names from elsewhere on clear terms. You can bring in another module's names as they are, rename them to avoid a clash, or deliberately shadow one with your own. Because the rules for importing, exporting, and renaming are explicit, you always know where a given name came from and what it refers to.

#### sim-lib-operation-gate

Domain-neutral capability and exact-approval gate for effectful SIM operations.

A domain-neutral gate and durable handoff for content-identified operations. Callers provide the required capability, exact semantic intent, and approval bound to that request; mismatched, stale, missing, or over-broad authority fails closed before an effect adapter runs. Canonical intent binds the target, intended result, and replay policy while grants, attempts, and bounded writer-fenced leases stay separate. The journal records dispatch before an injected performer runs and retains its raw acknowledgement. Recovery observes the postcondition independently before deciding whether anything may run. `ExactlyOnce` never repeats a durable dispatch. `Idempotent` permits another attempt only after the old lease expires and the observer proves the intended state absent. The result remains `AlreadyTrue`, `Verified`, `Diverged`, or `Uncertain`; acknowledgement loss never becomes assumed failure or success.

#### sim-lib-pattern

It takes data apart by its shape and handles each case, warning you when a case is missed.

This library lets you describe the shapes your data can take and then respond to each one directly. Instead of poking at a value piece by piece, you write out the forms it might have and let the match pull the parts you care about into named pieces for you. You can define your own kinds of structured values with clearly listed variants, and when you handle them the checker tells you if you have left a possibility unaddressed. That gap-catching turns a common class of quiet bugs into a plain, up-front message.

#### sim-lib-sequence

It works with collections of items -- even endless ones -- without copying them over and over.

This library is SIM's toolkit for series of values. It offers sequences that produce their items only as far as you actually read, so you can describe something long or even unending and still take just the first few. It offers collections that share their structure when you make a changed copy, so building a new version stays cheap instead of duplicating everything. And it offers pipelines that describe a chain of steps -- filter, map, combine -- once and apply them efficiently across a run. Together they let you shape and move data smoothly with little waste.

#### sim-lib-standard-core

It is the batteries-included default bundle that makes SIM useful the moment it starts.

This library gathers the everyday behaviors most people expect a working system to already have. It sets up the permissions and claims that say who may do what, provides ways to compare two values and measure how faithfully one form was turned into another, and includes the harness that checks the system is behaving to standard. It brings the reading and construction of values from text, the Lisp surface for writing them, and the support that lets several language profiles share one core. In short, it wires the pieces together into a distribution you can pick up and use.

#### sim-lib-study

Domain-neutral durable study lifecycle over sealed coordinates.

Seal an exact experiment matrix once, resume it after failure, and inject any effect owner through one object-safe executor. Fenced claims, closure revalidation, content-bound replies, explicit retries, and replay-derived projections prevent duplicate samples and accidental reinterpretation. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-world

Ask which supplied facts matter, compare their semantic effect, and receive an exact causal path without granting observation or mutation.

`sim world project`, `sim world diff`, and `sim world why` expose the first read-only world surface through the SIM bootloader. Open providers consume immutable caller-selected facts under a checked Shape, exact code and policy qualification, and bounded output rules. Projection identity excludes diagnostic envelopes while binding every semantic input. Owner-local dependency graphs seal into one closure and produce exact affected conclusions and explanation paths.

### sim-sdk

#### sim-conformance

the runnable checklist that proves SIM actually behaves the way its architecture promises.

This is the executable test suite that holds the whole runtime to its stated contract. Every big claim SIM makes about itself becomes a check you can run: that codecs faithfully round-trip every expression, that classes act as callable functions, that number parsing and promotion can be swapped out, that reading input never quietly runs code unless a host allows it, that named evaluation strategies work, that libraries can be installed and cleanly removed, that a boot receipt replays the same way, and that placement across machines behaves. It exercises the public entry crate exactly as an outside developer would, so the promises are tested through the same door you use.

#### sim-conformance-packs

Run named SIM conformance checks over explicit facts and receive exact, reproducible evidence identities.

`sim-conformance-packs` provides a public catalog of checkers for retirement guards, semantic identity, scoped ownership, architecture boundaries, work packets, durable operation recovery, exact local command effects, artifact facets, qualified semantic projection, predicted-closure sensitivity, disclosure scoping, the read-only world product, measured query latency, and release claims. Every invocation names its checker, scope, subject, input facts, implementation identity, and result. The checkers observe only the facts supplied by the caller, so the same accepted input yields the same passing-result identity on every host. The predicted-closure scope accepts the stage-one D1-D6 measurement only when the independent oracle, explicit denominators, exact affected sets, mutation coverage, no-work rows, and bounded third-epoch repair stop all hold. It records that proof did not run and that no receipt-reuse result was claimed. The catalog also exposes narrow ports for checking packet and facet implementations owned by other crates. Its checker identity binds the actual source and build inputs rather than trusting the package version, and its `operation/local` owner snapshots issue explicit subject-level current or revoked decisions; omitted subjects remain unknown. Unsupported checker names and scopes fail closed with typed errors. The crate performs no process execution, repository mutation, network access, or receipt storage.

#### sim-nest

the single starting point a developer adds to reach every part of the SIM runtime.

This is the one-stop crate you depend on to work with SIM. Instead of hunting down and wiring together the kernel, the codecs, the number domains, the list and table backends, and the behavior libraries one by one, you add this single package and get them all through a tidy set of named modules. It ships the installer that boots a working runtime and the authoring helpers for writing functions, classes, macros, and shapes. You pick how much of the system you want through named feature groups, starting from a small default and widening as your needs grow. It is the front door: the place newcomers begin and the surface everything else hangs behind.

#### sim-projection-admission-protocol

Bind each message between a projection producer and its parent to the admission attempt they share.

The crate defines the messages a parent and child exchange while establishing a projection session. The parent's offer identifies the implementation, the complete set of inputs, the expected capture and the selected policies. The child can report the composition it observes from its loaded factory through a visitor. The protocol carries content identities across the exchange so both sides can compare the offered and observed inputs.

### sim-shape

#### sim-relation-shape

Shape projection and runtime admission for SIM relational records.

Runtime adapters that resolve relational Shape references through Cx, admit typed cells and rows, and expose inspectable record Shapes. Relational declarations remain ordinary data rather than growing a private matcher or registry. Relation values use the same checking and browsing machinery as the rest of SIM. Domain mismatches are reported at the shared Shape boundary. Tools can inspect row contracts without learning provider details. This crate connects pure relation records to sim-shape. It owns projection and admission only; planning, storage, and provider execution remain separate. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-shape

it is the single component that decides whether a piece of data fits a described pattern, and tells you exactly what it found inside.

sim-shape gives SIM one shared way to describe the form a value should take and then check any value against that description. A shape can say "any number", "exactly this word", "a list of these", or a named class, and it can be combined with and, or, and not to build richer descriptions. When a value is checked, the shape does two jobs at once: it reports whether the value matches, and it captures the interesting parts by name so the rest of the system can use them. The same descriptions also compare against each other, so you can tell when one pattern is stricter than another. Because one engine does all this, matching stays consistent everywhere it is used.

### sim-storage

#### sim-artifact-facet

Preserve independent edits while changing only the exact artifact region owned by the caller.

`sim-artifact-facet` gives change tools a shared, deterministic answer to whether a proposal is already true, unchanged, directly applicable, safely mergeable, or conflicting. It binds ownership and region before comparison, keeps base, observed, and intended content in separate roles, and preserves disjoint work under explicit limits. Generated regions remain under their generator's authority.

#### sim-lib-journal

Domain-free atomic content journal contract for SIM.

`sim-lib-journal` gives every SIM domain the same small foundation for immutable objects, fenced writers, atomic batches, verified replay, internally consistent semantic snapshots, and disposable read-only projections. A deterministic memory backend is supplied as a law reference, never as durable production storage. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-relation-cli

Loadable, checked relational command surface for SIM.

`sim-lib-relation-cli` makes sites, schemas, schema evolution steps, checked queries, checked mutations, and mounts discoverable through one loadable command. Every action names admitted artifacts, carries bounds, and requires explicit product authorization before adoption or mutation. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-list-cell

A classic linked-list store that holds items in order so a program can keep and change sequences.

This is the everyday list keeper for SIM. It stores a run of items one after another, each cell pointing to the next, so the order you put things in is the order you get them back. Because cells can be shared, two lists can start from the same tail without copying every item, which keeps memory small when many lists overlap. You can build a list, walk it from front to back, and change what it holds while the program runs. It plugs into SIM as a loadable part, so the runtime picks it up only when a program actually asks for ordered lists.

#### sim-list-lazy

A list that figures out its contents only when you ask, so huge or endless sequences cost little until read.

This backend holds lists that stay unread until someone looks at them. Each step computes its own item and the rest of the list on demand, so a sequence can be enormous, or even without a fixed end, while only the parts you touch are ever worked out. It can also wrap a running source of values, turning a stream into a list you read one item at a time. Work is done as late as possible and no sooner, which saves effort when a program peeks at only the first few results. It loads into SIM as an optional part, present when a program wants deferred sequences.

#### sim-mutual-projection

Two-key copied projections without shared archive authority.

`sim-mutual-projection` lets two people exchange one chosen fact while their private archives remain wholly separate. Each person accepts with an independently held key. The invitation fixes exactly which fields may cross, where they came from, and when access ends, so neither side can silently widen the exchange. The result is a copied view, not a mounted store: no table, directory, query, sibling row, adjacent claim, or key-provider handle crosses the boundary. Refusal and silence reveal nothing. Expiry or revocation removes the payload and retains only the minimum receipt identity and. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-relation-site

Bounded provider-neutral relation effect site for SIM.

Run the same admitted logical plan against any loaded database provider without letting SQL text, provider locators, unbounded results, or raw transaction state escape into application code. Typed bindings, pushed rows, capability checks, kernel effects, redacted receipts, and total rollback live at one durable seam. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-storage-port

Portable host-directory port contracts for SIM storage.

Validated relative components, deterministic directory entries, sanitized errors, cancellation, atomic replacement, and compare-exchange through one HostDirPort. Platform adapters retain native filesystem authority while table and directory policy sees only the bounded contract. Mounted-root escape and special files have explicit refusal categories. Atomic writes and compare-exchange are testable without exposing host paths. Portable storage policy remains independent of operating-system APIs. This crate is the host seam beneath SIM's file-backed table and directory implementations. Platforms implement it; storage libraries consume it. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-table-db

A file-cabinet style store that keeps named values in a tree of folders you reach by path.

This backend arranges named values as a directory tree, the way folders hold files on a computer. Each value has a name, and folders can hold more folders, so you reach a value by walking a path from the top. Reading and writing pass through permission checks, so a program only touches the parts it has been allowed to touch. It behaves both as a table of names and as a browsable tree, which suits settings, records, and anything that reads better when grouped and nested. It joins SIM as a loadable part, added when a program needs path-addressed storage under access control.

#### sim-table-hash

A quick name-to-value lookup store that finds any entry by its key almost instantly.

This is the plain, fast lookup table for SIM. It keeps entries in memory, each under a symbol key, and finds, adds, or removes one by its name without scanning the rest. Because it uses a hash map underneath, the time to reach an entry stays about the same whether the table holds a handful of names or many thousands. It is the sensible default when a program just needs to associate names with values and get them back quickly. It loads into the runtime as an optional part, present whenever straightforward keyed storage is called for.

#### sim-table-http

It lets a trusted host treat direct HTTP resources as table entries under explicit network permission.

This backend points a table at a base HTTP address. A key becomes one resource under that address: reading performs a bounded request, writing sends a bounded update, and the response body passes through the selected SIM codec. The caller must hold network permission before any socket opens, so local programs can name remote resources without receiving network authority by accident.

#### sim-table-lazy

A lookup table whose values are worked out the first time you ask and then remembered.

This table holds names now but puts off producing their values until someone reads them. Each entry carries a small piece of work that runs at most once; the first read computes the value, and every read after that returns the saved result. That means a program can list many entries cheaply and pay only for the ones it actually opens, and never pay twice for the same one. It suits values that are expensive to build or drawn from somewhere slow. It loads into SIM as an optional part, present when a program wants keyed storage with deferred, remembered values.

#### sim-table-mount

It turns several Table and Dir backends into one predictable namespace without weakening each backend's authority checks.

Applications often need one namespace assembled from several storage places: an in-memory control tree, a filesystem project folder, a remote table, and a small local table of overrides. This crate provides that composition point. A caller sees one directory, while each mounted backend still owns its path rules, capabilities, mutation policy, and error behavior. `MountedDir` keeps the normal Table and Dir contract. Longest-prefix routing makes nested mounts predictable, visible mount leaves make inspection clear, and conflicts fail closed instead of silently shadowing data.

#### sim-table-override

A stack of lookup tables where the top layers can cover entries in the ones beneath.

This backend lets you lay one or more tables over a base table and treat the pile as a single table. A lookup checks the layers from top to bottom and returns the first match, so an upper layer shadows whatever a lower one holds under the same name. That makes it easy to keep a shared base untouched while a thin layer on top adds or replaces a few entries just for one setting or one run. Removing the top layer brings the original values back. It loads into SIM as an optional part, present when a program wants layered, overridable storage.

#### sim-table-relation

Relation-backed Table/Dir namespace and keyed read-only relation views for SIM.

`RelationDir` turns a durable D9 node relation into the ordinary Table/Dir surface: atomic mutations, codec-identified bytes, strict path handling, and a CAS-published namespace head. `RelationView` exposes admitted relational results as a deterministic read-only keyed table without weakening relation authority. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-table-sealed

Authenticated encryption decorator for SIM Table and Dir backends.

without replacing the store or teaching the kernel about encryption. `SealedTable` wraps a persistent Table or Dir. Values are authenticated and encrypted before reaching the backend, while logical names become keyed, lane-separated physical names. Purpose-separated keys prevent cross-protocol key reuse. A record copied to another key, lane, generation, or metadata class is rejected. The host retains control of keys, revocation, and secure nonce generation. Finance, private notes, and other lanes can have independent grants. Any conforming backend remains responsible for its own proven persistence and deletion behavior. Corruption and substitution. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

### sim-stream

#### sim-lib-rank

A way to give every item in a well-defined space an exact number, so collections can be ordered and searched.

Rank turns a structured space of possibilities into a line of numbered positions. Given a grammar that describes what a valid item looks like -- a coordinate, a melody, a duration, a whole musical phrase -- it assigns each item a unique ordinal and can turn that ordinal back into the item exactly. This two-way mapping makes any conforming space indexable: you can order candidates, score them, and walk toward the best one by hill-climbing or beam search across neighbors. It ships bounded example spaces, including finite music spaces of pitches, rhythms, and progressions, plus codecs, ordering, and search over them. The mapping is deterministic, so the same space always numbers the same way.

#### sim-lib-stream-audio

The part that turns raw sound samples into observable streams and back again.

Sound in a computer is a long list of numbers, and this crate moves those numbers in and out of SIM's stream shape. It reads a PCM source into a stream of packets and writes a stream back out to a PCM sink, so recorded or generated audio can be watched and handled like any other moving data. Along the way it converts between common sample formats -- whole-number and floating-point -- and between interleaved and channel-separated layouts, checking that every conversion stays in range. The built-in source and sink work fully in memory and produce the same result every run, which makes audio behavior easy to test without a sound card.

#### sim-lib-stream-clock

The part that lines up a stream of data with real time or musical beats.

Streams arrive as a bare sequence of packets, and this crate answers the question of when each one happens. A clock chart maps positions in a stream to moments on a timeline: video frames counted per second, or MIDI ticks paced by a tempo map that can change speed partway through. You give it an instant and it returns the matching index; you give it an index and it returns the instant back, reporting whether the conversion was exact or rounded. All of this math stays in library space, so the runtime keeps carrying plain tick values while the richer clock meaning lives here, ready to align, seek, and compare streams by time or by beat.

#### sim-lib-stream-combinators

The building blocks for reshaping and combining streams of data as they flow.

Once data is moving as a stream, you rarely want it untouched. This crate supplies the stages that transform a stream lazily, only doing work as packets are pulled: reshape each item, drop the ones that do not match, group them into windows, or tap them to watch diagnostics go by. It can join two streams on a shared field, rank items by a numeric field, and project or redact parts of each record so sensitive fields never leak downstream. For live data it adds practical helpers -- resampling audio, a jitter buffer, a latency delay, and a rate gate for bursty events. A recording captures a finished stream so it can be replayed, seeked, and read again exactly.

#### sim-lib-stream-core

The shared shape for a run of changing data, so anything that moves can be watched packet by packet.

A stream in SIM is data that arrives over time -- audio samples, events, diagnostics, model output -- and this crate defines the common container for it. Every stream carries a small header describing what it is and which direction it flows, then delivers its contents as a sequence of packets. Each packet is a self-describing unit you can observe, count, buffer, and read back without guessing its layout. Buffers hold packets under a stated overflow policy, an inspector reports on what passed through, and a cassette captures a whole run so a finished stream can be stored and revisited. It is deliberately small: one honest value surface every other stream part builds on.

#### sim-lib-stream-device

A hardware-free device sample lane, so sensors can be modeled and tested before any real device is attached.

Device work often stalls on access to physical gear. This crate gives each device stream a small shared sample shape with a stable kind tag, a sequence number, and strict round-trip rules. A modeled source produces those samples from a counter, so a glasses, watch, badge, or lab rig can ship tests that never depend on a clock, network, driver, or sensor.

#### sim-lib-stream-prelude

The ready-made bundle that makes SIM's whole streaming toolkit available in one install.

This is the single package that gathers the streaming parts -- core packets, audio adapters, and combinators -- into one library the runtime can load at once. Installing it registers a set of named, permission-gated operations: open a deterministic in-memory MIDI or PCM source or sink, run a source-to-sink pipeline, apply combinator stages to reshape the flow, and browse any live stream as a card you can read. Each stream you open is tracked through a single handle that threads every operation, so opening, pumping, transforming, and inspecting all speak of the same thing. Because access is capability-gated, a host decides exactly which stream powers a given run may use.

#### sim-lib-stream-wrist

Watch and wearable sensor streams that are strict enough for tests without requiring a real wrist device.

A wearable can report heart rate, motion, GPS, battery, connection state, touch, buttons, and other wrist-side signals. This crate puts those signals into one checked stream event shape with a sensor tag, sequence number, confidence score, and payload. Modeled sources produce repeatable samples from an index, so demos and CI can exercise wrist behavior without a watch, driver, clock, random seed, or network.

#### sim-lib-stream-xr

Repeatable glasses sensor streams for XR work without needing a Viture or Halo device on the test bench.

XR glasses need more than a screen feed. A rich pair reports pose, cameras, hands, taps, and microphone chunks; a lighter pair reports motion hints, taps, camera references, and audio chunks. This crate puts those inputs into strict stream samples with stable tags and sequence numbers. Modeled sources produce the same Viture-style and Halo-style samples every run, so adapters, demos, and CI can exercise glasses behavior without a driver, clock, random seed, network, or physical hardware.

#### sim-lib-topology

The part that turns a described network of connected steps into a checked, ready-to-run plan.

A topology is a wiring diagram: boxes that do something, joined by lines that say what feeds what. This crate lets you author that wiring as plain graph data, short text, a diagram, or a packaged file, then checks it and compiles it into a deterministic runtime plan. It confirms that nodes connect sensibly, carries along the capabilities a topology needs, and can hold small tests that state an input and the output expected from it. The compiled plan lists its nodes in a settled order, so the same description always produces the same shape. You can also present a topology as a readable card, making the structure something a person can browse rather than infer.

### sim-stream-host

#### sim-lib-stream-halo

Halo glasses receive compact, timely glance updates while local sensor routes stay private and hardware-independent.

It connects Halo glasses through direct Bluetooth, a browser, or a local phone relay. Motion, taps, buttons, microphone chunks, and deliberate camera captures arrive as the same device-stream records used across SIM, while display updates send only the glyph cells that actually changed.

#### sim-lib-stream-host

It plugs SIM's live streams into the real audio and MIDI gear on your machine and across your network.

This is the layer that connects SIM to the outside world of sound. When SIM needs to send or receive a stream of audio or musical notes, this part opens the connection to a real device, a software instrument, or a peer computer on your network, then keeps the packets flowing without stutters or dropped notes. It knows which devices and ports exist, picks the right place to run each piece of a stream, and reports honestly when a requested connection cannot be made instead of quietly doing something worse. A built-in stand-in device lets everything be tested and replayed without touching real hardware, so results stay repeatable.

#### sim-lib-stream-viture

A local VITURE glasses bridge turns headset pose and display controls into SIM device-stream records.

It gives SIM a focused glasses route for VITURE hardware. The crate advertises a device profile, opens a local provider session, publishes head-pose records with stable sequence numbers, and accepts display and sensor-control packets in the same device session shape used by the rest of the worn stack.

#### sim-lib-stream-wristbridge

A local wrist bridge turns watch exports into SIM worn events without cloud accounts.

The crate gives SIM one watch provider surface for four local routes: Linux BLE, a phone relay, a Zepp companion bridge, and file imports. Each route speaks the same worn-event shape and accepts the same notification, haptic, face, alarm, and privacy commands, so a watch integration can swap transport without changing the rest of the stream host. It also gives test and CI runs a clean hardware-free path. Synthetic imports and scripted link samples produce stable event sequences, while the stub route says plainly that no device is available.

### sim-tooling

#### sim-check-pack

Invoke an exact native SIM conformance pack without serializing the checker owner's authority.

`sim-check-pack` is the narrow code adapter between a boot-selected checker owner and the public conformance-pack implementation. It binds the native call, the sealed subject and input closure, every independently identified support member, both exact build graphs, and bootstrap grade, then returns the SDK's opaque live-owner-qualified result.

#### sim-check-pack-ubuntu-pc

Turn only a platform owner's verified Ubuntu native evidence into the exact conformance-pack input the checker accepts, or refuse atomically and name what is missing.

`sim-check-pack-ubuntu-pc` is the narrow composition between the platform owner's opaque native-acceptance corpus and `sim-check-pack`'s neutral `operation/local` checker adapter. It classifies the roles the platform owner has actually established and derives the canonical evidence, and every support identity, only from contributing acceptance identities, their verified platform bindings, and the exact producer and checker build inputs. It cannot parse a native log, execute a job, issue currentness, or accept a caller-authored fact or support identity.

#### sim-check-pack-xtask

Run a native SIM conformance-pack check as its own isolated command, without pulling checker dependencies into the shared xtask build.

`sim-check-pack-xtask` is the command-line front door to `sim-check-pack`, built as a separate binary so the checker's own dependency graph (the conformance-pack implementations, the kernel it exercises) never has to be resolved or compiled as part of the shared `xtask` tool that every other repository task uses.

#### simdoc

Regenerate and check a repository's generated documentation from a toolchain and dependency closure that is verified byte for byte before it runs.

`simdoc` is the one engine that produces a SIM repository's generated documentation lanes: the repo contract, the crate catalog, the validation matrix, the SIM Index fragment, and the rendered API docs. It runs from its own resolver root, with its own committed lock, so its own build never shares a dependency graph with the repository it documents. Before it runs, it checks its source, its lock, and the exact toolchain against a digest the repository commits, and it refuses to start if any of them differ.

### sim-web

#### sim-lib-intent

it turns a click, drag, or typed edit into a clear request the system can check before anything changes.

Every time you act on a value in the browser -- moving a node, setting a field, wiring two things together -- your gesture becomes a small, readable record of what you wanted. That record says who asked (a person or an agent), when, and against what. The system checks the request before it touches live state, so a bad edit is caught and explained instead of silently going through. The same record works whether the action came from your mouse or from an automated helper. Nothing is guessed from raw pixels; the intent is stated plainly and kept for review.

#### sim-lib-scene

it is the portable picture of what should appear on screen, saved as plain data you can inspect and share.

Before anything is drawn, the workspace builds a Scene: a tidy tree that describes the graph, table, plot, heatmap, or panel to show. A Scene is ordinary SIM data, so it can be saved to a file, compared against yesterday's version, checked for correctness, sent across the network, or read by an agent. Its heatmap contract checks dimensions, finite scalar values, masks, display range, palette, detector label, payload footprint, and advisories before a pixel is painted. It carries those facts without claiming that detail is detector integration or creating scientific evidence; a domain view inherits that evidence from its source value. Only the browser turns a Scene into actual pixels; everything before that point just produces this description. Because the picture is data, you can snapshot it, test it, and diff two versions to see exactly what changed on screen -- all without a running browser in the loop.

#### sim-lib-view

it decides how any value should be shown and edited, and always has a sensible default ready.

A lens is a matched pair: a way to display a value and a way to edit it back. This crate chooses the right lens for whatever you open, using the same matching the runtime already uses elsewhere, so there is no second set of rules to learn. If nothing special fits, a universal default lens still shows the value cleanly, at a depth that suits you -- a light household view, a builder view, or a full systems view. You can stack lenses to look at one value several ways at once. Opening something unfamiliar never leaves you staring at a blank pane.

#### sim-lib-view-agent

it lets you wire up and watch a network of agents on a canvas, live, alongside the agents themselves.

This is the composer where you build a topology by hand: drop nodes, connect their ports, group them, move them around, and delete the pieces you do not need. The same canvas shows a run as it happens, so you can watch messages flow and replay what occurred. The striking part is that an automated agent can edit the very same graph you are looking at, at the same time, because you both act on one shared model. There is no separate copy that drifts out of step. What you draw is the actual system, and what runs is what you drew.

#### sim-lib-view-bridge

it lets people review and change BRIDGE packets in the same form agents use.

Open a BRIDGE packet and see its sender, move, profile, and parts in a surface-friendly review pane. A person can propose a patch, write a review, cast a scored vote, or record a receipt without leaving the packet model. The edit becomes the same collaboration record an agent reads, so there is one shared object instead of one browser copy and one model copy.

#### sim-lib-view-codec

it shows one value written several ways at once and lets you inspect how it matches a shape.

Open a single value and see it rendered side by side in several notations -- a Lisp-style form, JSON, a compact binary, an Algol-like form -- all at the same time. A probe panel checks that a value survives a round trip through each notation and back unchanged, so you can trust that what you read is faithful. A companion shape lens draws the matching tree, shows how parts bind, and, when a match fails, shows you a clear counterexample of what would not fit. The safe construction path is highlighted as the preferred way to rebuild a value, while broader evaluation stays behind a permission gate.

#### sim-lib-view-continuity-phone

Replayable phone interaction surface for SIM continuity turns.

The phone stays useful in silence. Hold-to-talk and optional playback share the same replayable interaction as typing, transcript review, result review, submission, deferral, cancellation, and the always-present stop. Rebuilding the screen from the continuity journal yields the same turn every time. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-view-daw

it brings a full music studio -- timeline, mixer, effects, and synths -- into the browser workspace.

This lens family opens the SIM audio stack as a working studio. You arrange clips on a timeline, ride faders on mixer strips, watch live meters move, chain effect plugins in a rack, and shape sounds on synth panels with knobs and sliders. A modulation grid lets one control drive another, and you can read the signal as a waveform or a frequency spectrum. Every twist of a knob and every clip you move is committed as a checked edit against the real session, so the sound you hear reflects the actual saved arrangement. There is no separate audio model hiding behind the panels.

#### sim-lib-view-device

it turns open surface claims into a clear device envelope, so small screens and wearable edges degrade honestly.

Every surface can say what it can show, sense, emit, and refresh without becoming a hard-coded device family. This crate reads those claims into one shared envelope that ranks the surface by what is actually present. A watch, glasses display, phone relay, or desktop pane can all be compared through the same ladder, while still carrying their own open details.

#### sim-lib-view-doc

it is a writing surface where article structure, equations, figures, source text, and live results stay together.

This lens gives you a proper authoring workspace for technical writing, not a plain text box. A document is built from meaningful blocks -- sections, prose, equations, figures, tables, citations, and blocks that run live inside the page. You navigate by an outline and arrange blocks on a canvas. You can look at the same article two ways at once: the clean formatted reading view and the underlying source, side by side, each a lens on the one document. Because the document is one stored markup value, an embedded live block shows a real computed result right where it belongs in your argument.

#### sim-lib-view-estate

Reversible SurfaceCodec scenes for the SIM estate organ.

One Surface lens makes plan identity, targets, risk, expiry, preview, and verification policy visible, then refuses stale edits before any organ call is issued. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-view-interference

it opens a solved interference field as an honest heatmap you can inspect, edit, and recompute without losing the evidence behind the picture.

A completed Study opens with controls, source and solver summaries, sampling status, a certified heatmap, and a cross-section plot. Change how the existing field is viewed and the surface realizes `interference/project`; change the physical model and it realizes `interference/solve`, then refreshes the Scene from the returned Study. Desktop, phone, and glance surfaces each receive a grid reduced to their advertised budget.

#### sim-lib-view-math

it turns numbers, scalar fields, matrices, and formulas into bounded plots and grids you can see and adjust.

This lens family makes math visual and hands-on. Bounded scalar fields become masked heatmap Scenes with an honest detector label and advisory; the generic view refuses oversized input instead of guessing how a scientific domain should reduce it. Detail means the caller kept its source cells. Detector integration means the owning domain already combined every covered source cell under a declared rule. The math view validates either prepared grid but never turns one into the other or invents evidence for it. Numeric series and functions become plots you can read at a glance. Matrices and tensors open as editable grids, so you can change a slice and see the effect. A symbolic formula shows as a tree you can explore. Sliders and knobs let you sweep a parameter and watch the result move, then snapshot a setting and compare it against another. Throughout, the display reads numbers from SIM's own number kinds, while the runtime value stays the single source of truth -- so what you tweak on screen is the same number the system actually holds.

#### sim-lib-view-search

Offline, evidence-preserving search audit surface for SIM Web.

`sim-lib-view-search` makes the whole evidence chain visible on compact, tablet, and desktop surfaces. A reviewer can expand a result to inspect its rank contributions, provider claims, fetch and robots decisions, immutable raw capture, normalized representation, exact selector, fidelity warnings, policy receipts, optional judge receipt, and office anchor--fully offline. Provider snippets are unmistakably unverified. Only selector-checked captured characters receive quotation styling. Remote strings stay inert until a user asks a policy host to open one. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-view-spatial

Glasses surfaces get the right SIM Scene form for stereo panels, mono HUD cards, and simple mirrored displays.

Different glasses need different shapes of the same information. A stereo pair can hold anchored panels, a mono HUD needs one short card, and display-only lenses should mirror a reduced scene. This crate makes those choices from advertised surface capabilities while keeping the content as ordinary SIM Scene data.

#### sim-lib-view-wasm-frame

it is the local helper that renders a value to a screen picture, folds your gestures into edits, and commits them in place.

This crate is the plain glue that a browser shell leans on to do the everyday view loop against a value held right here in the process. It renders a value into the shared scene picture, gathers raw gestures and folds them into clear edit requests, applies an accepted edit to the value, and reports back the small difference so the screen can update just the part that changed. It shares the same view, edit, and scene rules the rest of the workspace uses, so its behavior lines up with the browser adapters without carrying any separate display logic of its own.

#### sim-lib-view-worktable

Rebuildable projection for reversible expedition products.

Compose an expedition into one quiet surface without turning the surface into an application core. Every visible change is replayable, effects are visibly armed or unavailable, and deleting the view loses no authoritative evidence. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.

#### sim-lib-view-wrist

Round watch glance budgets that reuse the shared device glance path for haptic wrist feedback.

Small watch faces need the same semantic card as every other glance device, but with stricter space and a local haptic response. This crate names those wrist limits directly: a compact round-face budget, a larger round-face budget, and the acknowledgement timing used when the wearer taps. The watch path stays a configuration layer over the shared device glance path, so the same reduced card can feed a glasses HUD, a monochrome fixture, or a wrist display without a second reducer.

#### sim-lib-web-bridge

it is the pipe that carries your edits out and the fresh pictures back, no matter where the runtime actually runs.

The bridge connects the browser workspace to a running system without you caring where that system lives. It can talk to a runtime inside the same browser tab, a server on your own machine, or a server across the network, and it uses one common way of asking rather than a different setup for each. For tests, it can replay a recorded session so results come out the same every time. Both a person at the browser and an automated agent are equal peers on this one channel, so edits and updated screens flow through the same place for everyone.

#### sim-lib-web-layout

it holds the whole arrangement of your workspace -- panes, tabs, and docks -- as data you can save and restore.

Your entire workspace layout is kept as one piece of SIM data: the panes, tabs, splits, docks, floating inspectors, overlays, which resources are open, which lens each one uses, the current mode, and the session it belongs to. Because that arrangement is plain data, you can save it, share it with someone else, keep versions of it, compare two of them, and bring it back exactly as it was. Restoring a session is simply reading the value back in. Rearranging your panes is editing that value, so the shape of your desk is something you own and can move around freely.

#### sim-web-shell

Host-neutral routing and reversible-session library for the SIM WebUI shell.

This library routes the SIM browser workspace after a platform capsule supplies transport, mounted files, model time, entropy, and external open. It bundles the browser assets and exposes the shared cookbook services without owning a native process or socket. In the browser, the shell stays deliberately thin: it paints Scene values and sends Intent values back through the shared reversible surface contract. One host-neutral shell shared by modeled, native, and later browser capsules. Products can inject a fresh transport, codec, resource alias, and diminished authority per opaque browser session. The. The contract keeps inputs, outputs, limits, and refusal cases explicit, so callers can compose the capability without acquiring unrelated host, transport, or product authority. Stable records make the result suitable for tests, inspection, and deterministic integration.
