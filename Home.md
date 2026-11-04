# OpenShift Games

**Learn Red Hat OpenShift by playing — a 3D OpenShift 4.22 cluster simulator built for the EX280 exam.**

OpenShift Games puts a real OpenShift platform model in your browser: type `oc` commands, deploy with
S2I builds, expose Routes, configure SCCs, RBAC and quotas, then investigate and fix production
incidents. No install, no signup, no build step — everything runs client-side.

- **Play:** <https://shifting.pro>
- **Source:** <https://github.com/G-man3207/openshiftgames>
- **Draw:** <https://shifting.pro/draw> — a 3D architecture whiteboard for OpenShift
- **Target:** OpenShift Container Platform **4.22** (Kubernetes 1.35, CRI-O) · exam **EX280V422**

## What's in the game

| Mode | What you do |
|---|---|
| **Campaign** | 20 levels in 5 chapters, from your first Project to a full production platform, each mapped to EX280 objectives. |
| **Timed labs** | 12 scored scenarios against the clock: three-tier app, CrashLoopBackOff, edge TLS Routes, Kustomize overlays, SCCs, Operators, an EX280 speed run. |
| **Sandbox** | Free build; the Architecture Advisor scores the platform you design 0–100. |
| **Chaos mode** | An endless stream of incidents; keep the platform available for as long as you can. |
| **EX280 Prep** | The objective tracker, quick labs, cheat sheet and readiness verdict. |
| **OpenShift Draw** | A 3D whiteboard: drag OpenShift resources, draw connections, export YAML. |

## Study here

- **[EX280 Study Guide](EX280-Study-Guide)** — what the exam expects, version-sensitive facts, a
  12-session plan, common traps and what not to over-study.
- **[EX280 Prep mode](Exam-Prep)** — how the in-app tracker works, the quick labs, and the full
  objective → campaign level / timed lab matrix.

## Engineering documentation

The build contracts and provenance stay in the repository:

- [Architecture map](https://github.com/G-man3207/openshiftgames/blob/main/docs/architecture-map.md)
- [Conversion spec](https://github.com/G-man3207/openshiftgames/blob/main/docs/CONVERSION-SPEC.md)
- [The declarative engine](https://github.com/G-man3207/openshiftgames/blob/main/docs/declarative-engine.md)
- [Research notes](https://github.com/G-man3207/openshiftgames/tree/main/docs/research)
- [Verification report](https://github.com/G-man3207/openshiftgames/blob/main/docs/verification-report.md)

## Attribution

OpenShift Games is a derivative work of **K8s Games** by Rohit
([github.com/rohitg00/k8sgames](https://github.com/rohitg00/k8sgames)), used under the Apache License 2.0.
It is an unofficial study project, not affiliated with or endorsed by Red Hat. OpenShift and Red Hat are
trademarks of Red Hat, Inc. Kubernetes is a trademark of The Linux Foundation.
