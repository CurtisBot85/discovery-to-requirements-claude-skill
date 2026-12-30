# Discovery to Requirements: Free Claude Skill

This skill helps Claude turn a discovery call transcript, AI note-taker summary, or rough notes into a draft requirements register. It is written for software, ERP, WMS, CRM, and SaaS implementation projects. No API keys or additional software are needed beyond Claude.

Each requirement gets an ID, a type, a process area, and a MoSCoW priority (Must, Should, Could, or Won't). Claude also records the speaker and a source quote when the input is a transcript. Priorities that Claude infers are marked `(inferred)`. Assumptions, open questions, decisions, and conflicts are listed separately.

## Example

From the [sample transcript](examples/01-sample-discovery-transcript.md), a fictional call for Northstar Supply Co.:

> **[00:07] Priya Shah:** ... It would be huge if customers could see their own order status, tracking numbers, and invoices online. That's the main thing we want from a portal.

Two requirements from the [sample requirements register](examples/02-output-requirements-register.md):

- **REQ-003:** The customer portal shall allow customers to view the status of their own orders. — **Must** — Source: Priya Shah, 00:07
- **REQ-004:** The customer portal shall allow customers to view shipment tracking numbers for their own orders. — **Must** — Source: Priya Shah, 00:07

## Install

Download this repository on GitHub with **Code > Download ZIP**, then extract it.

### Claude Code

The commands below are for macOS and Linux. Open a terminal in the extracted repository folder and run one of them.

For all projects:

```bash
mkdir -p ~/.claude/skills
cp -R skills/02-discovery-to-requirements \
  ~/.claude/skills/
```

For a single project only, use this command and replace `/path/to/project`:

```bash
mkdir -p "/path/to/project/.claude/skills"
cp -R skills/02-discovery-to-requirements \
  "/path/to/project/.claude/skills/"
```

If Claude Code is already open and doesn't show the skill, run `/reload-skills`.

### Claude.ai

1. On an individual Free, Pro, Max, or Ultra plan, go to **Settings > Capabilities** and turn on **Code execution and file creation** (**Create and edit files** in the updated Settings layout). On Team and Enterprise plans, an organization owner enables skills in the organization settings.
2. Click **Plugins** in the sidebar, or go to [claude.ai/plugins](https://claude.ai/plugins).
3. Click **Add**, then **Upload plugin**.
4. Upload [the skill ZIP](downloads/02-discovery-to-requirements.zip), located at `downloads/02-discovery-to-requirements.zip`, without extracting it. The skill appears under **Your plugins**.
5. Make sure the skill is turned on in your skills list.

If you still see **Customize** in your sidebar, go to **Customize > Skills**, click **+**, then **+ Create skill**, then **Upload a skill**, and upload the same ZIP.

## How to use it

1. Start a new chat in Claude.ai, or open Claude Code.
2. Provide your transcript or notes: attach a file, paste the text, or, in Claude Code, give Claude the path to the file. You can start with the [sample transcript](examples/01-sample-discovery-transcript.md).
3. Send a prompt like this:

```text
Use the 02-discovery-to-requirements skill on this transcript.
Client: Northstar Supply Co.
Flag any priority you inferred and list open questions for our follow-up.
```

In Claude Code, you can also start the skill with `/02-discovery-to-requirements`.

For a follow-up session, provide the new transcript together with the existing register and ask Claude to append the new requirements, continuing from the last REQ ID.

## Limitations

- The register is a draft. Check every requirement and quote against the source transcript, and confirm inferred priorities with the client before sign-off.
- Follow your company's data policy before pasting client transcripts into Claude. Remove or mask personal and confidential information first.
- The skill works from text. Transcribe recordings before using it.
- Summarized notes don't provide verbatim quotes, and results can vary between runs.

## Downloads and the full kit

You can also get this skill as a [free download on Gumroad](https://curtistruth.gumroad.com/l/discovery-to-requirements-claude-skill).

The [Implementation Delivery Kit for Claude](https://curtistruth.gumroad.com/l/implementation-delivery-kit-claude) is a **paid kit ($49), made by the same author**, Curtis Riddle. It includes this skill and 11 other skills covering steps such as solution blueprints, test cases, and go-live. The free skill here works on its own.

Don't use Claude? We're exploring a web app that does this with no Claude setup. [Join the waitlist](https://notetakerhq.com/requirements-app).

## License

The files in this repository are available under the [MIT License](LICENSE). The paid kit on Gumroad is sold separately and is not covered by this license.

## Reference

- [Claude Code skills documentation](https://code.claude.com/docs/en/skills)
- [Using skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
- [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)

This skill is by Curtis Riddle. It is an independent project and is not affiliated with or endorsed by Anthropic.
