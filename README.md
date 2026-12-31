# Rahul Selvaraj

**Senior AI engineer in Taiwan. I build multi-agent systems and put them into production.**

AI Engineer II at [BizLink](https://www.bizlinktech.com/), working on agent orchestration on Google Cloud. Before that, four years building AI for medical devices.

[Portfolio](https://laihu08.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/rahul-selvaraj) · [Email](mailto:srahul.pk98@gmail.com)

## What I'm building: an agent team that fixes open-source bugs

I designed and run a team of five AI agents that finds real bugs in open-source projects, fixes them, and follows each pull request through review.

| Agent | Job |
|---|---|
| Scout | Finds an issue, checks the project's contribution rules, and makes sure nobody else is already fixing it |
| Engineer | Reproduces the bug, writes the fix and a regression test |
| Reviewer | Re-runs the tests independently and can send the work back |
| Publisher | Opens the pull request, only after the Reviewer approves |
| Monitor | Watches CI and maintainer feedback, and starts follow-up work |

**Results, October to December 2026:** 33 pull requests landed and 3 were closed without landing. AI assistance is disclosed in the pull requests.

What I've learned: agents sometimes report work as done when it isn't. Independent review and checking the actual commit matter more than a better prompt.

## Selected fixes

| Project | What was wrong | Fix |
|---|---|---|
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | Krea-2 used a number format that can be slow on older NVIDIA GPUs | [Use float16 on those GPUs](https://github.com/invoke-ai/InvokeAI/pull/10531) |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | Image downloads could get around the allowed-address check | [Send them through the guarded session](https://github.com/invoke-ai/InvokeAI/pull/10264) |
| [supervision](https://github.com/roboflow/supervision) | Boxes and labels were invisible on transparent images | [Write the alpha channel too](https://github.com/roboflow/supervision/pull/3033) |
| [DeepTutor](https://github.com/HKUDS/DeepTutor) | Opening one page could block the whole server | [Move the slow work off the event loop](https://github.com/HKUDS/DeepTutor/pull/3376) |
| [OpenLIT](https://github.com/openlit/openlit) | Successful Prem AI calls were recorded as errors | [Read the new response type correctly](https://github.com/openlit/openlit/pull/1942) |
| [T3 Code](https://github.com/pingdotgg/t3code) | Some pull requests were re-read every minute, forever | [Only accept a matching address](https://github.com/pingdotgg/t3code/pull/67382) |

[All contributions →](CONTRIBUTIONS.md)

## Projects

- **[Retake](https://github.com/Laihu08/retake)**: recover a coding agent's last good checkpoint in a separate worktree, without touching your current files.
- **[ProofPR](https://github.com/Laihu08/ProofPR)**: compare test reports from before and after a change, to show that a fix works and broke nothing.

## Experience

**AI Engineer II, BizLink** · Aug 2025 – present
- Built a multi-agent orchestration system for internal automation, from architecture to production on GCP.
- Integrated language and vision models into real-time industrial workflows on Vertex AI.

**Senior Software Engineer, [Karma Medical Products](https://www.karmamedical.com/)** · Oct 2021 – Jul 2025
- Built AI posture detection and pressure alerts from embedded sensor data.
- Automated actuator and sensor testing, cutting manual QA time by 90%.
- Co-inventor on two international patent applications (US, Europe, Taiwan, India).
- Contributed to a product that won a 2025 Taiwan Excellence Award.

**M.Sc. Electrical Engineering (ML/AI), National Chung Cheng University** · 2019 – 2021
- Thesis on self-supervised depth completion for 3D object detection.

**Mostly working with:** Python, PyTorch, LangGraph, Vertex AI, Docker, Kubernetes, FastAPI
