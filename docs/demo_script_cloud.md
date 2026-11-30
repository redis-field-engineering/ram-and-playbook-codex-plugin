# Real Reaction demo on Redis Cloud: the fast path with the `iris` CLI

This script covers the same setup as README Parts 2 and 3. The console is used
once, to create a Redis Cloud API key pair. The `iris` CLI (redis-iris 1.3.0)
does everything else: the store, the memory type with its nine fields, the
extractor, the Playbook, the keys, publishing the Skill, the settings file and
every check. `setup_demo.py --yes` then loads the documents and installs the
plugin.

| Step | README (console) | This script |
|---|---|---|
| Keys for setup | none | step 1: one API key pair, in **Access Management → API Keys** |
| Store, memory type (9 fields), extractor | Steps 3–5, about 40 clicks and pastes | step 3: three `iris agent-memory` commands |
| Playbook, read-only key, publish key | Steps 7.2–7.4 and 8, including "Customize in the full page" | step 4: two `iris agent-playbooks` commands |
| Package, upload, intents, filter JSON, publish | Step 7, about a dozen clicks | step 5: `iris agent-playbooks skills push --publish all` |
| Type seven values into setup prompts | Step 9 | the CLI writes `editor.env`; `setup_demo.py --yes` reads it |
| Check it worked | open the service, Registry and Memory Inspector tabs | steps 6–7: `service check`, `skills versions`, `discover` |

**One terminal, T1**, plus the console in a browser for step 1. Each block is
one command. Run it, read the output, then run the next. The same steps, for a
coding agent, are in `.agents/skills/set-up-demo`.

[console-to-cli.md](console-to-cli.md) has the full list of console clicks and
their commands.

## 0. Start from nothing

**T1.** Clone the project:

```sh
cd ~ && git clone https://github.com/redis-field-engineering/ram-and-playbook-codex-plugin.git
```

```sh
cd ~/ram-and-playbook-codex-plugin
```

Clear any `IRIS_*` variable this shell may already have, because a leftover
value silently overrides the files below:

```sh
unset -m 'IRIS_*'
```

```sh
env | grep -c '^IRIS_'        # 0
```

Create the project's private Python environment. It includes the `iris` CLI:

```sh
python3 -m venv .venv
```

```sh
.venv/bin/python -m pip install -q -r plugins/redis-shared-memory-editor/server/requirements.txt
```

```sh
.venv/bin/iris --version      # 1.3.0 or later
```

```sh
.venv/bin/python scripts/validate_context_pipeline.py
```

## 1. Create the API key pair (console)

**T1.** Make the settings folder and the key file, with empty values:

```sh
mkdir -p ~/.config/redis-shared-memory && chmod 700 ~/.config/redis-shared-memory
```

```sh
(umask 077; printf 'IRIS_CONFIG=%s/iris.toml\nREDIS_CLOUD_API_KEY=\nREDIS_CLOUD_API_SECRET=\n' "$PWD" > ~/.config/redis-shared-memory/cloud.env)
```

**Browser.** In the [Redis Cloud console](https://cloud.redis.io/), open
**Access Management → API Keys**:

1. If the tab shows **Enable API**, select it.
2. Copy the **API account key** into `REDIS_CLOUD_API_KEY` in
   `~/.config/redis-shared-memory/cloud.env`.
3. Under **User keys**, select **Add**, name it `real-reaction-setup`, pick a
   user whose role can create Iris services, and copy the key into
   `REDIS_CLOUD_API_SECRET`. It is shown only once.

**T1.** Check that both keys are there without printing them:

```sh
grep -cE '^REDIS_CLOUD_API_(KEY|SECRET)=[^[:space:]]{8,}$' ~/.config/redis-shared-memory/cloud.env     # 2
```

Load the pair into this shell. It stays out of the plugin's settings:

```sh
set -a; . ~/.config/redis-shared-memory/cloud.env; set +a
```

```sh
.venv/bin/iris agent-memory service list
```

## 2. Pick the database

```sh
.venv/bin/iris agent-memory databases list
```

Use the first database that can hold the services:

```sh
export DB=$(.venv/bin/iris --json agent-memory databases list | python3 -c 'import json, sys; print(next(d["databaseId"] for d in json.load(sys.stdin)["items"] if d.get("eligible") and d.get("ready")))')
```

```sh
echo "$DB"
```

## 3. Agent Memory: store, memory type, extractor

Create the store and its read/write agent key. The CLI writes the URL, store
ID and key into `editor.env` without printing the key:

```sh
.venv/bin/iris agent-memory service create --name real-reaction-demo --database-id "$DB" --write-env ~/.config/redis-shared-memory/editor.env
```

```sh
export STORE=$(sed -n 's/^IRIS_AGENT_MEMORY_STORE_ID=//p' ~/.config/redis-shared-memory/editor.env)
```

Add the memory type: nine fields, each with its type and description, from
the checked-in file. This replaces README Step 4's nine **Add field** rows:

```sh
cat setup/cloud/memory-type.yaml
```

```sh
.venv/bin/iris agent-memory memory-types create "$STORE" --from setup/cloud/memory-type.yaml
```

```sh
.venv/bin/iris agent-memory memory-types show "$STORE" organizational_state
```

Create the document extractor with the checked-in prompt:

```sh
export EXTRACTOR=$(.venv/bin/iris agent-memory extractors create "$STORE" --from setup/cloud/extractor.json --prompt-file context-models/management-agenda/v1/extraction-prompt-compact.txt | tee /dev/stderr | grep -o 'ex_[0-9a-f]\{32\}')
```

`setup_demo.py` reads the extractor ID from this comment line in `editor.env`:

```sh
printf '# MemoryETL extractor used by scripts/setup_demo.py: %s\n' "$EXTRACTOR" >> ~/.config/redis-shared-memory/editor.env
```

## 4. Playbook and its keys

Create the Playbook with a read-only agent key, as README Step 8 asks:

```sh
.venv/bin/iris agent-playbooks service create --name real-reaction-agenda --database-id "$DB" --key-actions read --write-env ~/.config/redis-shared-memory/editor.env
```

```sh
export PB=$(sed -n 's/^IRIS_AGENT_PLAYBOOKS_PLAYBOOK_ID=//p' ~/.config/redis-shared-memory/editor.env)
```

Mint a one-day content key, used only to publish the Skill:

```sh
.venv/bin/iris agent-playbooks service key "$PB" --role content --expires 1d --write ~/.config/redis-shared-memory/publisher.env
```

## 5. Publish the agenda Skill

Verify the digests and stage the bundle. The folder name must match the Skill
name, and `.iris-playbook.json` carries the five intents and the filter
attributes:

```sh
python3 scripts/package_skill.py
```

```sh
rm -rf dist/skills && mkdir -p dist/skills && cp -R context-models/management-agenda/v1/playbook dist/skills/prepare-management-review-agenda && rm dist/skills/prepare-management-review-agenda/manifest.json
```

```sh
python3 -c 'import json; m = json.load(open("context-models/management-agenda/v1/playbook/manifest.json")); json.dump({"intents": m["intents"], "attributes": m["attributes"]}, open("dist/skills/prepare-management-review-agenda/.iris-playbook.json", "w"), indent=2)'
```

```sh
.venv/bin/iris agent-playbooks skills validate dist/skills
```

Upload and publish with the content key, loaded for this command only:

```sh
(set -a; . ~/.config/redis-shared-memory/publisher.env; .venv/bin/iris agent-playbooks skills push dist/skills/prepare-management-review-agenda --publish all)
```

```sh
(set -a; . ~/.config/redis-shared-memory/publisher.env; .venv/bin/iris agent-playbooks skills versions prepare-management-review-agenda)
```

```sh
rm ~/.config/redis-shared-memory/publisher.env
```

## 6. Check every hop

```sh
.venv/bin/iris agent-memory service check "$STORE" --env-file ~/.config/redis-shared-memory/editor.env
```

```sh
.venv/bin/iris agent-playbooks service check "$PB" --env-file ~/.config/redis-shared-memory/editor.env
```

## 7. Load the documents and install the plugin

`--yes` reads every value from `editor.env`. It loads the three demo documents
(a few minutes), builds the current state, installs the plugin and trusts this
folder:

```sh
python3 scripts/setup_demo.py --yes
```

```sh
(set -a; . ~/.config/redis-shared-memory/editor.env; .venv/bin/iris --json agent-playbooks discover "prepare management review agenda" --pin-key prepare-management-review-agenda)
```

Continue with README Step 10 in ChatGPT.

## Removing the demo

With `cloud.env` loaded and `STORE`/`PB` set as above. Deleting a service
leaves its keys in the Identity Service, so list and revoke the demo's keys
too:

```sh
.venv/bin/iris identity keys list --product agent-memory
```

```sh
.venv/bin/iris identity keys list --product agent-playbooks
```

```sh
.venv/bin/iris agent-memory service delete "$STORE" --yes
```

```sh
.venv/bin/iris agent-playbooks service delete "$PB" --yes
```

Then delete the `real-reaction-setup` user key under **API Keys**, and
`~/.config/redis-shared-memory/cloud.env`.

## If loading the documents fails

`setup_demo.py` prints MemoryETL's own reason after "did not complete
successfully":

- **"source_quote is invalid or does not match the source"**: the extractor's
  prompt doesn't ask for `source_quote`. Agent Memory has required it on every
  extracted record since 2026-10-30. Use this repository's current
  `extraction-prompt-compact.txt`.
- **A wrong extractor or prompt.** A failed ingestion keeps its claim on the
  documents. On the same store, the same documents are then refused with a
  409, even with a new extractor. Start step 3 again on a fresh store: delete
  the store and revoke its key (see "Removing the demo"), then re-run step 3,
  step 6 and step 7. The Playbook can stay.

**Status (2026-11-30):** run end to end on Redis Cloud production with redis-iris
1.3.0, up to the ChatGPT install: 26 records extracted, 23 current-state items.
