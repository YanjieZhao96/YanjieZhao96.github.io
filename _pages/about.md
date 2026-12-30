---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>
# 🎃 About Me

I completed my PhD at [Monash University](https://www.monash.edu/) in September 2023, where I was supervised by [Prof. Li Li](https://lilicoding.github.io/) and [Prof. John Grundy](https://sites.google.com/site/johncgrundy/). Prior to that, I obtained my Bachelor's degree from [Beijing University of Posts and Telecommunications](https://www.bupt.edu.cn/) in 2019, where I was advised by [Prof. Haoyu Wang](https://howiepku.github.io/).

In March 2024, I joined the School of Cyber Science and Engineering, [Huazhong University of Science and Technology](https://hust.edu.cn/), where my collaborating supervisor is [Prof. Haoyu Wang](https://howiepku.github.io/).

My research operates at the intersection of Large Language Models (LLMs), Software Engineering, and Software Security, with a focus on building intelligent tools that automate and secure the software lifecycle, emphasizing **vulnerability discovery in complex cross-platform and cross-language ecosystems**. My ultimate goal is to create a more unified, efficient, and secure software development paradigm.

If you would like to reach me, please send an email to <a href="mailto:yanjie_zhao@hust.edu.cn">yanjie_zhao@hust.edu.cn</a>.


# 🎉 News
- 🔝 **Excited to announce the 3rd International Workshop on Large Language Model Supply Chain Analysis ([LLMSC 2027](https://llmsc.github.io/)), co-located with [@ICSE 2027](https://conf.researchr.org/home/icse-2027)! Join us in Dublin, Ireland.**
- **Excited to announce the 2nd International Workshop on Large Language Model Supply Chain Analysis ([LLMSC 2026](https://llmsc.github.io/archive/26/)), co-located with [@FSE 2026](https://conf.researchr.org/home/fse-2026)! Join us in Montreal, Canada.**
- **Excited to announce the 1st International Workshop on Large Language Model Supply Chain Analysis ([LLMSC 2025](https://llmsc.github.io/archive/25/)), co-located with [@ISSTA 2025](https://conf.researchr.org/home/issta-2025)! Join us in Trondheim, Norway.**
- **Excited to announce the 1st International Workshop on LLM App Store Analysis ([LLMapp 2025](https://llmappworkshop.github.io/)), co-located with [@FSE 2025](https://conf.researchr.org/home/fse-2025)! Join us in Trondheim, Norway.**


# ⭐ Selected Publications


The complete list is in [Full Publications](#-full-publications).



## 🔐 Software Security & Vulnerability Discovery

*Finding and explaining exploitable flaws in software systems, and building the analyses and fuzzers that uncover them.*

<div class="paper-box">
  <div class="paper-box-image">
    <div>
      <div class="badge">Vulnerability Reasoning</div>
      <img src="images/selected/beyond-true-false.png" alt="Beyond True or False teaser figure" width="100%">
    </div>
  </div>
  <div class="paper-box-text">
    <p><a href="https://arxiv.org/abs/2602.06687"><strong>Beyond True or False: Why You Can’t Trust the Reasoning in LLM-Generated Vulnerability Reports</strong></a><br>
    Li Lu, <strong>Yanjie Zhao</strong>📧, Hongzhou Rao, Kechi Zhang, Zhou Yang, Haoyu Wang</p>
    <p><em>ICSE 2027</em> · <a href="https://arxiv.org/abs/2602.06687">📄 Paper</a></p>
    <ul>
      <li>Finds that 30.3% of correct LLM vulnerability verdicts still rest on hallucinated or causally flawed reasoning. Builds a reasoning-level benchmark over 149 CWE types, identifies 12 failure modes across 10 LLMs, and proposes <strong>DagVul</strong>, DAG-structured reasoning trained with verifiable-reward RL.</li>
    </ul>
  </div>
</div>

<div class="paper-box">
  <div class="paper-box-image">
    <div>
      <div class="badge">Mobile Security</div>
      <img src="images/selected/shadowuser.png" alt="ShadowUser teaser figure" width="100%">
    </div>
  </div>
  <div class="paper-box-text">
    <p><a href=""><strong>ShadowUser: Demystifying Cross-User Isolation Vulnerabilities in Android's Privileged System Components</strong></a><br>
    <strong>Yanjie Zhao</strong>, Sheng Cao, Songzhou Shi, Hao Zhou, Haoyu Wang</p>
    <p><em>NDSS 2027</em> · <a href="">📄 Paper</a></p>
    <ul>
        <li>Characterizes how missing caller-to-user binding and parser mismatches across exported components, Binder IPC, and persisted registries break Android's multi-user isolation. Introduces <strong>ShadowScan</strong>, pairing static carrier-propagation analysis with agentic LLM reasoning to resolve non-local reachability and missing guards.</li>
    </ul>
  </div>
</div>

<div class="paper-box">
  <div class="paper-box-image">
    <div>
      <div class="badge">Fuzz Driver Generation</div>
      <img src="images/selected/ckgfuzzer.png" alt="CKGFuzzer teaser figure" width="100%">
    </div>
  </div>
  <div class="paper-box-text">
    <p><a href="https://arxiv.org/abs/2411.11532"><strong>CKGFuzzer: LLM-Based Fuzz Driver Generation Enhanced By Code Knowledge Graph</strong></a><br>
    Hanxiang Xu, Wei Ma, Ting Zhou, <strong>Yanjie Zhao</strong>📧, Kai Chen, Qiang Hu, Yang Liu, Haoyu Wang</p>
    <p><em>ICSE 2025, Industry Challenge Track</em> · <span style="color:#c00">🏅 ACM SIGSOFT Distinguished Paper Award</span> · <a href="https://arxiv.org/abs/2411.11532">📄 Paper</a></p>
    <ul>
      <li>Treats fuzz-driver generation as code generation: an LLM agent grounded in an interprocedural code knowledge graph synthesizes drivers, repairs compilation errors, inspects crash reports, and generates input seeds inside the fuzzing loop.</li>
    </ul>
  </div>
</div>

## 🛠️ Software Engineering & Intelligent Tooling

*Understanding, evaluating, and automating the tools developers and researchers rely on.*

<div class="paper-box">
  <div class="paper-box-image">
    <div>
      <div class="badge">Program Analysis</div>
      <img src="images/selected/taint-analyzers.png" alt="Static taint analyzers teaser figure" width="100%">
    </div>
  </div>
  <div class="paper-box-text">
    <p><a href="https://dl.acm.org/doi/abs/10.1145/3849705"><strong>“Wait, My Tool Can’t Do That?” A Fine-Grained Capability Study of Modern Static Taint Analyzers</strong></a><br>
    <strong>Yanjie Zhao</strong>, Shenao Wang, Jian Zhao, Junjie He, Kan Yu, Yayi Wang, Lizhong Bian, Yan Cheng, Haoyu Wang</p>
    <p><em>ACM TOSEM 2026</em> · <a href="https://dl.acm.org/doi/abs/10.1145/3849705">📄 Paper</a></p>
    <ul>
      <li>Introduces an 844-pair, 16-dimension benchmark across Python, Go, Java, and JavaScript that pinpoints which language constructs defeat static taint analyzers. Across 8 static taint analyzers in 14 tool-language settings, the best pair pass rate is only 61.7%, exposing recurring gaps in field/element precision, path feasibility, concurrency, and alias modeling.</li>
    </ul>
  </div>
</div>

<div class="paper-box">
  <div class="paper-box-image">
    <div>
      <div class="badge">Artifact Evaluation</div>
      <img src="images/selected/artifact-eval.png" alt="Rubric-driven artifact evaluation teaser figure" width="100%">
    </div>
  </div>
  <div class="paper-box-text">
    <p><a href="https://arxiv.org/abs/2602.02235"><strong>Beyond Running Code: Rubric-Driven Agentic Artifact Evaluation</strong></a><br>
    Zhaonan Wu, <strong>Yanjie Zhao</strong>📧, Zhenpeng Chen, Zheng Wang, Haoyu Wang</p>
    <p><em>ICSE 2027</em> · <a href="https://arxiv.org/abs/2602.02235">📄 Paper</a></p>
    <ul>
      <li>Reframes artifact evaluation from “does the artifact run?” to whether it actually meets the badge criteria: <strong>ArtifactGuide</strong> encodes ACM policy, expert practice, and artifact validation into a structured rubric, while <strong>ArtifactCopilot</strong> acts as an agent that collects evidence for each rubric item and produces badge decisions with a review report.</li>
    </ul>
  </div>
</div>

<div class="paper-box">
  <div class="paper-box-image">
    <div>
      <div class="badge">UI Code Generation</div>
      <img src="images/selected/declarui.png" alt="DeclarUI teaser figure" width="100%">
    </div>
  </div>
  <div class="paper-box-text">
    <p><a href="https://arxiv.org/abs/2409.11667"><strong>DeclarUI: Bridging Design and Development with Automated Declarative UI Code Generation</strong></a><br>
    Ting Zhou*, <strong>Yanjie Zhao</strong>*, Xinyi Hou, Xiaoyu Sun, Kai Chen, Haoyu Wang</p>
    <p><em>FSE 2025</em> · <a href="https://arxiv.org/abs/2409.11667">📄 Paper</a></p>
    <ul>
      <li>Turns UI mockups into declarative code by combining component segmentation, multimodal LLMs, and compiler-feedback-driven repair, with Page Transition Graphs to capture inter-page navigation. Evaluated on React Native, DeclarUI achieves 96.8% PTG coverage and 98% compilation success; its approach also generalizes to Flutter and ArkUI.</li>
   </ul>
  </div>
</div>


<p><small>For a broader map of this space, see <a href="https://dl.acm.org/doi/10.1145/3695988">Large Language Models for Software Engineering: A Systematic Literature Review</a> (<span style="color:#c00">🚀 3k+ Citations</span>).</small></p>



# 📝 Full Publications

***( \* Equal Contribution, 📧 Corresponding Author )***

## <span style="color:grey">2027</span>


- **Yanjie Zhao**, Sheng Cao, Songzhou Shi, Hao Zhou, Haoyu Wang. "ShadowUser: Demystifying Cross-User Isolation Vulnerabilities in Android's Privileged System Components." *NDSS 2027*.
- **Yanjie Zhao**, Zheng Wang, Jiale Wu, Bohan Liu, Zhuorao Yang, Haoyu Wang. "Demystifying LLM-Mediated Browser Exploitation: From Prompts to Remote Code Execution." *USENIX Security 2027*.
- Li Lu, **Yanjie Zhao📧**, Hongzhou Rao, Kechi Zhang, Zhou Yang, Haoyu Wang. "Beyond True or False: Why You Can't Trust the Reasoning in LLM-Generated Vulnerability Reports." *ICSE 2027*. [📑](https://arxiv.org/abs/2602.06687)
- Zhaonan Wu, **Yanjie Zhao📧**, Zhenpeng Chen, Zheng Wang, Haoyu Wang. "Beyond Running Code: Rubric-Driven Agentic Artifact Evaluation." *ICSE 2027*. [📑](https://arxiv.org/abs/2602.02235)
- Junjie He, Shenao Wang, Xinyi Hou, **Yanjie Zhao**, Zhao Liu, Quanchen Zou, Xiangzheng Zhang, Haoyu Wang. "AgentScan: Detecting Agentic Prompt Injection Chains in LLM  Agent Programs." *ICSE 2027*.
- Zhaoyang Chen, **Yanjie Zhao📧**, Haoyu Wang. "SDCGen: Fail-Fast Black-Box Detection of Silent Data Corruption in AI Accelerators." *ICSE 2027, Industry Challenge Track*.

## <span style="color:grey">2026</span>

- **Yanjie Zhao**, Zhiyuan Yang, Weimin Cheng, Sheng Cao, Hao Zhou, Haoyu Wang. "Demystifying GhostTap: Breaking Android Tapjacking Defenses by Exploiting State Inconsistencies." *ACM CCS 2026*. [📑](https://doi.org/10.1145/3830454.3832567) [🌐](https://ghosttap-android.github.io/)
- **Yanjie Zhao**, Shenao Wang, Jian Zhao, Junjie He, Kan Yu, Yayi Wang, Lizhong Bian, Yan Cheng, Haoyu Wang. "‘Wait, My Tool Can't Do That?’ A Fine-Grained Capability Study of Modern Static Taint Analyzers." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2026*. [📑](https://dl.acm.org/doi/abs/10.1145/3849705)
- Sheng Cao, Hao Zhou, **Yanjie Zhao**, Tianming Liu, Songzhou Shi, Haoyu Wang. "One Resource to Break Them All: Exploiting Malformed Resources for Permanent Denial-of-Service in Android." *ACM CCS 2026*.
- Qiang Ke, **Yanjie Zhao📧**, Hongjin Leng, Shengming Zhao, Haoyu Wang. "Not All RAGs Are Created Equal: A Component-Wise Empirical Study for Software Engineering Tasks." *FSE 2026*. [📑](https://arxiv.org/abs/2605.14503)
- Shenao Wang, Zhao Liu, **Yanjie Zhao**, Quanchen Zou, Haoyu Wang. "VDBFuzz: Understanding and Detecting Crash Bugs in Vector Database Management Systems." *ICSE 2026*. 
- Junjie He, Shenao Wang, **Yanjie Zhao**, Xinyi Hou, Zhao Liu, Quanchen Zou, Haoyu Wang. "TaintP2X: Detecting Taint-Style Prompt-to-Anything Injection Vulnerabilities in LLM-Integrated Applications." *ICSE 2026*. 
- Zhihao Lin, Wei Ma, Mingyi Zhou, **Yanjie Zhao**, Haoyu Wang, Yang Liu, Jun Wang, Li Li. "MazeBreaker: Multi-Agent Reinforcement Learning for Dynamic Jailbreaking of LLM Security Defenses." *ICSE 2026*. 
- Minghui Long\*, **Yanjie Zhao\***, Haoyu Wang. "LogicHunter: Testing LLM Agent Frameworks with an Agentic Oracle." *ISSTA 2026*. 
- Jian Zhao, Shenao Wang, Qingyang Wu, **Yanjie Zhao📧**, Xiao Cheng, Haoyu Wang. "MalTotal: Cost-Effective and Language-Agnostic Malicious Code Poisoning Detection for Millions of Repositories." *ISSTA 2026*. 
- Shenao Wang, Junjie He, **Yanjie Zhao**, Yayi Wang, Kan Yu, Haoyu Wang. "MalSkills: Detecting Malicious Skills in the Agentic Supply Chain via Neuro-Symbolic Reasoning." *ASE 2026*. [📑](https://arxiv.org/abs/2603.27204)
- Yiyang Liu, **Yanjie Zhao📧**, Haoyu Wang. "JSTestCraft: Addressing Context Deficits in JavaScript Unit Test Generation via Agentic Multi-Level Contextual Analysis." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2026*. 
- Hanxiang Xu, **Yanjie Zhao📧**, Junqing Yu, Haoyu Wang. "HGFuzzer: Directed Greybox Fuzzing via Large Language Model." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2026*. [📑](https://arxiv.org/abs/2505.03425)
- Wuxia Bai, **Yanjie Zhao📧**, Kai Chen, Haoyu Wang. "The Promise and Pitfalls of GenAI-Powered Mobile Apps: Perspectives from User Reviews." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2026*.
- Hongzhou Rao\*, **Yanjie Zhao\***, Xinyi Hou, Shenao Wang, Haoyu Wang. "Software Engineering for Large Language Models: Research Status, Challenges and the Road Ahead." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2026*. [📑](https://arxiv.org/abs/2506.23762)
- Haonan Chen, Mingyi Zhou, **Yanjie Zhao**, Li Li. "HapFlow: The Taint Analysis Framework for OpenHarmony Apps." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2026*. 
- Jiale Wu, Tianming Liu, **Yanjie Zhao**, Haoyu Wang. "Mobile App Analysis in the New Era: Challenges and the Road Ahead." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2026*.
- Hongzhou Rao, Zikan Dong, **Yanjie Zhao📧**, Haodong Li, Haoyu Wang. "Acoda: Adversarial Code Obfuscation for Defending against LLM-based Analysis." *ICSE 2026, Industry Challenge Track*. [📑](https://arxiv.org/abs/2606.11755)
- Yayi Wang, Shenao Wang, Jian Zhao, Shaosen Shi, Ting Li, Yan Cheng, Lizhong Bian, Kan Yu, **Yanjie Zhao**, Haoyu Wang. "YASA: Scalable Multi-Language Taint Analysis on the Unified AST at Ant Group." *FSE 2026, Industry Track*. [📑](https://arxiv.org/abs/2601.17390)
- Xinyi Hou, Jiahao Han, **Yanjie Zhao**, Shenao Wang, Haoyu Wang. "Mapping the Landscape of LLM Deployment in the Wild: Prevalence, Patterns, and Perils." *SIGMETRICS 2026*. [📑](https://arxiv.org/abs/2505.02502)
- Yan Wang, Xinyi Hou, Junjun Si, **Yanjie Zhao**, Weiguo Lin, Haoyu Wang. "LaQual: An Automated Framework for LLM App Quality Evaluation." *Journal of Systems and Software (JSS), 2026*. 
- Chao Wang, Tianming Liu, **Yanjie Zhao**, Lin Zhang, Xiaoning Du, Li Li, Haoyu Wang. "The Arts and Crafts of Android Adware across a Decade." *Automated Software Engineering (ASEJ), 2026*. 
- Zirui Wan, Zhaonan Wu, Xinyi Hou, **Yanjie Zhao📧**, Pengcheng Xia, Haoyu Wang. "COMMITSUITE: A Comprehensive Benchmark for Commit Classification and Message Generation." *EASE 2026*. [📑](https://arxiv.org/abs/2605.02256)
- Li Lu, Xinyu She, Shengming Zhao, Ningke Li, **Yanjie Zhao📧**, Haoyu Wang. "VulnForge: Building Enhanced OSS Vulnerability Datasets via Uncertainty-based Patch Analysis." *Internetware 2026*. 
- Yanzhe Hu, Shenao Wang, Yuhan Tang, Tianyuan Nie, **Yanjie Zhao**, Haoyu Wang. "Unveiling Large Language Model Supply Chain: Structure, Domain, and Vulnerabilities." *Internetware 2026*. 
- Shenao Wang, **Yanjie Zhao**, Zhao Liu, Quanchen Zou, Haoyu Wang. "Demystifying LLM Supply Chain Vulnerabilities in the Wild: Distribution, Root Cause, and Real-World Impact." *Internetware 2026*. [📑](https://arxiv.org/abs/2502.12497)
- Yinglin Xie, Xinyi Hou, **Yanjie Zhao**, Shenao Wang, Kai Chen, Haoyu Wang. "Understanding Bugs in Vector Database Management Systems." *Internetware 2026*. [📑](https://arxiv.org/pdf/2506.02617)

## <span style="color:grey">2025</span>

- Xinyi Hou\*, **Yanjie Zhao\***, Haoyu Wang. "On the (In)Security of LLM App Stores." *The 46th IEEE Symposium on Security and Privacy (IEEE S&P 2025)*. [📑](https://arxiv.org/abs/2407.08422)
- Chao Wang\*, **Yanjie Zhao\***, Jiapeng Deng, Haoyu Wang. "Born with a Silver Spoon: On the (In)Security of Native Granted App Privileges in Custom Android ROMs." *The 46th IEEE Symposium on Security and Privacy (IEEE S&P 2025)*. 
- Ziwei Yan\*, **Yanjie Zhao\***, Haoyu Wang. "VoiceWukong: Benchmarking Deepfake Voice Detection." *USENIX Security 2025*. [📑](https://arxiv.org/abs/2409.06348)
- John Y. Kim, Chaoshun Zuo, **Yanjie Zhao**, Zhiqiang Lin. "AutoVR: Automated UI Exploration for Detecting Sensitive Data Flow Exposures in Virtual Reality Apps." *USENIX Security 2025*. [📑](https://www.usenix.org/conference/usenixsecurity25/presentation/kim-john)
- Sheng Cao, Hao Zhou, Songzhou Shi, **Yanjie Zhao**, Haoyu Wang. "Parcel Mismatch Demystified: Addressing a Decade-Old Security Challenge in Android." *ACM CCS 2025*. 
- Zehao Wu\*, **Yanjie Zhao\***, Haoyu Wang. "TensorGuard: Gradient-Based Model Fingerprinting for LLM Similarity Detection and Family Classification." *ASE 2025*. [📑](https://arxiv.org/abs/2506.01631)
- Miao Zhang, Shenao Wang, Guilin Zheng, **Yanjie Zhao**, Haoyu Wang. "Demystifying Cookie Sharing Risks in WebView-based Mobile App-in-app Ecosystems." *ASE 2025*. 
- Ting Zhou\*, **Yanjie Zhao\***, Xinyi Hou, Xiaoyu Sun, Kai Chen, Haoyu Wang. "DeclarUI: Bridging Design and Development with Automated Declarative UI Code Generation." *FSE 2025*. [📑](https://arxiv.org/abs/2409.11667)
- Chenxu Wang, Tianming Liu, **Yanjie Zhao**, Minghui Yang, Haoyu Wang. "LLMDroid: Enhancing Automated Mobile App GUI Testing Coverage with Large Language Model Guidance." *FSE 2025*. 
- Jiapeng Deng, Tianming Liu, **Yanjie Zhao**, Chao Wang, Lin Zhang, Haoyu Wang. "Walls Have Ears: Demystifying Notification Listener Usage in Android Apps." *ISSTA 2025*. 
- Haodong Li, Xiao Cheng, **Yanjie Zhao**, Guosheng Xu, Guoai Xu, Haoyu Wang. "Understanding Model Weaknesses: A Path to Strengthening DNN-Based Android Malware Detection." *ISSTA 2025*. 
- Xinyi Hou, **Yanjie Zhao**, Shenao Wang, Haoyu Wang. "Model Context Protocol (MCP): Landscape, Security Threats, and Future Research Directions." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2025*. [📑](https://arxiv.org/abs/2503.23278) <span style="color:#c00">🚀 **1k+ Citations**</span>
- Xinyu She, Yue Liu, **Yanjie Zhao**, Yiling He, Li Li, Chakkrit Tantithamthavorn, Zhan Qin, Haoyu Wang. "Pitfalls in Language Models for Code Intelligence: A Taxonomy and Survey." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2025*. [📑](https://arxiv.org/abs/2310.17903)
- Hanxiang Xu, Shenao Wang, Ningke Li, Kailong Wang, **Yanjie Zhao**, Kai Chen, Ting Yu, Yang Liu, Haoyu Wang. "Large Language Models for Cyber Security: A Systematic Literature Review." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2025*. [📑](https://arxiv.org/abs/2405.04760)
- Dianshu Liao, Shidong Pan, Siyuan Yang, **Yanjie Zhao**, Zhenchang Xing, Xiaoyu Sun. "A Comparative Study of Android Performance Issues in Real-world Applications and Literature." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2025*. [📑](https://arxiv.org/abs/2407.05090)
- Liu Wang, Shenao Wang, Xinyi Hou, Jian Zhao, Rongxin Wu, Qiao Xiang, **Yanjie Zhao**, Yi Wang. "大语言模型存储机制安全风险综述." *计算机研究与发展, 2025*. 
- Hanxiang Xu, Wei Ma, Ting Zhou, **Yanjie Zhao📧**, Kai Chen, Qiang Hu, Yang Liu, Haoyu Wang. "CKGFuzzer: LLM-Based Fuzz Driver Generation Enhanced By Code Knowledge Graph." *ICSE 2025, Industry Challenge Track*. [📑](https://arxiv.org/abs/2411.11532) <span style="color:#c00">🏅 **ACM SIGSOFT Distinguished Paper Award**</span>
- Hongzhou Rao, **Yanjie Zhao📧**, Wenjie Zhu, Ling Xiao, Meizhen Wang, Haoyu Wang. "CodeMorph: Mitigating Data Leakage in Large Language Model Assessment." *ICSE 2025, Industry Challenge Track*. [📑](https://arxiv.org/abs/2506.17627)
- Zhaonan Wu, **Yanjie Zhao📧**, Chen Wei📧, Zirui Wan, Yue Liu, Haoyu Wang. "CommitShield: Tracking Vulnerability Introduction and Fix in Version Control Systems." *ICSE 2025, Industry Challenge Track*. [📑](https://arxiv.org/abs/2501.03626)
- Qiang Ke, Xinyi Hou, **Yanjie Zhao📧**, Haoyu Wang. "ClauseBench: Enhancing Software License Analysis with Clause-Level Benchmarking." *ICSE 2025, Industry Challenge Track*. [📑](https://ieeexplore.ieee.org/document/11024443/)
- Jiale Wu, Jiapeng Deng, **Yanjie Zhao📧**, Li Li, Haoyu Wang. "HarmoBridge: Bridging ArkTS and C/C++ for Cross-Language Static Analysis on HarmonyOS." *ASE 2025, Industry Showcase Track*. 
- Jiayang Liu\*, **Yanjie Zhao\***, Pengcheng Xia, Haoyu Wang. "ApkArmor: Low-Cost Lightweight Anti-Decompilation Techniques for Android Apps." *ASE 2025, Industry Showcase Track*. 
- Ziluo Xue\*, **Yanjie Zhao\***, Shenao Wang, Kai Chen, Haoyu Wang. "A Characterization Study of Bugs in LLM Agent Workflow Orchestration Frameworks." *ASE 2025, Industry Showcase Track*. 
- Yinglin Xie, Xinyi Hou, **Yanjie Zhao**, Kai Chen, Haoyu Wang. "LLM App Squatting and Cloning." *FSE 2025, Industry Track*. [📑](https://arxiv.org/abs/2411.07518)
- Tianming Liu, Jiapeng Deng, **Yanjie Zhao**, Xiao Chen, Xiaoning Du, Li Li, Haoyu Wang. "Are iOS Apps Immune to Abusive Advertising Practices?" *FSE 2025, Industry Track*. 
- Dongxun Su\*, **Yanjie Zhao\***, Xinyi Hou, Shenao Wang, Haoyu Wang. "GPT Store Mining and Analysis." *Internetware 2025*. [📑](https://arxiv.org/pdf/2405.10210)
- Ningyuan Li, **Yanjie Zhao📧**, Shenao Wang, Zehao Wu, Haoyu Wang📧. "Exploring Typo Squatting Threats in the Hugging Face Ecosystem." *Internetware 2025*. 
- Wangchenlu Huang, Shenao Wang, **Yanjie Zhao**, Tianxiang Wang, Yuhao Gao, Guosheng Xu, Haoyu Wang. "Seeing is (Not) Believing: The Mirage Card Attack Targeting Online Social Networks." *Internetware 2025*. 
- **Yanjie Zhao**, Haoyu Wang. "AI Model Genome." *The 1st Workshop on Software Genomics (SWGeno'25), co-located with FSE 2025*. 

## <span style="color:grey">2024</span>

- **Yanjie Zhao**, Xinyi Hou, Shenao Wang, Haoyu Wang. "LLM App Store Analysis: A Vision and Roadmap." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2024*. [📑](https://arxiv.org/abs/2404.12737)
- Xinyi Hou\*, **Yanjie Zhao\***, Yue Liu, Zhou Yang, Kailong Wang, Li Li, Xiapu Luo, David Lo, John Grundy, Haoyu Wang. "Large Language Models for Software Engineering: A Systematic Literature Review." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2024*. [📑](https://arxiv.org/abs/2308.10620) <span style="color:#c00">🚀 **3k+ Citations**</span>
- Shenao Wang, **Yanjie Zhao**, Xinyi Hou, Haoyu Wang. "Large Language Model Supply Chain: A Research Agenda." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2024*. [📑](https://arxiv.org/abs/2404.12736)
- Daihang Chen, Yonghui Liu, Mingyi Zhou, **Yanjie Zhao**, Haoyu Wang, Shuai Wang, Xiao Chen, Tegawendé F. Bissyandé, Jacques Klein, Li Li. "LLM for Mobile: An Initial Roadmap." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2024*. [📑](https://arxiv.org/abs/2407.06573)
- Xinyu She\*, **Yanjie Zhao\***, Haoyu Wang. "WaDec: Decompiling WebAssembly Using Large Language Model." *ASE 2024*. [📑](https://arxiv.org/abs/2406.11346)
- Jian Zhao, Shenao Wang, **Yanjie Zhao📧**, Xinyi Hou, Kailong Wang, Peiming Gao, Yuanchao Zhang, Chen Wei📧, Haoyu Wang. "Models Are Codes: Towards Measuring Malicious Code Poisoning Attacks on Pre-trained Model Hubs." *ASE 2024, Industry Track*. [📑](https://arxiv.org/abs/2409.09368)
- Zikan Dong\*, **Yanjie Zhao\***, Tianming Liu, Chao Wang, Guosheng Xu, Guoai Xu, Lin Zhang, Haoyu Wang. "Same App, Different Behaviors: Uncovering Device-specific Behaviors in Android Apps." *ASE 2024, Industry Track*. [📑](https://arxiv.org/abs/2406.09807)
- Xinyi Zheng, Chen Wei, Shenao Wang, **Yanjie Zhao**, Peiming Gao, Yuanchao Zhang, Kailong Wang, Haoyu Wang. "Towards Robust Detection of Open Source Software Supply Chain Poisoning Attacks in Industry Environments." *ASE 2024, Industry Track*. [📑](https://arxiv.org/abs/2409.09356)
- Liangxuan Wu\*, **Yanjie Zhao\***, Chao Wang, Tianming Liu, Haoyu Wang. "A First Look at LLM-powered Smartphones." *A-Mobile 2024, co-located with ASE 2024*. 
- Chao Wang, Tianming Liu, **Yanjie Zhao**, Lin Zhang, Xiaoning Du, Li Li, Haoyu Wang. "Towards Demystifying Android Adware: Dataset and Payload Location." *A-Mobile 2024, co-located with ASE 2024*. 
- Xinyi Hou, **Yanjie Zhao**, Shenao Wang, Haoyu Wang. "GPTZoo: A Large-scale Dataset of GPTs for the Research Community." *ASE 2024, The New Ideas and Emerging Results (NIER) Track*. [📑](https://arxiv.org/abs/2405.15630)
- Liangxuan Wu, **Yanjie Zhao**, Xinyi Hou, Tianming Liu, Haoyu Wang. "ChatGPT Chats Decoded: Uncovering Prompt Patterns for Superior Solutions in Software Development Lifecycle." *MSR 2024, Mining Challenge Track*. [📑](https://ieeexplore.ieee.org/document/10555800)

## <span style="color:grey">Papers Published During PhD Studies</span>

- **Yanjie Zhao\***, Tianming Liu\*, Haoyu Wang, Yepang Liu, John Grundy, Li Li. "Are Mobile Advertisements in Compliance with App’s Age Group?" *WWW 2023*. [📑](https://YanjieZhao96.github.io/files/zhao2023mobile.pdf)
- **Yanjie Zhao**, Li Li, Kui Liu, John Grundy. "Towards Automatically Repairing Compatibility Issues in Published Android Apps." *ICSE 2022*. [📑](https://YanjieZhao96.github.io/files/zhao2022towards.pdf)
- **Yanjie Zhao**, Li Li, Haoyu Wang, Qiang He, John Grundy. "APIMatchmaker: Matching the Right APIs for Supporting the Development of Android Apps." *IEEE Transactions on Software Engineering (TSE), 2022*. [📑](https://YanjieZhao96.github.io/files/zhao2022apimatchmaker.pdf)
- Pei Liu\*, **Yanjie Zhao\***, Haipeng Cai, Mattia Fazzini, John Grundy, Li Li. "Automatically Detecting API-induced Compatibility Issues in Android Apps: A Comparative Analysis (Replicability Study)." *ISSTA 2022*. [📑](https://YanjieZhao96.github.io/files/liu2022automatically.pdf)
- **Yanjie Zhao**, Li Li, Haoyu Wang, Haipeng Cai, Tegawendé F. Bissyandé, Jacques Klein, John Grundy. "On the Impact of Sample Duplication in Machine Learning based Android Malware Detection." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2021*. [📑](https://YanjieZhao96.github.io/files/zhao2021impact.pdf)
- **Yanjie Zhao**, Li Li, Xiaoyu Sun, Pei Liu, John Grundy. "Icon2Code: Recommending Code Implementations for Android GUI Components." *Information and Software Technology (IST), 2021*. [📑](https://YanjieZhao96.github.io/files/zhao2021icon2code.pdf)
- **Yanjie Zhao**, Yue Zhang, Haoyu Wang. "Potential Risks Arising from the Absence of Signature Verification in Miniapp Plugins." *The 1st ACM Workshop on Secure and Trustworthy Superapps (SaTS 2023)*. [📑](https://YanjieZhao96.github.io/files/zhao2023potential.pdf)
- **Yanjie Zhao**, Haoyu Wang, Lei Ma, Yuxin Liu, Li Li, John Grundy. "Knowledge Graphing Git Repositories: A Preliminary Study." *SANER 2019, ERA Track*. [📑](https://YanjieZhao96.github.io/files/zhao2019knowledge.pdf)
- **Yanjie Zhao**, Li Li, Xiaoyu Sun, Pei Liu, John Grundy. "Code Implementation Recommendation for Android GUI Components." *ICSE 2022, Demonstrations Track*. [📑](https://YanjieZhao96.github.io/files/zhao2022code.pdf)
- Pei Liu, **Yanjie Zhao**, Mattia Fazzini, Haipeng Cai, John Grundy, Li Li. "Automatically Detecting Incompatible Android APIs." *ACM Transactions on Software Engineering and Methodology (TOSEM), 2023*. [📑](https://YanjieZhao96.github.io/files/liu2023automatically.pdf)
- Xiaoyu Sun, Xiao Chen, **Yanjie Zhao**, Pei Liu, John Grundy, Li Li. "Mining Android API Usage to Generate Unit Test Cases for Pinpointing Compatibility Issues." *ASE 2022*. [📑](https://YanjieZhao96.github.io/files/sun2022mining.pdf)
- Tianzhi Ma, **Yanjie Zhao**, Li Li, Liang Liu. "CiD4HMOS: A Solution to HarmonyOS Compatibility Issues." *ASE 2023, Industry Challenge Track*. [📑](https://YanjieZhao96.github.io/files/ma2023cid4hmos.pdf)
- Shenao Wang, **Yanjie Zhao**, Kailong Wang, Haoyu Wang. "On the Usage-scenario-based Data Minimization in Mini Programs." *The 2023 ACM Workshop on Secure and Trustworthy Superapps*. 
- Haonan Hu, Yue Liu, **Yanjie Zhao**, Yonghui Liu, Xiaoyu Sun, Chakkrit Tantithamthavorn, Li Li. "Detecting Temporal Inconsistency in Biased Datasets for Android Malware Detection." *A-Mobile 2023, co-located with ASE 2023*. 
- Pei Liu, Xiaoyu Sun, **Yanjie Zhao**, Yonghui Liu, John Grundy, Li Li. "A First Look at CI/CD Adoptions in Open-Source Android Apps." *A-Mobile 2022, co-located with ASE 2022*. [📑](https://YanjieZhao96.github.io/files/liu2022first.pdf)
- Pingfan Kong, Li Li, Jun Gao, Timothée Riom, **Yanjie Zhao**, Tegawendé F. Bissyandé, Jacques Klein. "Anchor: Locating Android Framework-specific Crashing Faults." *Automated Software Engineering (ASEJ), 2021*. [📑](https://YanjieZhao96.github.io/files/kong2021anchor.pdf)
- Pei Liu, Li Li, **Yanjie Zhao**, Xiaoyu Sun, John Grundy. "AndroZooOpen: Collecting Large-scale Open Source Android Apps for the Research Community." *MSR 2020, Data Track*. [📑](https://YanjieZhao96.github.io/files/liu2020androzooopen.pdf)


# 📚 Educations

* 2015.09 - 2019.06, B.Eng., Beĳing University of Posts and Telecommunications, Beijing, China.
* 2019.07 - 2019.09, Visitor, University of Luxembourg, Luxembourg.
* 2019.09 - 2023.09, Ph.D., Monash University, Melbourne, Australia.
* Continuously pursue knowledge and never cease learning...


# 💼 Services
* PC Member (Research Track) -- USENIX Security 2027, ICSE 2027, FSE 2027, ISSTA 2027, ASE 2027, SecDev 2027, FSE 2026, ISSTA 2026, ASE 2026, COMPSAC 2026, MobileSoft 2026, FSE 2025, ISSTA 2025, ASE 2025, WWW 2025, IWQoS 2025, ISSTA 2024, WWW 2024, APSEC 2024, MOBILESoft 2024, MOBILESoft 2023
* PC Member (Other Track) -- ASE 2026 NIER Track, ASE 2026 Industry Showcase Track, APSEC 2025 ERA Track, APSEC 2025 SEIP Track, Forge 2025 Benchmarking Track, ASE NIER Track 2024, CCS 2024 Artifact Evaluation
* Journal Reviewer -- ACM Transactions on Software Engineering and Methodology (TOSEM), IEEE Transactions on Software Engineering (TSE), ACM Computing Surveys (CSUR), Empirical Software Engineering (EMSE), Journal of Systems and Software (JSS), IEEE Transactions on Reliability
* Workshop Organizer -- LLMSC 2027 (co-located with ICSE 2027), LLMSC 2026 (co-located with FSE 2026), LLMapp 2025 (co-located with FSE 2025), LLMSC 2025 (co-located with ISSTA 2025)
* Publicity Chair -- EASE 2026, MOBILESoft 2023
* Guest Editor -- Automated Software Engineering (ASEJ)
 

# 🏆 Honors and Awards
* 2019 - Monash Graduate Scholarship (MGS).
* 2019 - Outstanding Graduate of Beijing City.
* 2019 - "Triple-A" Student of Beijing City.
* 2018 - Cyber Security Scholarship of China Internet Development Foundation (one of the 66 award-winning undergraduates nationwide). 
* 2017 - China National Scholarship. 
* 2017 - Meritorious Winner of MCM/ICM.
* 2017 - First Prize in Beĳing Contest District in CUMCM. 
* 2017 - Second Prize in the China National Cryptography Competition. 
* 2016 - China National Scholarship.

<br>
<br>

<p style="text-align:center; color:#7a8288; font-size:0.85em; margin-top:2.5em;">
  © {{ site.time | date: "%Y" }} Yanjie Zhao · Last updated: {{ site.time | date: "%d %b %Y" }}
</p>

<br>
<br>

