# thanatos-samples: #761 remediation

Decision: Prepare successors, no seal. Repository: `EtharaLabs/thanatos-samples`, confirmed by `gh repo view`. Fresh clone commit on 2026-11-22: `7eedcff96bcdc09222e1e3d6d7c9478f44c16147`.

## Current count versus filed count

https://github.com/EtharaLabs/thanatos-samples/issues/1 separately notified 1 finding at the same commit. It has no comments. The current detector reports 1 finding across all 3 current instruction files. Trinity #761's third update of 2026-11-19 was read; its historical figures were not substituted for this scan.

## Finding and action

| Path | Line | Class and matched text | Sealed or unsealed | Evidence | Action | Rewritten sentence |
| --- | --- | --- | --- | --- | --- | --- |
| `7035333c-d9a3-530d-89f4-4ff9e95e6f36/instruction.md` | 131 | STMT_EVAL_FRAMING / grading-heading: `## Scoring` | SEALED conservatively | Placed sample; README line 39 reports no verdict and line 61 says unregistered/unsealed; full bundle has no seal, signature or provenance file. The relevant parent queue stream does not name this UUID, and the audit tree has no matching verdict. This is insufficient to establish that it was never sealed; brief step 3 requires SEALED treatment when uncertain. | Full preparation copy; rewrite disclosure section as obligations | `## Completion requirements`, followed by the public requirements below |

Replacement prose:

> Every native assertion in each of the 22 feature groups must pass. Partial completion of a group does not satisfy it. Repository tests remain available for development; do not modify tests to make the implementation appear complete.

> Implement the migration to 2.2.0; do not leave the dependency at 1.4.1 or provide an empty implementation. Keep required dependencies available, preserve the supported layouts and interfaces, and maintain verifier compilation compatibility. Report infrastructure failures that prevent verification.

The complete original section disclosed immutable fixtures, 22 equally weighted groups, `passed groups / 22`, zero for an absent migration and null scores for infrastructure failures. Those measurement details were removed. The 22-group obligation, every native assertion, development tests, prohibition on changing tests to manufacture success, real 1.4.1-to-2.2.0 migration and executable dependency/interface requirements remain public obligations. Every earlier task fact, including protocol versions, .NET target, package-cache path, signatures, concurrency, isolation, roots, feedback and scope exclusions, is byte-identical.

## Seal evidence and limits

The `thanatos-seed` tree has a Harbor receipt for the UUID under `runs/forge-praffulomg-20261008t121707z-6745ad/harbor/`. The matching `queue/forge-praffulomg-20261008t121707z-6745ad.jsonl` was read: 93 records, zero for this UUID. Other queue streams were not exhaustively read. The current `thanatos-audit` tree has no corresponding verdict path. These facts support uncertainty, not a verified claim that the sample is unsealed. No original bundle bytes were edited.

Read the governing seal, queue and identity implementation in `tools/flow/seal.py`, `tools/flow/queue.py` and `tools/bundle_identity.py` under `/Users/sarvex/Knowledge/worktrees/749-provenance`. Canonical identity binds the resident and any relocated parent-private material; a Harbor receipt is not a Trinity seal or retained verdict.

## Preparation and verification

Full preparation copy: `/var/folders/pb/ls3p5xx538n5cbwrhxj9xj340000gn/T/opencode/761/thanatos-samples-successors/7035333c-d9a3-530d-89f4-4ff9e95e6f36/`.

The directory is named for its source bundle and is not a minted successor. All 369 files were retrieved and copied. Verification passed: file inventory matches the source Git tree, source and copy file sets and modes match, and only `instruction.md` differs. `git diff --no-index` confirms changes only in the final disclosure section. Successor detector result: 0 STMT_EVAL_FRAMING findings.

Used `tools.surface_awareness.instruction_issues` and its current class scanner from the required read-only checkout, with Python bytecode writes disabled. No instruction was unreadable. An initial bundle restore timed out; a single bulk fetch of the bundle's blob IDs followed by targeted restore completed successfully. Unrelated bundle payloads may remain partially checked out, but every current instruction and the entire affected bundle were retrieved. No runtime replay, seal or CRUCIBLE audit ran. Historical trajectories in the full copy remain historical material, not new evidence for the rewritten instruction.

## Operator command list, not executed

Work in the owning `EtharaLabs/thanatos` parent under the operator entitled to rework the predecessor. Establish the current audit outcome and retained-verdict prerequisite:

```text
/audit 7035333c-d9a3-530d-89f4-4ff9e95e6f36 --mode hi
```

After a retained verdict is available through the lawful FORGE view, start the ordinary scoped successor route:

```text
/author 7035333c-d9a3-530d-89f4-4ff9e95e6f36 --mode hi --slots 1
```

Supply the prepared instruction during approved build. The run owns retirement, lineage, draft creation, restored private material, minting, current format requirements and verification. Do not overwrite the resident sample. If verified parent history proves this legacy resident unsealed and task-scoped admission fails, obtain lawful admission instead of fabricating a retained verdict. Never use `--supersede` for this remedy.

After mint and all verification and approvals, obtain the actual FORGE run ID and newly minted UUID from the run's brief and mint output. Neither was created by this preparation. At the authorized seal step:

```bash
read -r FORGE_RUN_ID
read -r SUCCESSOR_UUID
test -n "$FORGE_RUN_ID" && test -n "$SUCCESSOR_UUID" || exit 1
uv run --project ./trinity --no-dev ./trinity/tools/pipeline.py seal ./ "$SUCCESSOR_UUID" --run-id "$FORGE_RUN_ID"
printf '/audit %s --mode hi\n' "$SUCCESSOR_UUID"
```

Invoke the printed `/audit` door in a separate CRUCIBLE session. This is the retained-successor route in `forge/author-loop.md` items 20-23 and `forge/phase-release.md` item 5a, with minting under `forge/phase-build.md` item 2. The STMT_EVAL_FRAMING remedy in `tools/refusal_guide.py` requires this route, and `tools/flow/cli.py:263-266` defines the seal arguments.

## Outstanding work

Pushes and commits: none. No bytes sealed or signed; no instrument run; no issue comments or closures. The current finding is removed in the prepared copy only and remains in the remote repository. Parent admission and verified seal history, retained verdict, lawful lineage and mint, any required format updates, remaining authoring gates, seal and CRUCIBLE audit remain for the operator. A static zero is not judged review or release certification.
