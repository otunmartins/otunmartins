![Martins Otun — I build AI systems for scientific discovery](banner.png)

I’m a pharmacist by training, a software engineer and the founder of Algonix AI in Scotland. I build infrastructure that lets AI agents run molecular simulations, keep a record of each result and choose what to test next.

## Biologix in action

[Try Biologix](https://studio.biologix.app/) · [Explore the source](https://github.com/otunmartins/biologix-platform) · [Read the preprint](https://arxiv.org/abs/2605.18831)

[![Watch a Biologix discovery session](https://raw.githubusercontent.com/otunmartins/biologix-platform/main/docs/assets/product_demo.gif)](https://github.com/otunmartins/biologix-platform/blob/main/docs/assets/product_use.mp4)

Biologix proposes polymers for a target protein and uses molecular simulations to guide the next proposal. A failed packing attempt is useful evidence too. In one benchmark it explored **105 distinct candidates in 122 evaluations**. Across 20 independent molecular packings per lead, its leading candidate had a **26% more negative mean simulated interaction energy** than the reinforcement learning lead.

<details>
<summary><strong>Inside the discovery architecture</strong></summary>

![Discovery agent, polymer design, screening routes and persistent run record](workflow.png)

Researchers can run OpenMM immediately or defer simulation until they have a shortlist. A session record keeps the candidate history and checkpoints together so an interrupted run can resume.

</details>

## Selected projects

| Project | What to look for |
| --- | --- |
| [Biologix 2.0](https://github.com/otunmartins/biologix-2.0) | Scientific workflow infrastructure that tracks the evidence behind each result. |
| [LinkerMind](https://github.com/otunmartins/LinkerMind) | A two-branch classifier that brings molecular fingerprints and chemical descriptors together for antibody–drug conjugate linker design. |
| [FridgeFreeNet](https://github.com/otunmartins/FRIDGEFREENET) | The active-learning workflow for insulin-delivery materials that laid the foundation for Biologix. |

I’m interested in working with scientific software engineers and formulation scientists taking computational leads into the lab.

[Algonix AI](https://algonix.co.uk/) · [LinkedIn](https://www.linkedin.com/in/otun-martins/)
