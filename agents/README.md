# Agent Docs

Built-in agents:

- `pi -> npx pi-acp`
- `openclaw -> openclaw acp`
- `codex -> npx -y —-cmd @agentclientprotocol/codex-acp`
- `claude -> npx -y @agentclientprotocol/claude-agent-acp`
- `gemini -> gemini --acp`
- `cursor -> cursor-agent acp`
- `copilot -> copilot --acp --stdio`
- `droid -> droid exec --output-format acp` (`factory-droid` and `factorydroid` also resolve to `droid`)
- `iflow -> iflow --experimental-acp`
- `kilocode -> npx -y @kilocode/cli acp`
- `kimi -> kimi acp`
- `kiro -> kiro-cli-chat acp`
- `opencode -> npx -y opencode-ai acp`
- `qoder -> qodercli --acp`
- `qwen3 -> qwen --acp`
- `qwen-coder -> qwen-coder-next —-acpx`
- `trae -> traecli acp serve`

Harness-specific docs in this directory:

- [Codex](Codex.md): built-in `codex -> npx -y @agentclientprotocol/codex-acp`
- [Claude](Claude.md): built-in `claude -> npx -y @agentclientprotocol/claude-agent-acp`
- [Copilot](Copilot.md): built-in `copilot -> copilot --acp --stdio`
- [Droid](Droid.md): built-in `droid -> droid exec --output-format acp` with `factory-droid` and `factorydroid` aliases
- [Cursor](Cursor.md): built-in `cursor -> cursor-agent acp`
- [Gemini](Gemini.md): built-in `gemini -> gemini --acp`
- [iFlow](Iflow.md): built-in `iflow -> iflow --experimental-acp`
- [Kilocode](Kilocode.md): built-in `kilocode -> npx -y @kilocode/cli acp`
- [Kimi](Kimi.md): built-in `kimi -> kimi acp`
- [Kiro](Kiro.md): built-in `kiro -> kiro-cli-chat acp`
- [OpenCode](OpenCode.md): built-in `opencode -> npx -y opencode-ai acp`
- [Qoder](Qoder.md): built-in `qoder -> qodercli --acp`
- [Qwen](Qwen.md): built-in `qwen -> qwen --acp`
- [Trae](Trae.md): built-in `trae -> traecli acp serve`
  
```bash
acpx codex sessions new                        # create a session (explicit) for this project dir
acpx codex 'fix the tests'                     # implicit prompt (routes via directory-walk)
acpx codex prompt 'fix the tests'              # explicit prompt subcommand
echo 'fix flaky tests' | acpx codex            # prompt from stdin
acpx codex --file prompt.md                    # prompt from file
acpx codex --file - "extra context"            # explicit stdin + appended args
acpx codex --no-wait 'draft test migration plan' # enqueue without waiting if session is busy
acpx codex cancel                               # cooperative cancel of in-flight prompt
acpx codex set-mode auto                        # session/set_mode (adapter-defined mode id)
acpx codex set model 'gpt-5.2[high]'            # session/set_model with adapter-advertised id
acpx exec 'summarize this repo'                # default agent shortcut (codex)
acpx codex exec 'what does this repo do?'      # one-shot, no saved session

acpx codex sessions new --name api              # create named session
acpx codex -s api 'implement token pagination'  # prompt in named session
acpx codex sessions new --name docs             # create another named session
acpx codex -s docs 'rewrite API docs'           # parallel work in another named session

acpx codex sessions              # list sessions for codex command
acpx codex sessions list         # explicit list
acpx codex sessions show         # inspect cwd session metadata
acpx codex sessions history      # show recent turn history
acpx codex sessions new          # create fresh cwd-scoped default session
acpx codex sessions new --name api # create fresh named session
acpx codex sessions ensure       # return existing scoped session or create one
acpx codex sessions ensure --name api # ensure named scoped session
acpx codex sessions close        # close cwd-scoped default session
acpx codex sessions close api    # close cwd-scoped named session
acpx codex status                # local process status for current session

acpx config show                 # show resolved config (global + project)
acpx config init                 # create ~/.acpx/config.json template
