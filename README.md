# Meeting Notes Pipeline: Audio to Reviewed Action Items

<!-- adc-guide-date=2026-12-26 -->

Turn an approved weekly project recording into timestamped evidence, draft minutes, and a short list of actions a meeting host has confirmed. The transcription endpoint gives you text and timing, not decisions, task assignments, or verified speaker identities. This guide keeps those steps separate.

## 1. Prepare a recording

- Start with a low-risk weekly meeting, or record a short synthetic example yourself. Get recording permission and confirm your organization allows external processing before uploading any real meeting.
- Keep the meeting title, time zone, agenda, and participants with the recording. The examples use `meeting.wav`; the documented upload limit is 25 MB per file.
- For live transcription you need `curl`, `jq`, and an Ace Data Cloud API key in `ACEDATA_API_KEY`. For the offline exercise below you only need a shell and `jq`. Keep raw audio, transcripts, and credentials out of the repository and routine logs.

## 2. Get segment timestamps

The live command may incur charges. To work offline, skip it and create the fixture in the next section instead.

```bash
: "${ACEDATA_API_KEY:?Set ACEDATA_API_KEY in your environment first}"
curl --silent --show-error --fail-with-body --max-time 120 \
  'https://api.acedata.cloud/v1/audio/transcriptions' \
  -H "Authorization: Bearer ${ACEDATA_API_KEY}" \
  -F 'file=@meeting.wav' \
  -F 'model=whisper-1' \
  -F 'response_format=verbose_json' \
  -F 'timestamp_granularities[]=segment' \
  -o transcript.json
```

Continue only if `curl` exits successfully. The documented timestamp combination is `whisper-1` + `verbose_json` + `segment`. If you only need a plain transcript, the same endpoint documents `gpt-transcribe` with `json` or `text`; do not use `verbose_json` with that model. For a split recording, store each clip's start offset relative to the full recording. Add the offset to each clip-local timestamp when citing the source; do not assume each clip starts at a whole minute.

## 3. Extract evidence and draft the minutes

To try this without a key or an upload, save this **synthetic fixture** as `transcript.json` in a scratch directory. Do not replace a real transcript with it.

```json
{
  "text": "We agreed to keep staging open. Alex will post the checklist. Maybe we should add a second reviewer.",
  "segments": [
    {"start": 14.2, "end": 17.0, "text": "We agreed to keep staging open."},
    {"start": 22.5, "end": 25.0, "text": "Alex will post the checklist."},
    {"start": 31.0, "end": 34.0, "text": "Maybe we should add a second reviewer."}
  ]
}
```

```bash
jq -er '
  .segments
  | if type != "array" or length == 0 then error("No timestamped segments") else .[] end
  | [.start, .end, .text] | @tsv
' transcript.json > evidence.tsv
```

For the fixture, the first row contains `14.2`, `17`, and `We agreed to keep staging open.`, separated by tabs. The extraction step does not decide what belongs in the minutes. Use the rows to draft a record like this one:

| Type | Draft entry | Owner | Due date | Audio offset |
|---|---|---|---|---|
| Decision | Keep staging open | — | — | 14.2 s |
| Action | Post the checklist | Alex (verify) | Pending confirmation | 22.5 s |
| Open question | Add a second reviewer? | — | — | 31.0 s |

## 4. Review before publishing

Have the meeting host replay each cited segment and confirm names, numbers, decision wording, owners, and dates. Do not infer a deadline from the meeting date or a person's identity from a voice alone. Keep unconfirmed rows pending. Only sync approved actions to your task tracker; for repeated syncs, use a stable meeting ID and action ID to prevent duplicate tasks. Store audio and transcripts under access and retention rules appropriate to the meeting.

## Common failures

| Symptom | What to do |
|---|---|
| `400` or no segments | Check that the request sends a multipart `file` and that the model and format match the timestamp settings. Don't treat an error response as a transcript. |
| `401` or `403` | Check the key, API access, and credits as applicable. Do not paste the key into logs or issues. |
| `413` | Compress or split the recording under the per-file limit; retain each clip's offset. |
| `429` | Back off before making another live request; cap retries. |
| Overlapping speech or a disputed name/date | Replay the source or consult separate audio tracks if available. Leave the item unconfirmed when the evidence is unclear. |

## Sources

- [Ace Data Cloud: Automating Meeting Notes — From Recording to Reviewed Actions](https://platform.acedata.cloud/blog/enterprise-meeting-records-automation-workflow?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=meeting_notes_pipeline_readme_source_blog) — source workflow.
- [Ace Data Cloud: OpenAI Transcriptions API documentation](https://platform.acedata.cloud/documents/openai-audio-transcriptions?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=meeting_notes_pipeline_readme_docs) — multipart fields, model/format combinations, size limit, and errors.
