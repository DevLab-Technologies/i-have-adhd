# i-have-adhd

An always-on output style for Claude and other agents, for a reader with ADHD. Replies open with the answer or result, give one small first step, stand on their own, park side issues in a short list, ask one question at a time with a recommendation, and report a failure without guessing at its cause.

It changes how things are presented, not what the agent does. It is not a medical tool and not a diagnosis.

## Install (Claude Code)

```sh
mkdir -p ~/.claude/skills/i-have-adhd
curl -fsSL https://raw.githubusercontent.com/DevLab-Technologies/i-have-adhd/main/SKILL.md -o ~/.claude/skills/i-have-adhd/SKILL.md
```

Start a new session to use it. For the Claude apps, upload `SKILL.md` where you manage skills.

Say "stop adhd mode" or "normal mode" to switch it off for a conversation.

## Credits and license

MIT, see [LICENSE](LICENSE). Based on [i-have-adhd 0.4.0](https://skillwell.dev/e/i-have-adhd-040-rewrite/), a rewrite of i-have-adhd 0.3.0 by Ayoub Ghriss (MIT). The only change is that this version is always on instead of invoked with `/i-have-adhd`.
