# Agent Skills

A personal collection of reusable Agent Skills for coding, research, analysis,
decision support, and tool-assisted workflows. Each skill packages focused
instructions and optional scripts, references, assets, tests, or client metadata
behind a discoverable `SKILL.md` file.

The repository favors portable skills that can be used by Codex, Claude Code,
OpenCode, and other clients that support the Agent Skills format. Client-specific
integration is kept optional where practical.

## Skills

| Skill | Purpose |
| --- | --- |
| [`agent-steering`](agent-steering/) | Authors precise behavioral constraints that prevent recurring agent failure modes. |
| [`amap-mcp`](amap-mcp/) | Searches mainland-China places and plans routes through official Amap MCP on demand. |
| [`aws-expert`](aws-expert/) | Produces sourced AWS technical answers and Slack-ready output. |
| [`code-simplifier`](code-simplifier/) | Simplifies recently modified code while preserving behavior; model invocation is enabled. |
| [`critical-thinking-discussion`](critical-thinking-discussion/) | Guides issue-led Socratic discussion while maintaining a live reasoning pyramid. |
| [`ddg-search`](ddg-search/) | Performs current web research through DuckDuckGo and synthesized search services. |
| [`deep-resolve`](deep-resolve/) | Applies exhaustive root-cause analysis to difficult, high-cost decisions. |
| [`fin-analyzer`](fin-analyzer/) | Analyzes financial transaction CSVs and generates interactive reports. |
| [`liquid-glass`](liquid-glass/) | Builds Apple-style refractive Liquid Glass interfaces in HTML, CSS, and SVG. |
| [`macos-calendar-plus`](macos-calendar-plus/) | Creates and manages macOS Calendar events through AppleScript. |
| [`mcp-skill-authoring`](mcp-skill-authoring/) | Creates portable, token-efficient MCP-backed skills using the official MCP Inspector CLI. |
| [`opencode-agents`](opencode-agents/) | Delegates work to specialized oh-my-openagent agents through OpenCode. |
| [`smart-shopper`](smart-shopper/) | Researches and compares products while caching results for fast re-filtering. |
| [`zcode-fetch`](zcode-fetch/) | Reads a specified public webpage through Z.ai Web Reader MCP on demand. |
| [`zcode-search`](zcode-search/) | Finds current information and sources through Z.ai Web Search MCP on demand. |

Read each skill's frontmatter before use. Its description defines when the skill
should trigger, important exclusions, and any required dependencies.

## Installation

Install individual skills with the Skills CLI:

```bash
npx skills install axot/agent-skills --skill <skill-name>
```

For example:

```bash
npx skills install axot/agent-skills --skill mcp-skill-authoring
```

### Repository-managed code simplifier

This copy preserves the previously installed `simonwong/skills` skill and its
resources. The only skill change is `disable-model-invocation: true` → `false`
in `code-simplifier/SKILL.md`; the instruction body and OpenAI metadata remain
unchanged. DSH reads this frontmatter flag; the preserved OpenAI metadata still
disables implicit invocation in clients that honor `agents/openai.yaml`.

Install the published repository copy with the Skills CLI:

```bash
npx skills add axot/agent-skills --skill code-simplifier -g
```

### Amap setup

```bash
npx skills install axot/agent-skills --skill amap-mcp
```

Provide a 高德开放平台 Key as `AMAP_MAPS_API_KEY` in the agent's environment;
never paste it into chat, command arguments, or repository files. The skill
requires Node.js >=22.19.0, npm/npx, Bash and POSIX named pipes (macOS/Linux).
It uses official MCP Inspector on demand, not permanent MCP registration.
Inspector filters child-process environments, so the skill forwards the key
through a private, transient config pipe without writing credential bytes to
disk. Preserve the adjacent `inspector-session.json` when installing.

Try `/amap-mcp 搜索广州的亲子陶艺项目`. POI results identify candidates;
child suitability, December availability and fees still need venue confirmation.

### ZCode search and fetch setup

```bash
npx skills install axot/agent-skills --skill zcode-search
npx skills install axot/agent-skills --skill zcode-fetch
```

Provide an exported `ZCODE_API` in the agent process environment with a valid
Z.ai GLM Coding Plan key; do not paste the key into chat, argv, logs or files.
Both skills use `Authorization: Bearer` authentication through a private,
single-use config pipe, official MCP Inspector `@latest`, and Streamable HTTP.
They require npm/npx, Bash, POSIX named pipes (macOS/Linux), network access and
Node.js satisfying `^22.23.4 || ^24.22.1 || >=26.12.1` (Inspector 2.15.0,
verified 2026-11-16). Each skill is a single file, with no native MCP registration.

Use `/zcode-search 查找 MCP 最新官方资料` for source discovery, or
`/zcode-fetch 总结 https://modelcontextprotocol.io/` for a known public URL.
The documented tools are `webSearchPrime` and `webReader`; exact MCP schemas
must be discovered on first use. Authenticated discovery and live calls could
not be verified during authoring because `ZCODE_API` was unavailable. Local
validation does not establish key eligibility or service access.

## Usage

Most compatible clients can select a skill automatically from its description.
Clients may also support explicit invocation using a skill name, such as
`$mcp-skill-authoring` or `/critical-thinking-discussion`; exact syntax varies by
client.

Supporting files are relative to the skill directory. When a `SKILL.md` directs
the agent to read a reference or run a script, preserve that directory structure
when installing the skill.

## Authoring Guidelines

Every skill must have a directory whose name matches the `name` field in its
`SKILL.md` frontmatter. The frontmatter must also include a specific
`description` that states positive triggers and material exclusions.

Keep workflows scoped and executable. Prefer deterministic scripts for parsing,
calculation, or repetitive protocol work. Keep credentials out of instructions,
examples, logs, and committed configuration. Verify mutable facts against
current primary documentation, and validate observable behavior before claiming
completion.

Use [`mcp-skill-authoring`](mcp-skill-authoring/) when creating a portable skill
that invokes an MCP server without permanently loading its complete tool catalog
into model context.

## Validation

Before committing a skill:

1. Parse the YAML frontmatter and confirm the directory name matches `name`.
2. Validate referenced files, scripts, and client metadata.
3. Run syntax checks and skill-specific tests.
4. Scan for credentials and generated output that should not be committed.
5. Run `git diff --check` and inspect the complete staged diff.

The MCP authoring skill includes an offline smoke test:

```bash
bash mcp-skill-authoring/tests/smoke.sh
```

Project-wide operating rules are defined in [`AGENTS.md`](AGENTS.md).
