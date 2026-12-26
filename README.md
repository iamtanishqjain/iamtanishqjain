<table width="100%">
<tr>
<td align="left">
<strong>Backend & distributed systems.</strong> Finding bugs in infrastructure other people depend on.
</td>
<td align="right">
<a href="https://www.linkedin.com/in/tanishq-jain-660b5336a/">LinkedIn</a> ·
<a href="https://x.com/imtanishqjain">X</a> ·
<a href="mailto:tanishqjain7014@gmail.com">Email</a>
</td>
</tr>
</table>

I work on **Kubernetes schedulers, AI inference gateways and cloud-native tooling**, mostly on the parts that fail quietly.

▸ **Member** · **[Volcano](https://github.com/volcano-sh)** · CNCF batch scheduling for Kubernetes · credited in the [v1.16.0](https://volcano.sh/blog/volcano-1.16.0-release/)<br/>
▸ **Contributor** · **[Kthena](https://github.com/volcano-sh/kthena)** · CNCF · LLM inference gateway: router auth, autoscaling, workqueue retries, pod lifecycle, access logging<br/>
▸ **Contributor** · **[Music Blocks](https://github.com/sugarlabs/musicblocks)** · Sugar Labs · ABC, LilyPond and MusicXML export, block runtime<br/>
▸ **Contributor** · **[RUXAILAB](https://github.com/ruxailab/RUXAILAB)** · open source usability testing platform<br/>
▸ **Contributor** · **[CircuitVerse](https://github.com/CircuitVerse/cv-frontend-vue)** · digital logic simulator used in classrooms worldwide<br/>
▸ **[75+ merged pull requests](https://github.com/search?q=author%3Aiamtanishqjain+is%3Apr+is%3Amerged&type=pullrequests)** across CNCF projects and other organizations<br/>
▸ **[90+ issues filed](https://github.com/search?q=author%3Aiamtanishqjain+is%3Aissue&type=issues)** · most of what I fix, I found first<br/>
▸ **GSoC 2026 evaluation task, CERN HumanAI** · speech transcription and scoring for second-language research<br/>
▸ **Amazon ML Summer School 2026** · shortlisted from 130,000+ applicants<br/>

Currently deep in **Volcano** and **Kthena**.

### Selected Fixes

| | |
|---|---|
| [kthena#2203](https://github.com/volcano-sh/kthena/pull/2203) | A group with an unresolvable role was invisible to the bootstrap seed budget, so another cold group got admitted beside it. |
| [kthena#2150](https://github.com/volcano-sh/kthena/pull/2150) | SGLang metrics kept only the last series, so a multi-rank pod reported one rank's load as its total. |
| [kthena#2064](https://github.com/volcano-sh/kthena/pull/2064) | The controller deleted a Pod while kubelet was still retrying its init container, restarting a model download from zero. |
| [kthena#1831](https://github.com/volcano-sh/kthena/pull/1831) | An unset `auth.issuer` silently rejected every token the router was given. |
| [kthena#1788](https://github.com/volcano-sh/kthena/pull/1788) | Retry count never reset on success, so one flaky sync permanently shrank the budget. |
| [volcano#6042](https://github.com/volcano-sh/volcano/pull/6042) | A jobflow whose jobs finished before the first sync stayed `Running` forever. |

The recurring shape: **nothing crashes.** A count or a status is quietly wrong, and often nothing comes along to correct it.

### Projects

▸ **[AutoEIT](https://github.com/iamtanishqjain/AutoEIT)** · speech transcription and scoring for Spanish Elicited Imitation Tests · `Whisper` `NLP`<br/>
▸ **[Mini Onyx](https://github.com/iamtanishqjain/mini-onyx)** · fully offline RAG platform, custom vector store, local Llama 3 · `FastAPI` `Ollama` `Docker`<br/>
▸ **[Legal Compliance AI](https://github.com/iamtanishqjain/legal-compliance-ai)** · labour-law risk screening for employment contracts · `MiniLM` `FastAPI` `Docker`<br/>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/iamtanishqjain/iamtanishqjain/main/profile-summary-card-output/github_dark/3-stats.svg" />
  <img width="48%" align="left" alt="GitHub stats" src="https://raw.githubusercontent.com/iamtanishqjain/iamtanishqjain/main/profile-summary-card-output/github/3-stats.svg" />
</picture>
<img width="48%" alt="Contribution streak" src="https://streak-stats.demolab.com/?user=iamtanishqjain&hide_border=true&stroke=26d0ce&ring=26d0ce&fire=1a2980&currStreakLabel=26d0ce&background=0d1117" />
