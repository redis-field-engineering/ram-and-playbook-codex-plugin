---
name: set-up-demo
description: Set up the Redis Shared Memory + Playbook demo for the user on Redis Cloud. The user creates one Redis Cloud API key pair in the console; you do everything else with the bundled iris CLI (store, memory type, extractor, Playbook, keys, Skill publish) and scripts/setup_demo.py --yes, which loads the demo documents and installs the ChatGPT plugin. Use for "set up the demo", "get this running", "install the plugin", or when README Part 2 or 3 fails.
---

# Set up the demo

You do the README setup for the user. The `iris` CLI (redis-iris 1.3.0 or
later) creates every Redis Cloud resource the demo needs, using a Redis Cloud
API key pair. The user's only console step is to create that pair. Run every
command from the repository root.

**Keys never pass through you.** Don't ask for keys in chat, don't echo them,
and don't `cat` any settings file. The user pastes the API key pair straight
into `cloud.env`. The CLI writes the agent keys into `editor.env` and
`publisher.env` without printing them. Store, extractor, Playbook and database
IDs, endpoints, and the participant name are not secret.

Three files live under `~/.config/redis-shared-memory/`, all mode `0600`:

| File | Holds | Used by |
| --- | --- | --- |
| `cloud.env` | The Redis Cloud API key pair | The `iris` CLI only. The plugin never reads it. |
| `editor.env` | The runtime settings and agent keys | The plugin and `setup_demo.py` |
| `publisher.env` | The Playbook content key | Publishing the Skill, once |

## 1. Check the machine (you)

```sh
python3 -c 'import sys; assert sys.version_info >= (3, 11), sys.version'
```

```sh
test -x .venv/bin/python || python3 -m venv .venv
```

```sh
.venv/bin/python -m pip install -q -r plugins/redis-shared-memory-editor/server/requirements.txt
```

```sh
.venv/bin/iris --version
```

```sh
.venv/bin/python scripts/validate_context_pipeline.py
```

Stop if Python is older than 3.11 (README Step 1), `iris` is older than 1.3.0,
or a check fails.

## 2. Get the Redis Cloud API keys (user)

Write the template yourself, then hand it to the user. Back up an existing
`editor.env` first, because the CLI writes into it:

```sh
mkdir -p ~/.config/redis-shared-memory && chmod 700 ~/.config/redis-shared-memory
```

```sh
test -f ~/.config/redis-shared-memory/editor.env && cp -p ~/.config/redis-shared-memory/editor.env ~/.config/redis-shared-memory/editor.env.bak
```

```sh
(umask 077; test -f ~/.config/redis-shared-memory/cloud.env || printf 'IRIS_CONFIG=%s/iris.toml\nREDIS_CLOUD_API_KEY=\nREDIS_CLOUD_API_SECRET=\n' "$PWD" > ~/.config/redis-shared-memory/cloud.env)
```

Then send the user one message:

1. In the [Redis Cloud console](https://cloud.redis.io/), open **Access
   Management → API Keys**. If the tab shows **Enable API**, select it.
2. Copy the **API account key** into `REDIS_CLOUD_API_KEY` in
   `~/.config/redis-shared-memory/cloud.env`.
3. Under **User keys**, select **Add**. Name it `real-reaction-setup` and pick
   a user whose role can create Iris services. Copy the key into
   `REDIS_CLOUD_API_SECRET`. It is shown only once.
4. Reply "done", plus a participant name if not `andrew` (`craig`, `david` or
   `laura`).

Check both keys without printing them. Each count must be `1`:

```sh
grep -cE '^REDIS_CLOUD_API_KEY=[^[:space:]]{8,}$' ~/.config/redis-shared-memory/cloud.env
```

```sh
grep -cE '^REDIS_CLOUD_API_SECRET=[^[:space:]]{8,}$' ~/.config/redis-shared-memory/cloud.env
```

Every `iris` command below that creates or changes a Cloud resource loads
`cloud.env` for that command only, in a subshell:
`(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris ...)`.

```sh
(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris agent-memory service list)
```

`unauthenticated` means a key is wrong; `forbidden` means the user key's role
can't do this. Send the user back to step 2 for either.

## 3. Pick the database (you)

```sh
(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris agent-memory databases list)
```

Use one database for both services. It must be **ELIGIBLE** for Agent Memory,
and the Playbook also needs JSON and Search 2.10 or later. If more than one
fits, ask the user which to use. If none fits, tell the user to create one
(README "What you need") rather than using `free`: the free database can hold
the store but not the Playbook. Call its ID `DB` below.

## 4. Create the Agent Memory service (you)

This replaces README Steps 3, 4, 5 and 6. Dry-run first:

```sh
(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris agent-memory service create --name real-reaction-demo --database-id DB --dry-run)
```

Create the store and its read/write agent key. This writes
`IRIS_AGENT_MEMORY_URL`, `_STORE_ID` and `_API_KEY` into `editor.env`:

```sh
(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris agent-memory service create --name real-reaction-demo --database-id DB --write-env ~/.config/redis-shared-memory/editor.env)
```

Read the new store ID (not secret) and call it `STORE`:

```sh
grep '^IRIS_AGENT_MEMORY_STORE_ID=' ~/.config/redis-shared-memory/editor.env
```

Add the memory type with its nine fields and descriptions. Fields can't be
changed afterwards, so the file is checked in at
`setup/cloud/memory-type.yaml`:

```sh
(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris agent-memory memory-types create STORE --from setup/cloud/memory-type.yaml)
```

```sh
(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris agent-memory memory-types show STORE organizational_state)
```

Create the document extractor with the checked-in prompt, and note the `ex_…`
ID it prints:

```sh
(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris agent-memory extractors create STORE --from setup/cloud/extractor.json --prompt-file context-models/management-agenda/v1/extraction-prompt-compact.txt)
```

`setup_demo.py` reads the extractor ID from this exact comment line. The plugin
rejects any other unknown line:

```sh
printf '# MemoryETL extractor used by scripts/setup_demo.py: %s\n' EXTRACTOR >> ~/.config/redis-shared-memory/editor.env
```

## 5. Create the Playbook (you)

This replaces README Steps 7.2–7.4 and 8. The agent key is read-only, as Step 8
asks:

```sh
(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris agent-playbooks service create --name real-reaction-agenda --database-id DB --key-actions read --write-env ~/.config/redis-shared-memory/editor.env)
```

Read the Playbook ID and call it `PB`:

```sh
grep '^IRIS_AGENT_PLAYBOOKS_PLAYBOOK_ID=' ~/.config/redis-shared-memory/editor.env
```

Mint the content key that publishes the Skill, into its own file (mode
`0600`, with the URL and Playbook ID beside the key):

```sh
(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris agent-playbooks service key PB --role content --expires 1d --write ~/.config/redis-shared-memory/publisher.env)
```

## 6. Publish the agenda Skill (you)

This replaces the console's Upload Skill and Publish. First verify the digests
and stage the bundle. The CLI needs the folder name to match the Skill name,
and it reads the alias's intents and attributes from `.iris-playbook.json`:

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

Publish with the content key, loading `publisher.env` for that command only:

```sh
(set -a; . ~/.config/redis-shared-memory/publisher.env; .venv/bin/iris agent-playbooks skills push dist/skills/prepare-management-review-agenda --publish all)
```

```sh
(set -a; . ~/.config/redis-shared-memory/publisher.env; .venv/bin/iris agent-playbooks skills versions prepare-management-review-agenda)
```

`--publish all` is safe to re-run. Once `versions` shows a published version,
delete `publisher.env`. The content key expires in a day.

```sh
rm ~/.config/redis-shared-memory/publisher.env
```

## 7. Check and run setup (you)

Check every hop of both services with the agent keys:

```sh
(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris agent-memory service check STORE --env-file ~/.config/redis-shared-memory/editor.env)
```

```sh
(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris agent-playbooks service check PB --env-file ~/.config/redis-shared-memory/editor.env)
```

```sh
python3 scripts/setup_demo.py --yes
```

`--yes` reads every value from `editor.env` and stops instead of prompting if
one is missing or invalid. The participant defaults to `andrew`; for another,
add `RAM_PARTICIPANT=<name>` to `editor.env` first. It checks both services,
loads the three demo documents (a few minutes), builds the current state,
installs the plugin, limits it to this folder, and trusts the folder. It is
safe to re-run.

If it fails, match its `✗` line to README "If something goes wrong", and fix
it with a command where you can.

If loading the documents fails ("MemoryETL did not complete successfully"),
read the reason after the colon. Don't just retry. A failed ingestion holds the
documents on that store, so a new extractor on the same store gets a 409. To
recover:
1. Revoke the store's agent key (`iris identity keys list --product
   agent-memory`, then `iris identity keys revoke <id> --product agent-memory
   --yes`) and delete the store (`iris agent-memory service delete STORE --yes`).
2. Redo step 4 on a fresh store, then step 7. The Playbook stays.

## 8. Hand back (user)

Tell the user they can delete the `real-reaction-setup` user key under **API
Keys** and delete `cloud.env` once they don't need the CLI. The plugin needs
only `editor.env`.

If ChatGPT was open during setup, the user must quit it (⌘ Q) and reopen it.
Then they follow **README Steps 10–11**: create the ChatGPT project on this
folder, send "Check the Redis Shared Memory connection status", and review and
allow the two hooks. Hook trust is the user's own security decision, so never
approve it for them. Then point them at the guided tour in README Part 4.
