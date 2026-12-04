+++
title = "Agents and World Models in Health"
weight = 50

publications = [
  "Pan, J., Jian, B., Hager, P., Zhang, Y., Liu, C., Jungmann, F., Li, H. B., Canisius, J., You, C., Wu, J., Zhu, J., Liu, F., Liu, Y., Bubeck, N., Knolle, M., Chen, C., Wachinger, C., Gong, Z., Ouyang, C., Kaissis, G., Wiestler, B., & Rueckert, D. (2026). [Addressing Benchmarking Gaps in Large Language Models for Health and Medicine with Dynamic Red-Teaming](https://www.nature.com/articles/s44360-026-00152-8). *Nature Health*.",
  "Wu, J., Zhu, J., Liu, F., Hu, M., & Pan, J. (2026). [J-CoT: Chain-of-Thought in J-Space](https://arxiv.org/abs/2607.21981). Preprint, arXiv:2607.21981.",
  "Pan, J., Shen, W., Li, J., Canisius, J., Bitzer, F., Roßmüller, P., Yang, J., Kreutzinger, V., Rueckert, D., & Wiestler, B. (2026). [DDX-TRACE: A Benchmark for Medical Diagnostic Trajectories in VLMs](https://arxiv.org/abs/2605.23629). Preprint, arXiv:2605.23629.",
  "Shen, W., Shen, C., Hu, Y., Liu, C., Wu, J., Zhu, J., Han, X., Li, Z., Wu, J., Xu, M., Xu, D., Jin, Y., Wiestler, B., Rueckert, D., & Pan, J. (2026). [MedOpenClaw and MedFlowBench: Auditing Medical Agents in Full-Study Workflows](https://arxiv.org/abs/2603.24649). Preprint, arXiv:2603.24649.",
  "Shen, C., Shen, W., Susetzky, T., Chen, C., Li, J., Liu, Y., Zhang, X., Gong, Z., Rueckert, D., & Pan, J. (2026). [RealICU: Do LLM Agents Understand Long-Context ICU Data? A Benchmark Beyond Behavior Imitation](https://arxiv.org/abs/2605.13542). Preprint, arXiv:2605.13542.",
  "Pan, J., Liu, C., Wu, J., Liu, F., Zhu, J., Li, H. B., Chen, C., Ouyang, C., & Rueckert, D. (2025). [MedVLM-R1: Incentivizing Medical Reasoning Capability of Vision-Language Models (VLMs) via Reinforcement Learning](https://arxiv.org/abs/2502.19634). *MICCAI*.",
  "Jian, B., Pan, J., Li, Y., Bongratz, F., Li, R., Rueckert, D., Wiestler, B., & Wachinger, C. (2026). [TimeFlow: Temporal Conditioning for Longitudinal Brain MRI Registration and Aging Analysis](https://arxiv.org/abs/2501.08667). *IEEE Transactions on Medical Imaging*.",
  "Zhang, Y., Hager, P., Liu, C., Shit, S., Chen, C., Rueckert, D., & Pan, J. (2025). [Towards Cardiac MRI Foundation Models: Comprehensive Visual-Tabular Representations for Whole-Heart Assessment and Beyond](https://arxiv.org/abs/2504.13037). *Medical Image Analysis, 106*, 103756.",
]

# iStock 2229247291 (doctor with a laptop reviewing patient data with AI).
# Until the licensed file is at assets/images/agents.jpg, the figure below
# stands in on the tile.
[card]
  image = "images/agents.jpg"
  alt = "A doctor at a laptop reviewing patient health data with AI"

[[leads]]
  name = "Jiazhen Pan"
  url = "/author/jiazhen-pan/"

[[figures]]
  file = "figure.png"
  focus = "center"
  alt = "Two complementary research directions: LLMs and agents for medicine and healthcare, and biomedical world models."
  caption = "AI agents support medical reasoning and clinical workflows; biomedical world models aim to simulate biological systems and their responses to interventions."
+++

Our group develops AI methods for medicine and healthcare along two complementary directions: advancing large language models and AI agents for medical applications, and building biomedical world models to understand biological systems and predict their responses to interventions.

### LLMs and agents for medicine and healthcare

We investigate how large language models and multimodal models can support medical reasoning, patient interaction, and clinical workflows. Our research focuses on systems that integrate medical images, clinical records, and biomedical knowledge, gather relevant evidence, and use specialised tools to complete complex tasks. We explore reinforcement learning, reasoning, and agent collaboration to improve their capabilities, with applications including medical dialogue, imaging analysis, and clinical decision support. We also develop benchmarks and auditing methods to assess their reliability in realistic healthcare settings.

### Biomedical world models

Our long-term goal is to build models that capture how biological systems evolve and respond to interventions. We aim to combine multimodal biomedical data, biological knowledge, and mechanistic and learned models to connect processes across cells, organs, and patients. This includes exploring digital organisms in which agents coordinate specialised models for simulation and scientific investigation. Potential applications include studying disease progression, comparing candidate interventions, and guiding experiments. A central research question is how to establish when these predictions are sufficiently supported by evidence for their intended use.

Across both directions, we emphasise rigorous evaluation, uncertainty, and clinical relevance. Our aim is to develop AI systems that support clinicians and researchers, with capabilities and limitations that can be clearly assessed.
