# ChainLayerReceipt 1.0

[配布ZIPをダウンロード](./ChainLayerReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Check a Python configuration refactor before it changes which layer owns a value or receives a write.** A flattened mapping can match every visible value today and still fail when a shared defaults dictionary changes tomorrow. A change from a local write to a deep write can change another context. This offline CLI replays declared scenarios with real Python `collections.ChainMap`, then finds the smallest *permitted* operation changes that preserve explicitly selected observations.

日本語（配布ZIP内: `README.ja.md`） · Validation and sources（配布ZIP内: `VALIDATION.md`） · [MIT](LICENSE)

## Try it

Python 3.10+ is intended; tested on CPython 3.12.16. Standard library only; no setup, account, network or paid API. Use `py -3` on Windows if needed. Extract the entire ZIP. From its project directory:

```sh
python3 -B chain_layer.py plan examples/01-later-update-after-flatten.json --out receipt.json --export replay
python3 -B chain_layer.py check examples/01-later-update-after-flatten.json receipt.json
python3 -B replay/replay.py replay/recipe.json > actual.json
```

Compare actual.json with replay/trace.json. The replay is independently runnable; it needs neither the planner nor external libraries. The output path and export directory must be new. For another run choose new names.

The first scenario starts with A={x:1}, B={k:2,n:null}, C={k:3,z:4} and X searching A,B,C. The old step copies X; the candidate flattens it. Both read k=2. Next, an external update changes B[k] to 7. Old X sees 7 through layer index 1. The flattened candidate still sees 2 through index 0. The receipt selects one edit (copy instead of flatten) and shows the change in lookup and layer sharing. It does not infer that all uses must retain sharing: the declared observations decide. See the checked-in `walkthrough/` for this outcome. The 34 synthetic examples and their expected status are indexed in `examples/index.json`.

## Contract

A UTF-8 JSON object with exactly these keys:

- `version`: integer 1.
- `steps`: 1–48 entries, each `{"old": {"op": "copy", "dst": "X", "src": "X"}, "choices": [{"op":"flatten","dst":"X","src":"X"},{"op":"copy","dst":"X","src":"X"}]}`. Choices must have 1–5 distinct operations. Choice index 0 is the candidate. The old operation is not automatically permitted.
- `fixtures`: one to four independently initialized named scenarios. Each has exactly `layers`, `bindings`, `batches`, `probes`. See below. Every scenario executes the same selected operations with its own data.
- `views`: 1–60 named observations, with at least one hard target. See below.

Fixture example:

```json
{
  "layers": {"A":[["x",1]],"B":[["k",2],["n",null]],"C":[["k",3],["z",4]]},
  "bindings": {"X":["A","B","C"],"Y":["B","C"],"Z":["C"]},
  "batches": [{"key":"k","value":7,"mapping":[]}],
  "probes": ["k","x","n","missing"]
}
```

The three named layers are separate dictionaries even when equal. The three initial contexts are distinct ChainMaps; their ordered bindings contain one to three names and can repeat the *same* layer. The batches array has exactly one entry per step, with a key, scalar value and ordered mapping of pair arrays for `update`. Every layer/update list has up to 16 unique keys, and the entire fixture (including probes and batch keys) has at most 16 distinct keys. Keys start with an ASCII letter, followed by up to 15 ASCII alphanumeric/underscore/hyphen characters. Fixture and view IDs follow the same rule up to 32 characters. Values are null, integers -10000..10000 (booleans excluded), or printable ASCII strings up to 32 characters. This deliberately excludes arbitrary objects and mutable values. Duplicate JSON object names, invalid fields, oversized JSON (>6,000,000 bytes), nonfinite numbers and unknown operations are rejected.

### Operation object (exactly op/dst/src)

All context operations have dst in X/Y/Z. Unless specified, src is the literal string "none". Raw operations instead have dst in A/B/C.

| op | src | semantics |
|---|---|---|
| write | none | assign batch key/value through ChainMap (head only) |
| deep_write | none | assign in first layer containing key, else head |
| delete | none | remove batch key from head; missing head key records missing |
| deep_delete | none | remove key from first layer containing it; absent records missing |
| pop | none | real ChainMap pop without default; return value or missing |
| popitem | none | real ChainMap popitem; return last inserted head pair or missing |
| clear | none | clear head only |
| setdefault | none | return existing visible value, or insert batch value in head |
| update | none | apply batch mapping in provided order to head |
| raw_write/raw_delete/raw_clear | none | edit named layer directly; raw_delete can be missing |
| alias | X/Y/Z | rebind dst to the same ChainMap instance as src |
| copy | X/Y/Z | rebind dst to src.copy() (new head, share lower layers) |
| flatten | X/Y/Z | rebind dst to ChainMap(dict(src)), one snapshot layer |
| parents | X/Y/Z | rebind dst to src.parents; an empty tail becomes a fresh empty layer |
| child_empty | X/Y/Z | rebind dst to src.new_child() |
| child | A/B/C | replace dst with dst.new_child(named layer), sharing it |
| child_copy | A/B/C | replace dst with dst.new_child(copy of named layer) |
| reverse | none | reverse the current context's maps list in place (its context aliases see it) |
| detach_head | none | replace the current first layer with a shallow dictionary copy in the same context |
| noop | none | no state change |

The tool records a KeyError from a supported missing-key operation as status missing and continues the declared scenario. That is an explicit testing convention, not a claim that a real application automatically catches errors. Deep operations are explicit alternatives to ordinary ChainMap behavior, not methods called on ChainMap. Flatten uses a one-layer ChainMap so the same restricted operation language remains valid; it does not model every property of a plain dictionary (notably type, copy/parents methods). Copy is shallow; only scalar values are supported.

### Observation object and trace

Example: `{"id":"keep","fixture":"Main","stage":2,"metric":"probe","context":"X","key":"k","target":"old"}`. Stage 0 is before any step. Later stages are immediately after that step, and stage must fit the step count. A hard target "old" retains the old observation, "candidate" retains choice-zero behavior, and "soft" is only used as part of the tie-break. IDs must be unique. Each observation has exactly id, fixture, stage, metric, target, and the following additional fields:

| metric | additional fields | observed result |
|---|---|---|
| state | none | complete stage (including result, three contexts, raw layers and alias partitions) |
| result | none | initial, ok (with value when returned) or missing |
| raw | layer | ordered key/value pairs of named raw layer |
| context_aliases | none | partition of X/Y/Z by ChainMap identity |
| layer_aliases | none | partition of named raw layers and every context layer slot by dictionary identity |
| items | context | visible ordered key/value pairs |
| keys | context | visible key iteration order |
| layers | context | ordered per-layer item lists, with hidden keys included |
| probe | context,key | present, value and index of first containing layer, or null route if missing |
| present/value/route | context,key | only the specified probe field |

Context is X/Y/Z, layer A/B/C, and key must be in that fixture's probes. Alias groups list names in deterministic encounter order (raw A/B/C, then X/Y/Z slots at index 0 and up). A route is the **zero-based position**, not an object identity; use layer_aliases for sharing and layers/raw for provenance. A present null and a missing key differ in probe, present and route, but a value-only target treats both as null. Iteration order is governed by later layers' first insertion order and first visible value, not the lookup traversal order. All list results are order-sensitive.

## Search and output

The planner uses actual ChainMap for all candidate observations. It forms the hard targets from the actual old and initial candidate traces, checks the zero-edit vector, then enumerates edits from one site upwards. It fully evaluates each same-edit-count layer before accepting a winner. Ranking is lexicographic: number of edited step sites; number of declared observations (hard or soft) that differ from initial candidate; entire choice-index vector. Edits are step-level changes, not source-line changes or runtime costs. Equal-valued but differently owned layers are detectable only if a suitable view is requested.

`plan --cap N` sets a 1–10,000 evaluation cap (default 10,000); the initial choice vector counts, while old replay does not. `evaluated` counts candidate vectors, and native_profiles_checked also includes old and base per fixture. If the cap interrupts a depth, no tentative repair is exported even when a feasible candidate was seen. The product of choices is informational, not materialized. A cap is not a timeout; large scenarios can be slow. A receipt larger than the JSON byte limit is rejected rather than partially certified.

Exit codes: 0 match/repair; 3 hold_cap/hold_infeasible (no selected recipe); 2 invalid input, I/O, limit, or failed receipt verification. Receipt includes version/runtime, canonical contract hash, original and candidate traces, targets, evaluated counts, and on success selected trace/steps/observations, edits and score. Check recomputes the complete receipt at its recorded cap in the same runtime and rejects changes; this is reproducibility, not cryptographic signing. A valid hold can be checked too.

Export includes replay.py, recipe.json, trace.json and observations.json. Re-run the recipe in a fresh folder; all data are synthetic or caller supplied. Trace includes all raw layer values, including hidden overrides, so do not put secrets into contracts or share the output unintentionally. Work is local only; no environment variables, files, application code or external services are accessed as configuration sources.

## Limits

This is a bounded executable scenario/contract audit, not a Python parser, source transformer, debugger or proof for untested inputs. No arbitrary user-supplied Python, decorators, dict subclasses, custom equality/hash, non-string keys, nested mutable values, threading, arbitrary maps-list edits, union operators, kwargs or exceptions beyond modeled missing keys. Only the operations and named observations above are supported. Native behavior checked on one CPython version; replay/check on another version may differ. Existing built-in ChainMap/DeepChainMap recipes do not search across a declared before/after contract, but this is not a claim of a novel mapping implementation or universal market need. See VALIDATION.md.

Run validation from the extracted directory:
```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
sha256sum -c SHA256SUMS
```
No package installation, network, proprietary data or real configuration inputs are required.
