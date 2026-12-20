# Academic Humanizer 1.0.0

Edit coursework, research papers, grant proposals and professional documents in the writer's own voice. The [skill instructions](SKILL.md) combine Humanizer 5.0.0 with guidance for keeping evidence, language and formatting intact. Both bus timetable examples are fictional.

Use the skill directory from this bundle. For a standalone installation, copy the entire `academic-humanizer` directory into the client's user skills directory. For Claude Code this is the `skills` directory under `CLAUDE_CONFIG_DIR` if set, otherwise `~/.claude/skills`. For Codex use the `skills` directory under `CODEX_HOME`, normally `~/.codex/skills`. Install once per active location.

- Codex — `$academic-humanizer Polish this section in my voice. Keep the equations and citation keys intact.`
- Claude Code — `/academic-humanizer Edit this passage using the earlier paragraph as a style sample.`

When supplying a sample, identify the current draft and the sample separately. Keep the facts in the current draft. The sample guides the voice. Follow the disclosure requirements of the course or venue.

## Acknowledgments

The editing guidance adapts [blader/humanizer](https://github.com/blader/humanizer) by Siqi Chen ([MIT license](LICENSE-humanizer)). Earlier academic material by [AIScientists-Dev](https://github.com/AIScientists-Dev/academic-humanizer) credits [ARMS](https://github.com/koaeraser/ARMS) for its attention to evidence and precision. Its [original MIT notice](LICENSE) is retained.
