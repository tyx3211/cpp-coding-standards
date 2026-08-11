# Workspace Command And Communication Rules

## Scope

Use this reference for hdfs-learning workspace work, especially C++ tasks that run commands, access files, pull HDFS data, install tools, or report results to the user.

## Mandatory Communication Rules

- All user-facing responses must be in Chinese. English may appear for real technical terms, command names, file names, API names, compiler flags, and source identifiers.
- When an English term first appears and is important to understanding, add a Chinese explanation in parentheses unless the term is already a file name, command, flag, or code symbol.
- Avoid dense unexplained English phrases, drifting subjects, architecture-judgment tone, and compressed jargon. Prefer clear subject-verb-object explanations.
- Prefer “我们” or neutral wording in documentation and explanations. Avoid addressing project collaborators as “你/你们组” unless it is conversationally necessary.
- For knowledge, learning, solution exploration, or tradeoff questions, answer thoroughly rather than tersely. If the user challenges a point, first align concepts, then explain reasoning and the disagreement in detail.

## Files And Encoding

- New or modified text files must be UTF-8 without BOM.
- Respect existing user code and configuration. Do not reset, overwrite, or revert unrelated changes.
- Run commands only when they materially help the task; keep command impact minimal and traceable.

## Local Machine Environment

- OS: Ubuntu 22.04.1 LTS.
- User: `tyx`.
- Treat the machine as no-sudo. The password is unknown, and only a small allowlist may have passwordless sudo.
- Shared machine limits are high but not unlimited: memory cgroup is about 500 GiB and CPU usage should normally stay below 7000%.
- Use `/tmp/tyx` for local temporary files owned by this user.
- Use `/dev/shm/tyx` for memory-disk files owned by this user.
- For HDFS user files, use `/ext1/user/zli/tyx` and specify user identity `zli` where relevant.

## Tool Installation

- Prefer the user-level conda tools environment for prebuilt binary utilities:
  `conda install -p "$HOME/miniforge3/envs/tools" -c conda-forge -y <package_name>`.
- The tools environment bin path is already exposed by `.bashrc`; do not require activation for those generic tools.
- When using conda or pip with an explicitly configured mirror, first unset proxy environment variables to avoid proxy/mirror interaction failures.
- When running `glab` operations such as releases, first unset proxy environment variables because the current VS Code server shell injects proxy variables automatically.

## Important Output Logging

- Do not tee important command output to logs by default. Use judgement and only add logging when the output matters enough, such as performance tests, verification tests, or debugging runs.
- If important stdout should be retained, write logs under `/tmp/tyx/*.log`.
- For important interactive or TTY programs, prefer `script` for audit logs:

```bash
script -q -f --log-out /tmp/tyx/<name>.out.log -c "<cmd>"
```

Use `--log-out` because terminal echo normally captures the visible output image.

## HDFS

- When pulling many HDFS files, use parallelism such as `-t 256` when the tool supports it.
- Keep user-owned HDFS artifacts under `/ext1/user/zli/tyx`.

## MCP And Tool Discovery Note

The current Codex tool version may fail to list MCP resources reliably. Prefer checking available `mcp__`-prefixed tools or the already-provided connector/tool list instead of depending only on resource listing.

## AGENTS Reload Rule

After context compaction, reread global `~/.codex/AGENTS.md`, project-level `/home/tyx/hdfs-learning/AGENTS.md`, their required reference documents, and the coding-related skills currently in use.
