# Three.js reconstruction from prompt images

Each prompt image is drafted and rewritten by the newest supported models through the competition witness, within the
cost limit. The renders are compared with the image every round, and the final module is tilted to the photo's
elevation. When the photo shows a low object from above, the chosen module is pitched toward the camera before it is
handed back (renders only, no model calls; `miner404/tilt.py`).

Entry point: `main.py` -> `async generate(image, seed, witness) -> str | None`. The plan is in `miner404/versions.py`.

## What runs for one image

- The photo's visible text is read once by gpt-6.2-sol (a second, independent read when anything is legible; only
  items both reads agree on are kept) and passed to every call that writes a module.
- One draft by gpt-6.2-sol at high effort, then up to 17 rounds and two tail rounds. Rounds 1-11 rewrite the whole
  module (gpt-6.2-sol at xhigh, round 6 at max, rounds 2, 5 and 7 planned on gpt-6-astra at high, which the planner
  below 5 million credits usually moves to gpt-6.2-sol at xhigh); rounds 12-17 and the tail rounds are SEARCH/REPLACE
  edits by gpt-6.2-sol. Every round keeps its rewrite only if a check by gpt-6.2-sol on two front views (one in rounds
  14 on) does not judge it worse. Round 1 works on colours and materials, round 2 on pose, silhouette and proportions;
  rounds 6 on start by adding or sharpening the small visible details the model leaves out.
- At round 12, one SEARCH/REPLACE edit by gpt-6.2-astra at high effort goes out in place of the planned round when it
  and its check fit at their exact price 5,000 credits below the limit; it is checked like every round. When the
  planner ends the rounds earlier (from round 9 on, the round it keeps last or the first one it drops with nothing
  planned after it), that round is the gpt-6.2-astra edit instead, on the same terms.
- Before each gpt-6.2-astra edit, gpt-6.2-sol at high gets the photo and four views of the current module and lists up
  to six part-size edits, as in rounds 7 and 8; it is admitted with the edit on the same exact-price line.
- After the gpt-6.2-astra edit, up to three more gpt-6.2-astra edits of the kept module follow while each and its check
  fit at their exact price 5,000 credits below the limit; no other round runs after it.
- Every rewrite and edit shows the writer the current module from the judge's four front cameras, each close-up next
  to the photo cropped to the object at the same size, so the two can be compared part by part.
- Rounds 7 and 8 start with a review: gpt-6.2-sol at high gets the photo and four views of the current module and
  lists up to six part-size edits (part, what it is now, what it should be, with a rough ratio). The rewrite of that
  round is asked to apply the first two edits it can confirm in the photo. The review is sent only when the budget
  still leaves room for the rewrite and its check.
- Below 5 million credits a planner lowers and drops the later rounds first so that every call fits the per-prompt
  limit at its full output cap (`miner404/budget.py` describes the order).
- Before the first render a module gets mechanical fixes of code the renderer would reject (`miner404/codefix.py`).
- The module that ships must not scale the whole object differently along different axes (`miner404/stretch.py`):
  such a module gets up to two rewrites that build the proportions into the parts, else an earlier module ships.
- A module whose texture loops are estimated to be too slow for the validator gets one edit that makes them lighter;
  a module whose rebuilt geometry is estimated to be too slow is replaced by an earlier, lighter one
  (`miner404/texcost.py`, `miner404/geocost.py`). When an end render still hits the validator's time limit, an earlier
  module ships.
- Only when the photo shows a long thin object slanting across it, rounds 3 and 5 tell the writer what to fix first:
  where each key part sits, then its size, and what not to break (`PLAYBOOK` in `miner404/prompts.py`). That guide and its numbers (how far a part may be off before it is a clear
  loss) come as published with the code credited below, whose text says they were measured on renders like the judge's.

## The tilt

The tilt is the last step (`miner404/tilt.py`). When the photo shows the object from above and the module is low (no
taller than 0.65 of its width or depth), the whole module is turned about the X axis toward the height the photo was
taken from, by 8, 15 or 22 degrees. The height comes from comparing the outline of the photo with renders of the module
at five elevations. Tilting changes only the pose in the unit cube: the shape, parts and materials stay the same, and the
module is centered and scaled uniformly afterwards. The judge looks at the model from fixed cameras, and the tilt brings
those views closer to the photo. The main fit (step 3 in `tilt.py`) follows the rule of our earlier submissions, whose
numbers we chose by verdicts of a local copy of the round judge on pictures of past rounds; KerfLine rewrote it and added
the other steps.

When that tilt keeps the module level, a low and wide object (less than half as high as it is wide, and not long and
thin) is turned 22 degrees toward the cameras instead, unless the module already pitches the whole object itself
(`miner404/selfpitch.py` reads that from the module text). One probe render decides it.

## Failed calls

Each choice below follows only the recorded outcome of a call, never a clock, so a replay of the recorded calls takes
the same path. A failed call counts neither toward the credits nor toward the calls of the image.

- Every call that is not on gpt-6.1-sol, and every call at max effort, has a spare: the same request on gpt-6.1-sol
  (at xhigh instead of max). When the witness records such a call as failed (a provider error, an unusable reply, or a
  capture that failed), the spare is sent in its place. A failed capture of such a call is first sent once more (at
  most once per image) before its spare. A gpt-6.1-sol call without a spare that meets an overload or a failed capture
  is sent again after waits of 5, 15, 30 and 60 seconds.
- A check or a text read on gpt-6.2-sol that fails with an overload, an HTTP 5xx error or a failed capture is sent
  again after waits of 5, 15, 30 and 60 seconds. When it is still recorded as failed, its spare decides, gpt-6.2-sol is
  taken as refused for this image, and every later call goes to gpt-6.1-sol instead (same effort, same request
  otherwise); gpt-6-astra and gpt-6.2-astra calls stay as they are.
- A failed spare leaves that round's module as it is and the chain goes on.

## Budget

`miner404/pricing.json` is the published price table, 3,000,000 credits and 60 calls per image. Every call is sent only
if its worst case at its full output cap, with what the image has spent and holds for calls in flight, stays under 99%
of the limit, and under 94% at what the budget holds for it; the gpt-6.2-astra edits and their checks are admitted at
their exact price 5,000 credits below the limit.

## Live run

```sh
uv venv --python 3.13 .venv-live
uv pip install --python .venv-live/bin/python -r requirements.txt
git clone --branch miner-runtime-v0.1.5 --depth 1 https://github.com/404-Repo/404-gen-subnet.git ../404-sdk
```

Create `witness.json` next to `main.py`, with `witness_url` set to `https://witness.subnet404.xyz` and
`proof_parameters` set to the absolute path of `404-sdk/witness-server/verifier/params`. Then:

```sh
.venv-live/bin/python main.py --prompts prompts.txt --seed PUBLISHED_SEED --wallet-name NAME --wallet-hotkey HOTKEY
```

## Credits

The pipeline is the public round-11 submission [every523Thing/sorrel27](https://github.com/every523Thing/sorrel27) at
2a21851, taken as published: the low-object tilt, `miner404/geocost.py`, `miner404/selfpitch.py`, the guide kept to
slanting long objects, the budget lines and the gpt-6.2-astra edit of round 12 are its work. It builds on the public
round-10 submission [TiltGilt/KerfLine](https://github.com/TiltGilt/KerfLine) at 1efd3c1, part of the every523Thing
family of public submissions (the whole-object stretch check in `miner404/stretch.py` is the same file as
every523Thing/bracken21 in round 9). Our changes are the spare calls and the switch to gpt-6.1-sol above, the review in
rounds 7 and 8, the review before each gpt-6.2-astra edit, the side-by-side close-ups, round 2 working on shape, the second text read at high effort below 5
million credits, the gpt-6.2-astra edit when the rounds end before round 12 and the gpt-6.2-astra edits after it. The side-by-side close-ups and the shape focus of
round 2 follow the public round-11 submission
[bottleneck-earbud/avocet-holm-wick](https://github.com/bottleneck-earbud/avocet-holm-wick) at 055c285.

That code in turn grew out of our own earlier public submissions (for example bujhmml/forge3d-r8sa-1 in round 8),
which were a fork of TiltGilt/VertexLoom at 2385ec1, itself built on taohunter251/lark-ridge, SmoothTight/newvictor,
Rabbit692/sedge-hollow and research-somthing-t/lumen-kit, with the step plan, step gate, stretch fix and
`miner404/powfix.py` following the public round-7 submission Olauge-Secret/whimbrel-carr-dub at a64d02a.

The spare calls and the switch to gpt-6.1-sol follow our own round-10 and round-11 submissions.

`miner404/patch.py` and the SEARCH/REPLACE edit format come from kaito0311/3d-gen-sub (MIT License, see `NOTICE.md`).
