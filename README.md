# Leaf for Orca

Give an Orca agent access to a Leaf Markdown vault. The plugin registers a local MCP server with 12 tools for searching notes, reading task context, recording evidence, writing handoffs and requesting approval.

## Read a handoff

After [installing the plugin](#install) and binding the [Leaf sample vault](https://github.com/Zhaoyikaiii/leaf#pick-up-a-task), open an Orca agent in another workspace and try this prompt.

> Use Leaf’s `task_context` tool for `DEMO-01`. Who is the handoff for, and which files should they read next?

The tool takes `{"identifier":"DEMO-01"}`. These fields from its response identify the recipient and the files to open.

```json
{
  "latest_handoff": {
    "note_id": "HO-DEMO-01-01",
    "from_agent": "codex",
    "to_agent": "lead",
    "next_files": [
      "projects/demo-app/sprints/sprint-01/task-01/approval.md",
      "projects/demo-app/sprints/sprint-01/task-01/evidence-01.md"
    ]
  }
}
```

The [sample handoff](https://github.com/Zhaoyikaiii/leaf/blob/main/projects/demo-app/sprints/sprint-01/task-01/handoff-01.md) asks the reviewer to check the recorded evidence before approving the task.

## Install

1. Install the Leaf CLI on the machine that runs your agent. Clone the [Leaf source repository](https://github.com/Zhaoyikaiii/leaf) and run `go -C cli install ./cmd/leaf` from its root. Make sure the resulting `leaf` executable is on the PATH available to Orca.
2. From your Leaf vault (the folder containing `.forest/config.toml`), run `leaf mcp bind`. Each operating system user can bind one shared vault per host.
3. With Orca 1.4.276 or later running, install the plugin from the tagged release:

   ```sh
   orca plugin install Zhaoyikaiii/leaf-orca-plugin@v0.1.0 --json
   ```

   Review the command and follow Orca's approval prompt. In **Settings → MCP servers**, choose which workspaces can access Leaf. Agents with access can read and update the bound vault.

4. Start a new agent session and ask it to call `vault_config`. The returned `vault_root` should be the directory you bound, including when the agent works in another repository.

To change vaults, run `leaf mcp bind` from the new vault and restart the affected sessions. If Orca reports that the command cannot be found, check that its launch environment can find the same `leaf` executable as your terminal.

## License

This plugin is distributed under the [MIT License](LICENSE).
