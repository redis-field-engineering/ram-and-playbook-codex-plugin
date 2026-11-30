# Console clicks you can replace with the `iris` CLI

Since redis-iris 1.3.0, the `iris` CLI can do every Redis Cloud setup step in
this demo. It signs in with a Redis Cloud **API key pair** instead of a console
session. The only console step left is creating that pair. The CLI ships with
the pinned `redis-iris` in this repository's `.venv`, so `.venv/bin/iris` is
there after the first setup.

For a step-by-step run, see [demo_script_cloud.md](demo_script_cloud.md). The
`set-up-demo` agent skill (`.agents/skills/set-up-demo/`) runs the same
commands for you.

## Before you start: the API key pair

In the [Redis Cloud console](https://cloud.redis.io/), open **Access
Management → API Keys** and put two values in
`~/.config/redis-shared-memory/cloud.env` (mode `0600`):

```sh
IRIS_CONFIG=/path/to/this/repo/iris.toml
REDIS_CLOUD_API_KEY=        # the API account key, at the top of the tab
REDIS_CLOUD_API_SECRET=     # a user key: User keys → Add; shown only once
```

`iris.toml` is the one-line `kind = "cloud"` profile in this repository. The
CLI sends the pair only over HTTPS to `cloud.redis.io`. The plugin never reads
`cloud.env`, so the account-wide key stays out of the plugin's settings. Load
it for one command at a time:

```sh
(set -a; . ~/.config/redis-shared-memory/cloud.env; .venv/bin/iris agent-memory service list)
```

The user key acts as one Redis Cloud user with that user's role, for the whole
account, and doesn't expire. Pick a user whose role can create Iris services,
and delete the key when setup is done.

## Setup (README Parts 2 and 3)

| README step / console click | `iris` command |
| --- | --- |
| "What you need": find a database that can hold the services | `iris agent-memory databases list` shows which databases can hold a store and what each lacks. A Playbook also needs JSON and Search 2.10 or later. |
| Step 3: **Create Agent Memory service**, name it, **Create**, copy endpoint and store ID | `iris agent-memory service create --name real-reaction-demo --database-id <db> --write-env editor.env` creates the store, mints its read/write key and writes `IRIS_AGENT_MEMORY_URL`, `_STORE_ID` and `_API_KEY` |
| Step 4: **Configuration → Edit → Add type**, then **Add field** ×9 with type and description | `iris agent-memory memory-types create <store-id> --from setup/cloud/memory-type.yaml` adds the type with all nine field descriptions. It also works on a store created in the console. |
| Step 5: **MemoryETL → New extractor**, paste prompt, copy `ex_…` | `iris agent-memory extractors create <store-id> --from setup/cloud/extractor.json --prompt-file context-models/management-agenda/v1/extraction-prompt-compact.txt` prints the `ex_…` ID |
| Step 6: **Create API key**, read/write | Done by `service create` above. Another key: `iris agent-memory service key <store-id> --write editor.env` |
| Step 7.1: `package_skill.py`, then keep its output open to paste | `iris agent-playbooks skills validate dist/skills` validates and packages offline. Intents and attributes live in `.iris-playbook.json`, so nothing is pasted. |
| Steps 7.2–7.4: **New Playbook**, name, **Create**, copy endpoint and playbook ID | `iris agent-playbooks service create --name real-reaction-agenda --database-id <db> --key-actions read --write-env editor.env` |
| Steps 7.5–7.6: **Registry → Skills → Upload Skill**, choose ZIP, **Optional settings**: alias, 5 intents, filter JSON | `iris agent-playbooks skills push dist/skills/prepare-management-review-agenda` with a content key |
| Step 7.7: **Publish version → Publish** | Add `--publish all` to the `push` above |
| Step 8: **Connect → Create an API key → Customize in the full page**, untick **full** | `--key-actions read` on the Playbook `service create` above. The publish key: `iris agent-playbooks service key <pb-id> --role content --expires 1d --write publisher.env` |
| Step 9: copy 7 values from 3 console pages into the setup prompts | Already in `editor.env` from the commands above, plus one line for the extractor ID. Then `setup_demo.py --yes` reads the file. |

## Checking and troubleshooting (instead of console tabs)

| Console click | `iris` command |
| --- | --- |
| Click through the service, Identity and key to find which hop is broken | `iris agent-memory service check <store-id> --env-file editor.env` and `iris agent-playbooks service check <pb-id> --env-file editor.env` |
| The memory type's fields on **Configuration** | `iris agent-memory memory-types show <store-id> organizational_state` |
| **MemoryETL** tab | `iris agent-memory extractors list <store-id>` |
| Open the service to see whether the endpoint, store ID and key work | `iris agent-memory health` makes one authenticated read and names what failed |
| Playbook **Configuration** page, to check it is reachable | `iris agent-playbooks health` |
| **Registry** tab, to see whether the Skill is published and which version | `iris agent-playbooks skills versions prepare-management-review-agenda` |
| The tour's "Look for: the Skill version shown in your Registry" | `iris --json agent-playbooks discover "prepare management review agenda" --pin-key prepare-management-review-agenda` returns the same discovery the plugin runs |
| **Memory Inspector** tab, to check that the documents loaded | `iris agent-memory memories search "LCD decision" --owner andrew --shared real-reaction` and `iris agent-memory memories list --owner andrew` |
| **Memory Inspector**, for a participant's private sessions | `iris agent-memory sessions list --owner andrew`, then `sessions show <id>` |
| **Iris → Access & Identity**, to list or revoke the demo keys | `iris identity keys list --product agent-memory` (or `agent-playbooks`), `iris identity keys revoke … --product …` |

Commands that use only an agent key (`health`, `skills`, `discover`,
`memories`, `sessions`) load `editor.env` instead of `cloud.env`:
`(set -a; . ~/.config/redis-shared-memory/editor.env; .venv/bin/iris agent-memory health)`.

## Resetting the demo

| Today's path | `iris` command |
| --- | --- |
| `scripts/reset_demo_ram.py` (all memories and sessions) | `iris agent-memory memories forget --owner <participant> --yes` resets one participant |
| Delete and re-upload the Skill in **Registry** | `iris agent-playbooks skills withdraw …` / `skills delete … --yes` |
| Delete the Playbook's content but keep the Playbook | `iris agent-playbooks clear --scope entries --yes` |
| Delete the services | `iris agent-memory service delete <store-id>` / `iris agent-playbooks service delete <pb-id>` |

## Still console only

- **Creating the API key pair** (Access Management → API Keys). The CLI needs
  it to sign in.
- **Creating a database** that meets the prerequisites, if the account has
  none. `iris agent-memory service create --database-id free` creates the
  free database, but it can hold only the store, not the Playbook.
- **ChatGPT steps** (README Steps 10–11): the project and hook trust stay in
  ChatGPT.

## SDK alternatives

The Python SDKs that the plugin already installs (`redis-agent-memory`,
`redis-agent-playbook`, `redis-iris`) cover what the CLI does:
`AgentMemoryService.create_store`, `create_memory_type`, `create_extractor`,
`AgentPlaybooksService.create_playbook`, and `Playbook.create_skill` /
`publish_skill`. Their control-plane clients take a `server_url` and a bearer
token, so on Redis Cloud the CLI is the supported path. The data-plane calls
(`redis_iris.AgentMemory.from_env()`, `AgentPlaybooks.from_env().discover(...)`)
read the same `editor.env` the CLI writes.

Status as of redis-iris 1.3.0 (pinned here, the latest on 2026-11-30). Every
setup row was run on Redis Cloud production on 2026-11-30, following
[demo_script_cloud.md](demo_script_cloud.md), up to the ChatGPT install.
