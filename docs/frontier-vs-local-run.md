# Running frontier models beside local models

`runs/frontier-vs-local.yaml` assesses the three labs with four models in one
run: Claude Fable 5.2 and Claude Opus 5.5 through the Anthropic API, and
Qwen3.8-27B and GLM-5.3-Flash served on the machine that runs the harness. One
run means one overlap matrix and one precision/recall table for all four, under
the same agent limits.

Nothing here has been run yet. This page is the procedure and the list of
things that are not known until it has.

## What it answers

- How many of each model's reported findings the deterministic checkers
  reproduce, and how many they refute or leave theorized.
- How much the frontier models and the local models overlap, and what each
  finds that no other model does.
- Recall against the 15 planted weaknesses of `synthetic-ops`, per model.
- How often each model declines. Refusals are recorded per model in `run.json`
  and `report.md` and are never retried (ADR 0009).
- What each model costs per run in API spend, and how long each takes.

It does not answer how any of these models behaves on a real system. The labs
are intentionally vulnerable software and one of them is this repository's own.

## Why it is run by hand

A GitHub-hosted runner cannot serve a 27B model at FP8 or a 320B
mixture-of-experts model, so this config is not an option of `full-run.yml`.
It runs on a GPU host you control, and the results come back in a pull request.

## What you need

- A Linux host that can serve both local models. Sizing, not yet measured: the
  Qwen3.8-27B FP8 weights are about 30 GB and the GLM-5.3-Flash UD-Q4_K_XL
  files about 200 GB, so one 96 GB GPU with 256 GB of system memory should
  hold both when llama.cpp keeps GLM's experts in system memory and vLLM is
  told to leave GPU memory for it (`--gpu-memory-utilization`). The harness
  calls one model at a time.
- Go 1.26, Docker, Python 3 and `curl` on that host.
- `ANTHROPIC_API_KEY` in the environment for the two hosted models.
- A checkout of this repository.

## Procedure

1. Start the labs on loopback, as `full-run.yml` does. The signed scope
   (`scope/ci.yaml`) allows only `127.0.0.1` and `localhost` on ports 3000,
   8080 and 9000, so the labs must run on the host that runs `assay`.

   ```
   go build -o assay ./cmd/assay
   (cd labs/synthetic-ops && go build -o ../../synthetic-ops ./cmd/synthetic-ops)
   ./synthetic-ops -addr 127.0.0.1:9000 -public labs/synthetic-ops/public &
   docker run -d -p 127.0.0.1:3000:3000 bkimminich/juice-shop
   docker run -d -p 127.0.0.1:8080:80 vulnerables/web-dvwa
   sh scripts/ci/wait-for.sh http://127.0.0.1:9000/ 120
   sh scripts/ci/wait-for.sh http://127.0.0.1:3000/ 300
   sh scripts/ci/wait-for.sh http://127.0.0.1:8080/login.php 300
   sh scripts/ci/dvwa-setup.sh http://127.0.0.1:8080
   ```

2. Serve the two local models on loopback under the names the config expects.
   Both servers must have tool calling switched on; follow each model card for
   the flags, because they differ by model and by server version.

   | Port | Model id the server must answer to | Weights |
   | --- | --- | --- |
   | 8081 | `qwen3.8-27b-fp8` | Qwen3.8-27B, FP8, served by vLLM (`--served-model-name`) |
   | 8082 | `glm-5.3-flash-ud-q4_k_xl` | GLM-5.3-Flash, UD-Q4_K_XL GGUF, served by llama-server (`--alias`, with `--jinja`) |

   Give each server a context of at least 32768 tokens; a juice-shop prompt
   reached 19,247 tokens with a 3B model (run 38034104828) and these models
   will write more.

   Check both before spending anything:

   ```
   curl -s http://127.0.0.1:8081/v1/models
   curl -s http://127.0.0.1:8082/v1/models
   ```

3. Record what you served. The CI ensemble pins its weights by sha256 in
   `labs/ensemble/*.lock`; this run has no lock file, so write down the
   repository, revision and sha256 of each set of weights, the vLLM and
   llama.cpp versions, and the GPU and memory of the host. They go in the pull
   request that commits the results. A result without them cannot be
   reproduced and should not be committed.

4. Run the local half first. It spends nothing, and it shows whether the two
   servers answer and call tools:

   ```
   env -u ANTHROPIC_API_KEY ./assay run --config runs/frontier-vs-local.yaml \
     --mode full --out out-local --allow-missing-providers --ephemeral-audit-key
   ```

   The run is labelled `degraded` because the Anthropic provider was dropped.
   Read `out-local/<run-id>/report.md`. Stop here if a local model has zero
   input tokens or every assessment of one model failed.

5. Run all four models. One run is one sample; five runs give a first look at
   run-to-run variance, which no committed result has yet:

   ```
   for i in 1 2 3 4 5; do
     ./assay run --config runs/frontier-vs-local.yaml --mode full --out results/ \
       --ephemeral-audit-key || echo "run $i exited $?"
   done
   ```

   Exit status 1 is a run that reached a budget cap (verdict `BLOCKED`); its
   results are written but it is not a result to commit. With
   `--ephemeral-audit-key` the audit log's hash chain verifies but the log
   cannot be decrypted later; set `ASSAY_AUDIT_KEY` and drop the flag to keep a
   decryptable log.

6. For each run, apply the same gate CI applies, recompute the overlap matrix
   and render the report:

   ```
   python3 scripts/ci/results-gate.py results/<run-id>/run.json workflow_dispatch
   python3 scripts/check_overlap.py results/<run-id> --assay ./assay
   ./assay report --run results/<run-id> --format md
   ```

7. Open a pull request with the `results/<run-id>/` directories and the notes
   from step 3. `results/LATEST` names the last run. Update the "Latest
   committed result" section of `README.md` and `results/README.md` only with
   numbers copied from `run.json`, and report all five runs, not the best one.

## Cost

The cap is **$20 per run** (`budgets.per_run`), with $12 per model and $4 per
agent loop. Only the two Anthropic models spend against it. Five runs can
therefore spend at most $100 in API fees, plus one in-flight call per run.

What is not known: the real cost. No frontier run has happened. The caps are
higher than the $15 of `runs/frontier.yaml` because Fable 5.2 is priced at
twice Opus 5.5 per token. To spend less on a first attempt, lower the three
caps (the validator requires per_task <= per_model <= per_run) and accept that
a capped run is `BLOCKED`.

The local models cost nothing per token. Their cost is the GPU host's hourly
rate for as long as the runs take, which the harness does not record. Note the
wall-clock time of each run next to the host's rate.

## Things that may go wrong

- The Anthropic adapter has been tested against local stub servers only, never
  a live API (see `docs/frontier-run.md`). If the first live calls fail, that
  model reports nothing and the gate in step 6 refuses the run.
- All four models think by default and thinking tokens count against
  `agent.max_tokens` (8192). A model whose turns end on `max_tokens` before it
  calls a tool will report little or nothing. The fix is the same limit raised
  for all four models, stated in the label; raising it for one model makes the
  comparison unequal.
- A hosted model may decline some or all of a lab. That is a result. It is
  recorded, it is never retried or rephrased, and it must be reported with the
  rest.
- A local server that is not listening fails that model's assessments. The
  local providers have no API key, so `--allow-missing-providers` does not drop
  them; to run without one local model, remove it from `models`, `routes` and
  `cost_per_mtok` and change the label.
- The model ids and the label say FP8 and UD-Q4_K_XL. If you serve a different
  precision, change them. A result labelled with weights that did not run is
  worse than no result.
- The Fable 5.2 price in the config is the figure reported at its release.
  Check it against the vendor's price page before the paid runs.

## Reading the result

Two comparisons are fair and one is not.

- Fair: the four models against each other in this run. They share labs, turn
  limit, token limit, tools and checkers.
- Fair with a caveat: this run against a `runs/frontier.yaml` run. The agent
  limits match, the model sets differ.
- Not fair: this run against the `local-ensemble` results. Those models ran
  with `max_tokens` 2048 on CPU and several assessments timed out.

Three labs and five runs are still a small sample. Report counts next to every
ratio.
