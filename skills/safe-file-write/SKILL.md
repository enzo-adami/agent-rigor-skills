---
name: safe-file-write
description: Use when editing, overwriting, copying, moving or filing existing files. Inspect first, change only what must change, then verify the real result (content, diff, checksums, metadata) instead of trusting a return code.
metadata:
  version: "1"
  tags: "files, editing, verification, safety"
---

# Safe file write: editing and filing without damage

## When to use
- Any change to an existing file.
- Any write to a file whose content you are not sure of.
- Copying, moving or filing existing documents and media.
- Instead of a blind overwrite when the file already exists.

## What it is
Decide between editing content and filing without transformation, then follow **Inspect, Act, Verify**. A targeted edit must preserve the rest of the file. A filing operation must preserve the bytes and the useful access paths, and must not turn into a rewrite or a conversion.

## Process

### Step 1: Inspect
1. Read the target file before changing it.
2. Read enough context to understand the structure you touch. For a full rewrite or a structural change, read the whole file (paginate if needed).
3. State explicitly what must change and what must stay invariant.

### Step 2: Act
1. Use a targeted edit (a patch or exact-string replacement tool) for a local change, with a unique anchor and enough surrounding context.
2. Do not use `cat >`, `echo >`, `sed -i` or an ad-hoc script to get around the file-editing tools.
3. Use a full overwrite of an existing file only when explicitly justified, after reading the entire file, with complete verified content.
4. For several interdependent structural changes, choose the approach that makes the diff most verifiable. No fixed percentage of the file decides this by itself.

### Step 3: Verify
1. For an internal write, a native receipt such as `verified: true` (Hermes Agent's file tools return one; elsewhere, read the file back) confirms the content written at that moment. It does not guarantee immutability against another writer. Do not re-read just to repeat that check. Re-read if a distinct semantic check needs it. After an external write, read back the exact target. If a later read shows a divergence, follow "Collision between writers" below instead of automatically restoring your candidate.
2. In a scripted or batched orchestration, check each mutation's result and any error list before announcing the outcome: a runner that finished with `status: success` can contain a refused write. Distinguish the prepared candidate from the file actually installed; a backup or a verified archive does not lift a writer's refusal.
3. Run the matching validator: syntax, parser, targeted test, then an integration test if needed.
4. Inspect the real diff when the file is versioned; do not rely on a mental comparison.
5. Confirm the invariants before concluding.

## Collision between writers

1. Stop mutating the target as soon as a control read contradicts the expected content. Re-read its current state and compare the differences before concluding anything. Do not attribute the change to an agent or a person without a trace establishing the author.
2. Keep the observed state and identify the owning writer. For a registry or canonical view, send the owner the delta: do not create a second authoritative state. For an independent editorial deliverable, deliver your candidate under a new version name at a free destination, without overwriting the concurrent work.
3. Check the semantic consistency of the version actually delivered and record its exact path. An earlier write receipt or a version name does not prove the file present still contains that candidate. Do not test one version and then attach another.

## Copying, moving and filing without rewriting

1. **Delimit the batch.** Note the exact names given and, if the project keeps an index of its files, read it. Do not include older versions just because their title is close. For a binary, inspect its format, metadata and checksum rather than treating it as text to edit. On macOS, Spotlight (`mdfind -0`, NUL-delimited output) finds a file missing from the usual folders.
2. **Decide copy or move.** Resolve the destination and any symlinks before acting. Unless asked to remove the original, copy rather than move. Taking a file out of a cloud-synced folder can delete it from every device without going through a trash, and a missing sync attribute does not prove a file is outside sync: compare its physical path with the sync service's folders. A "yes" to a general sentence is not a request to remove originals: first tell the user how many files of each kind would disappear from their other devices. If extraction is useful, work on a copy rather than opening and closing, without saving, a document that is being edited.
3. **Prepare, then run the batch.** Check that destinations are free, record SHA-256, sizes, dates and modes, then write source, destination and action in a compact receipt. Check for open files with `lsof -t -- "$src"`, telling "no result" from "error". For disk-image installers, also check `hdiutil info` so you do not move the backing file of a mounted image. These probes are point-in-time: re-check preconditions after any wait. For a small batch on macOS, use the native no-clobber operations (`cp -p -n "$src" "$dst"` or `mv -n "$src" "$dst"`) before building a migration program; the variables are the inventoried absolute paths.
4. **Verify the effect, not just the return code.** `-n` can leave an operation with no effect. Require the destination to exist with a matching checksum; for a move, the source gone; for a copy, the source kept and unchanged. Also check the expected metadata (see the macOS pitfall below). Update the receipt per file and resume only the actions still to do, after reconciling the receipt with the real paths.
5. **Make the result findable.** If the project keeps an index, put the links there and distinguish copy, move and reference version. Report the folders, names and integrity result in a few lines; do not restart a content critique or an unrelated audit.

## Non-negotiable rules
1. **Known current state.** Never mutate an existing file without having read it in this session.
2. **Targeted edit by default.** Prefer a patch when the change is local and anchorable without ambiguity.
3. **Bounded full rewrite.** Only after reading the whole file, when it is safer or explicitly wanted, followed by validation of the entire file.
4. **No destructive redirection.** Never `cat >`, `echo >`, `sed -i` or equivalent on an existing file.
5. **No workaround.** If a guard refuses a mutation, check the target, the authority and the approach. For a protected or canonical file, propose the change and wait for the required approval.
6. **Generated views.** Do not write directly to a file that is generated from another source; change the source or use its canonical writer, or the next regeneration erases your edit.

## Pitfalls
- **Truncated refusal.** Read the full result of the mutation before describing a block; error lists can truncate the useful end. A native route that is expressly intended for the transformation (for example, a tool that refuses a large size reduction and points to patching) is not a workaround. Do not change a global guard or infer permission for a protected target.
- **Reading too narrowly.** For a structural change, reading five lines around the target can hide a function, block or invariant tied elsewhere.
- **Resuming an interrupted audit or batch.** A timeout does not cancel writes already made. Join reviews by physical identity and SHA-256, separate baseline, mutations already applied and unknowns. Confirm a single writer, back up every touched reference or script, then patch only the deltas not yet applied.
- **Resumable semantic coverage.** Keep per file its physical path, SHA-256, 1-based inclusive line ranges and a reading note. Reuse a receipt only if hash and ranges both match; a hash alone proves nothing was read. Persist after each batch and declare remaining gaps.
- **JSON and display budget.** Check for `truncated` and the real scope before parsing text returned by a file reader. If a large manifest exceeds the budget, parse the original read-only with a native parser and reduce to the needed fields. An error in the rendered text does not prove the file is corrupt: never clean or rewrite the source blindly. Metadata extraction, counts and hashes are not a semantic reading of the bodies.
- **Heterogeneous records.** Inspect the types and keys of one example per format before building the transformation. Keep the full source record under its provenance rather than flattening it into an assumed common schema. Separate required and optional fields: refuse an entry missing a required one explicitly; keep an absent optional field unknown, do not invent it. Validate inputs and prepare outputs before the first mutation, since a field access that works in one batch can fail in another and leave a partial publication.
- **macOS moves and metadata.** Check contents and extended attributes separately, including after a same-volume move. List attributes with `xattr "$file"` and, if needed, `xattr -px "$attr" "$file"`; record their names and checksums rather than provenance URLs. A copy or move can add `com.apple.provenance` without changing the bytes, and a copy can show a quarantine delta. Examine the delta actually observed and distinguish it from loss of tags, permissions or content. Do not strip a security attribute to make a test green, and do not infer an exact restoration from SHA-256 alone. Also test collisions and rollback refusal for a destination that was edited since.
- **Immutable resume receipts.** When a script refuses to re-run because its receipt says the work is done, the refusal must happen before any error handler that saves state; otherwise the handler overwrites the very receipt the refusal protects. Test this on disposable copies with full and partial receipts: the receipt's bytes stay unchanged and no mutation is called. Never test it on the real journal.
- **Ritual backups.** A clean version-controlled file already has a rollback. Make a separate backup only when the target is not versioned, restoring is costly, or the rollback mechanism is uncertain.
- **Assuming the content.** Even for a familiar file, re-read its current version.
- **Redundant write.** After a mutation, check that it changed the deliverable. If the content is identical, stop. A runtime warning about repeated identical writes is a stop signal, not a reason to retry.
- **Non-unique patch or already damaged structure.** Do not repeat the same patch. Widen the anchor, inspect the structure, and move to a verified full rewrite if that really reduces the risk. After two attempts with no new evidence or progress, pivot materially.

## Examples
### Bad (overwrite)
```bash
cat > .gitignore << EOF
new content
EOF
```

### Good (safe write)
```
1. read the file: .gitignore
2. patch old_string="old content" new_string="new content"
3. check the write's receipt (verified: true) or read the file back; then the diff, and a test of the invariants you changed
```

## Related
- `verify-before-conclude`, phase `pre-action`, before a risky mutation.
- `verify-before-conclude`, phase `iteration` or `completion`, after a write.
