---
title: "2027 Agents’ Space Odyssey: The Year We Take Superintelligence into Outer Space via Recursive Self-Improvement"
# 18 authors; the list is abbreviated as in the CV. In the paper, four more core contributors
# (listed alphabetically) come between Yingtao Luo and Zelong Xu.
authors:
  - Prince Zizhuang Wang
  - Chaorui Yao
  - Xiaolin Zhou
  - Yuding Wang
  - Yingtao Luo
  - Zelong Xu
  - "…"
  - Yue Zhao
  - Xiyang Hu
  - Shuli Jiang
authorCount: 18
equalContribution:
  - Prince Zizhuang Wang
  - Chaorui Yao
  - Xiaolin Zhou
  - Yuding Wang
  - Yingtao Luo
# An unpublished manuscript: no public copy to link.
status: manuscript
year: 2026
order: 7
summary: "A simulator, a self-improvement pipeline that needs no hardware resets, and 52 closed-loop spaceflight missions for autonomous agents, graded by coupled physics and hidden stress runs."
image: ./figures/2026-space-odyssey.png
imageAlt: "Overview of 2027 Agents’ Space Odyssey: example missions from orbital servicing to a lunar lander; onboard views and sensor state feed the three-stage Ref2Sim2Ref-RSI pipeline, which acts through executable skills and is graded inside the AstroSim simulator; four panels summarize the results of each component."
---

Existing benchmarks and self-improvement loops for embodied AI focus on terrestrial robots with continuous communication, static workspaces, and repeatable physical hardware resets. Space operations break all three assumptions: ground contact is confined to brief visibility passes with light-time delay, robotic motions rotate their host spacecraft and send unlatched hardware into orbital drift, and deployed vehicles cannot be reset after failure. We introduce 2027 Agents’ Space Odyssey, an open scientific stack for developing and evaluating autonomous spaceflight agents. It unites three components: AstroSim, a dual-scale multi-physics simulator coupling orbital mechanics, free-floating robotic contact, planetary terramechanics, coupled vehicle physics, and OpenUSD space optics across 200 space embodiments and 120 planetary terrains and orbital targets; Ref2Sim2Ref-RSI, a three-stage reference-grounded Sim2Real2Sim pipeline that anchors simulator refinement to frozen aerospace benchmarks, distills closed-loop trajectories into contract-checked executable skills under whole-body safety monitoring while keeping model weights fixed, and compiles real-time onboard student policies behind a strict train–evaluation firewall; and Space-Odyssey-Bench, 52 closed-loop civil spaceflight missions across six domains graded strictly through coupled physics and hidden stress runs. Experiments demonstrate that reference-anchored calibration preserves policy rankings and catches simulator tampering, distilled skills and lightweight onboard controllers transfer zero-shot to unseen orbital variations without safety violations, and preliminary frontier evaluations reveal a sharp gap between nominal reasoning and reliable execution under hidden flight dispersions, microgravity recoil, and light-time latency.
