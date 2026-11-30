<img width="1932" height="2416" alt="1st Revision Decision Models for Selecting Patterns and Strategies in Quantum Software Systems-Communication v02" src="https://github.com/user-attachments/assets/dd336fc7-3718-4dd8-b466-6e6fcad1a64d" />
<p align="center">
    <img src="https://github.com/user-attachments/assets/fa49cdf3-b8c1-439e-aff7-9802bc1c5c10" 
         alt="Logo" 
         width="1200" 
         height="738" />
</p>

<div align="center">
  <h1 align="center">Decision Models for Selecting Architecture Patterns and Strategies in Quantum Software Systems</h1>
</div>


<div align="center">
    <a href="https://github.com/shamimaaktar1/DMQSA/">
      <img src="https://img.shields.io/badge/Code-GitHub-2d333b?style=flat-square&logo=github" alt="github">
    </a>
    <a href="https://arxiv.org/abs/2507.11671">
      <img src="https://img.shields.io/badge/Paper-arXiv-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv">
    </a>
    <hr>
</div>

<p align="left">
  This is the replication package for the paper: "Decision Models for Selecting Architecture Patterns and Strategies in Quantum Software Systems", including the dataset, figures of decision models, and so on (see the description below).
</p>

## 📋 File Organization

1. `data_for_constructing_the_decision_models.xlsx` contains the information about i) Selected  GitHub Projects, ii) Selected Stack Exchange Sites, iii) Selected Databases, iv) Selected GitHub Issues & Pull Requests (PR), v) Selected Stack Exchange Posts, vi) Selected Studies, vii) GitHub Raw Data, viii) Stack Exchange Raw Data, ix) Scientific Studies Raw Data, x) Pattern & Strategy Impact, and xi) Selected Patterns & Strategies
2.   `interview_data.xlsx` contains the information about i) Demographic Information, ii) Practitioner Feedback on the Communication Decision Model, iii) Practitioner Feedback on the Decomposition Decision Model, iv) Practitioner Feedback on the Data processing Decision Model, v) Practitioner Feedback on the Fault Tolerance Decision Model, vi) Practitioner Feedback on the Integration and Optimization Decision Model, and vii) Practitioner Feedback on the Algorithm Implementation Decision Model

## 🚀 Experiment Replication Steps

This research paper is divided into three main phases.

- [Stage 1: Research Design](#stage-1-research-design)
  - [Identifying Quantum Patterns and Strategies](#identifying-quantum-patterns-and-strategies)
  - [Modeling Decision Models](#modeling-decision-models)
  - [Evaluating Decision Models](#evaluating-decision-models)

- [Stage 2: Decision Models](#stage-2-decision-models)
  - [Decision Model for Communication](#decision-model-for-communication)
  - [Decision Model for Decomposition](#decision-model-for-decomposition)
  - [Decision Model for Data Processing](#decision-model-for-data-processing)
  - [Decision Model for Fault Tolerance](#decision-model-for-fault-tolerance)
  - [Decision Model for Integration and Optimization](#decision-model-for-integration-and-optimization)
  - [Decision Model for Algorithm Implementation](#decision-model-for-algorithm-implementation)
  - [Interdependencies between Decision Models](#interdependencies-between-decision-models)
 
- [Stage 3: Evaluation](#stage-3-evaluation)
  - [Participant Demographics and Professional Background](#participant-demographics-and-professional-background)
  - [Practitioner Feedback on Decision Models](#practitioner-feedback-on-decision-models)

---

### Stage 1: Research Design

<p>
The decision models were explicitly developed for six critical areas of quantum software design: communication, decomposition, data processing, fault tolerance, integration and optimization, and algorithm implementation. These areas were selected based on their central role in the architecture of quantum software systems and their recurring importance in the literature. Collectively, they address fundamental challenges in communication among quantum components, modular system decomposition, quantum data representation and processing, fault-tolerant execution, classical–quantum integration and optimization, and the implementation of efficient quantum algorithms.
</p>
The research method is described below and represented in the picture below:
<br>
<br>
<p align="center">
   <img src="https://github.com/user-attachments/assets/5dcc3691-12e1-4abe-ad84-785a1e1ab9ec" 
        alt="Research Process" 
        width="1200" 
        height="1108">
</p>

<p align="center"><b>Figure 1:</b> Overview of the research process</p>

#### Identifying Quantum Patterns and Strategies

<p>To comprehensively support the development of decision models for quantum software architecture, we systematically integrated the findings from both the mining study (GitHub issues and Stack Exchange posts) and the systematic literature review. This process resulted in the identification of 372 architecture patterns and strategies: 162 from the mining study, comprising 145 from 121 GitHub issues and pull requests, 17 from 13 Stack Exchange posts, and 210 from 92 peer-reviewed scientific studies. After removing duplicates and semantically consolidating similar entries, we derived a final set of 62 unique architecture patterns and strategies, which were categorized into six key design areas in quantum software systems: 1) 17 for Communication, 2) 7 for Decomposition, 3) 12 for Data Processing, 4) 8 for Fault Tolerance, 5) 9 for Integration and Optimization, and 6) 9 for Algorithm Implementation.
</p>

#### Modeling Decision Models

To model the decision-making process for selecting architectural patterns and strategies in quantum software systems, we adopted the Business Process Model and Notation (BPMN). The following elements are used in each decision model:

1. A **grey box** represents a specific design area within quantum software systems (e.g., Communication, Decomposition).
2. A **circle** marks the **starting point** of the decision process.
3. A **single-headed arrow (→)** indicates a *conditional flow* between elements in the decision process.
4. An **Inclusive Gateway** allows multiple outgoing paths to be activated based on specific conditions.
5. An **Exclusive Gateway** permits only one outgoing path to proceed based on a selected condition.
6. A **Parallel Gateway** triggers all outgoing paths simultaneously to represent concurrent execution.
7. A **plus sign (+)** indicates a *quality attribute* positively influenced by the associated pattern or strategy.
8. A **minus sign (-)** indicates a *quality attribute* negatively impacted by the pattern or strategy.
9. A **Rounded rectangles** depict architectural patterns and strategies relevant to the design area.
10. A **double-headed arrow (⇉)** pointing in the same direction represents a *complements* relationship between two patterns or strategies.
11. An **octagon** connected by a **dashed arrow** to a pattern denotes a constraint applied to that pattern.

This modeling structure ensures a clear, traceable, and standardized representation of decision flows, helping practitioners evaluate trade-offs and make informed architectural decisions in quantum software systems.

<br>

<p align="center">
   <img src="https://github.com/user-attachments/assets/cd60394c-d644-410d-bc55-4b15d13e4e21" 
        alt="Model and Notation (BPMN)" 
        width="1200" 
        height="462">
</p>

<p align="center"><b>Figure 2:</b> Notations used in the decision models</p>

#### Evaluating Decision Models

To evaluate the proposed decision models, we conducted semi-structured interviews with 30 quantum software practitioners from 14 countries. Participants were selected through GitHub, professional platforms (e.g., LinkedIn, Facebook), and personal networks. Participants were selected through GitHub, professional platforms (e.g., LinkedIn, Facebook), and personal networks. Invitations to participate were posted in several professional groups, providing links to the [interview questionnaire](https://tinyurl.com/bdcvzjjb) and a supplementary document containing [architectural pattern examples](https://tinyurl.com/2fwcbkmh).  The details of the groups where the invitations were shared are listed in **Table 1**. The interview guide, structured into seven sections, was designed to evaluate six decision models across key design areas and to collect both quantitative and qualitative feedback. Inclusion and exclusion criteria were applied to ensure the quality and relevance of responses. All interviews were transcribed, coded, and analyzed using descriptive statistics and grounded theory methods. 

This evaluation enabled a comprehensive assessment of the models’ *usefulness*, *correctness*, *completeness*, and *understandability*, providing practitioner-driven insights for refining the decision models.
. The interview guide, structured into seven sections, assessed six decision models across core design areas and collected both quantitative and qualitative insights. Inclusion and exclusion criteria ensured high-quality responses. Interviews were transcribed, coded, and analyzed using descriptive statistics and grounded theory methods. This evaluation helped assess the models’ *usefulness*, *correctness*, *completeness*, and *understandability*, offering practitioner-driven insights to refine the decision models.


<p align="center"><b>Table 1:</b> Quantum software practitioners’ social and professional platforms used for interview invitations</p>

<font size="1">

| #  | Group Name                                                                 | URL                                             | Group Members | Platform |
|----|-----------------------------------------------------------------------------|-------------------------------------------------|---------------|----------|
| 1  | Quantum Computing                                                           | [Link](https://tinyurl.com/2uacpcbz)            | 22,277        | LinkedIn |
| 2  | Quantum Mechanics / Physics / Theory / Leap / Computing Information Science | [Link](https://tinyurl.com/47hhn7cr)            | 12,805        | LinkedIn |
| 3  | European Quantum Computing Applications Community                           | [Link](https://tinyurl.com/ynu68vh9)             | 9,108         | LinkedIn |
| 4  | Quantum Computing (IBM)                                                     | [Link](https://tinyurl.com/2phtyu7h)            | 7,655         | LinkedIn |
| 5  | Quantum Computing Technology                                                | [Link](https://tinyurl.com/5e6ujnmm)            | 7,091         | LinkedIn |
| 6  | Quantum Computing and AI Professionals                                      | [Link](https://tinyurl.com/6van9fbh)            | 2,900         | LinkedIn |
| 7  | Quantum Technologies Opportunities Network                                   | [Link](https://tinyurl.com/mrxv6wpc)            | 1,328         | LinkedIn |
| 8  | Artificial Intelligence and Quantum Computing Network - Next Realm AI       | [Link](https://tinyurl.com/yckafcwp)            | 997           | LinkedIn |
| 9  | Quantum Computing QC - A Tachyon Knowledge Initiative                       | [Link](https://tinyurl.com/ywk3tpjv)            | 881           | LinkedIn |
| 10 | Quantum Information CyberSecurity Computing I Computer, Simulation & Cryptography barcelonaqbit.com | [Link](https://tinyurl.com/2kt6byr3)            | 741           | LinkedIn |
| 11 | Quantum Science Communication & Outreach (QSCO)                             | [Link](https://tinyurl.com/yvmt6s93)            | 577           | LinkedIn |
| 12 | Quantum Computing and Machine Learning                                      | [Link](https://tinyurl.com/5eyuj6je)            | 484           | LinkedIn |
| 13 | von Neumann Forum - Quantum Algorithms, Quantum Computing and Quantum Machine Learning | [Link](https://tinyurl.com/ycya28x8)            | 366           | LinkedIn |
| 14 | Quantum Software Engineering                                                | [Link](https://tinyurl.com/ep8d42tm)            | 47            | LinkedIn |
| 15 | Quantum Enlightenment                                                        | [Link](https://tinyurl.com/2vet6yej)            | 2,000         | Facebook |
| 16 | Software Architects Discussions                                              | [Link](https://tinyurl.com/2yubyzur)            | 39,200        | Facebook |
| 17 | Quantum AI                                                                  | [Link](https://tinyurl.com/ms22u95v)            | 8,800         | Facebook |

</font>

---

### Stage 2: Decision Models

<p>
We proposed a set of decision models for selecting patterns and strategies in six critical areas of quantum software system design: <strong>Communication</strong>, <strong>Decomposition</strong>, <strong>Data Processing</strong>, <strong>Fault Tolerance</strong>, <strong>Integration and Optimization</strong>, and <strong>Algorithm Implementation</strong>. These models are developed based on insights gathered from analyzing real-world development discussions in GitHub issues and Stack Exchange posts. They aim to guide practitioners in addressing design challenges by providing structured pathways to select suitable architectural patterns and strategies while balancing relevant quality trade-offs.
</p>

#### Decision Model for Communication

The decision model for communication in quantum software systems provides a structured framework to guide practitioners in selecting architecture patterns and strategies for both quantum-to-quantum and quantum-to-classical communication. Informed by mining studies and literature, it maps communication scenarios to architectural solutions using Inclusive, Exclusive, and Parallel Gateways. The model supports diverse communication needs—ranging from managing hybrid workflows (e.g., **Quantum API Gateway**, **Workflow Orchestration**) to secure long-distance quantum networking (e.g., **Entanglement Distribution**, **Teleportation**, **QKD Protocols**). It distinguishes between **Connection-Oriented** and **Connectionless Strategies**, and includes broadcasting, layered architectures, and performance-enhancing solutions such as **Quantum Burst Communication** and **Entanglement-Assisted Channels**. Each pattern is annotated with its associated trade-offs across key quality attributes (QAs) such as *Security*, *Scalability*, *Modularity*, and *Performance*, enabling informed, context-sensitive decisions for building robust quantum communication systems.
<br>

<p align="center">
   <img src="https://github.com/user-attachments/assets/6d610dc9-3527-4193-97d2-de33e9e6cdec" 
        alt="Decision Model for Communication" 
        width="1200" 
        height="1477">
</p>

<p align="center"><b>Figure 3:</b> Decision model for selecting architecture patterns and strategies for communication</p>


#### Decision Model for Decomposition

This decision model provides structured guidance for selecting appropriate decomposition strategies in quantum software systems. It uses gateways to navigate multiple paths based on system goals—such as separating quantum-classical logic, enforcing architectural layers, or aligning with functional or business capabilities. The model incorporates patterns like **Quantum-Classic Split**, **Quantum Microservices**, **Layered Architecture**, and others, each selected based on specific design contexts and targeted QAs such as *Scalability*, *Maintainability*, *Performance*, and *Modularity*. By mapping conditions to pattern impacts, the model ensures that decomposition decisions are tailored to the unique structural and operational needs of quantum-classical hybrid systems.

<br>
<p align="center">
   <img src="https://github.com/user-attachments/assets/e7b409b4-2151-46e6-97e3-0cbcecfe1909" 
        alt="Decision Model for Decomposition" 
        width="100%"
        >
</p>

<p align="center"><b>Figure 4:</b> Decision model for selecting architecture patterns and strategies for decomposition</p>

#### Decision Model for Data Processing

This decision model provides a structured approach to selecting suitable architecture patterns and encoding strategies for quantum data processing. It leverages gateways to guide decisions based on workload characteristics, data transformation needs, and QAs trade-offs. The model includes patterns such as **Pipe and Filter**, **Consumer**, and **Quantum Mediator Wrapper** for managing quantum-classical workflows, dynamic resource allocation, and heterogeneous data integration. Encoding strategies like **Basis**, **Amplitude**, and **Angle Encoding** support *Flexible* representation of classical data in quantum states. The model also incorporates advanced components like **Quantum Associative Memory** and **QRAM** to address retrieval and *Scalability* concerns. By aligning each path with specific QAs such as *Performance*, *Modularity*, *Scalability*, and *Interoperability* the model aids practitioners in building efficient and adaptable quantum software systems.

<br>
<p align="center">
   <img src="https://github.com/user-attachments/assets/853eb1d9-cc23-4d54-a7ef-ca4bb009e361" 
        alt="Decision Model for Data Processing" 
        width="1200" 
        height="1015">
</p>

<p align="center"><b>Figure 5:</b> Decision model for selecting architecture patterns and strategies for data processing</p>

#### Decision Model for Fault Tolerance

This decision model guides quantum software developers in selecting fault tolerance strategies that align with specific system needs such as detection, correction, and adaptability. Using a structured flow of Inclusive and Exclusive Gateways, the model evaluates multiple conditions—component failure, noisy gates, readout errors, or runtime adaptation—and maps them to suitable architectural patterns. It includes classical strategies like **Sparing**, **Voting**, and **Comparison** for redundancy and detection, as well as quantum-specific solutions such as **Error Correction**, **Readout Error Mitigation**, **Gate Error Mitigation**,  **Decorator Design**, and **Quantum Patterns of Behavior (qPoB)**. Each path is aligned with trade-offs in QAs like *Reliability*, *Fault Recovery*, *Scalability*, and *Complexity*, enabling systematic fault-resilient design in quantum software systems.

<br>
<p align="center">
   <img src="https://github.com/user-attachments/assets/623b2e99-0985-4991-8de8-d3a8b7f5d296" 
        alt="Decision Model for Fault Tolerance" 
        width="1200" 
        height="1015">
</p>

<p align="center"><b>Figure 6:</b> Decision model for selecting architecture patterns and strategies for fault tolerance</p>

#### Decision Model for Integration and Optimization

This decision model guides quantum software developers in selecting architecture patterns that address system-wide integration and optimization needs. Using structured gateways, it supports decisions across three main areas: integrating diverse quantum-classical components, optimizing quantum processes, and orchestrating scalable, service-based architectures. Patterns such as **Integration Pattern**, **Prototype Design Pattern**, **Quantum Broadcast Pattern**, **Circuit Transformer Pattern**, and **Quantum Service-Oriented Architecture** are selected based on specific QAs like *Performance*, *Scalability*, *Modularity*, and *Interoperability*. The model balances trade-offs by providing tailored paths for hybrid coordination, parallel execution, service composition, and deployment flexibility.


<br>
<p align="center">
   <img src="https://github.com/user-attachments/assets/c0b58fba-6cd6-495a-9feb-f78b0f6cd56a" 
        alt="Decision Model for Integration and Optimization" 
        width="100%">
</p>

<p align="center"><b>Figure 7:</b> Decision model for selecting architecture patterns and strategies for integration and optimization</p>

#### Decision Model for Algorithm Implementation

The decision model for algorithm implementation in quantum software systems provides a structured approach for selecting suitable architectural patterns based on specific integration needs, modularization strategies, and target QAs. It begins with hybrid execution concerns, such as coordinating classical and quantum components—using patterns like **Hybrid Module**, **Quantum-Classic Split**, and **Classical-Quantum Interface**. The model then guides practitioners through the design of a quantum algorithm module via **Quantum Module** and **Quantum Module Template**, and optimization strategies like **Qubit Gate Pattern**, **Brickwork Pattern**, and **Template-Matching Pattern**. Finally, for device *Compatibility* and *Portability*, the **Quantum Circuit Translator pattern** is applied. Using inclusive, exclusive, and parallel gateways, the model helps balance trade-offs across key QAs such as *Reusability*, *Modularity*, *Interoperability*, and *Performance* to enable effective and maintainable quantum algorithm development.

<br>
<p align="center">
   <img src="https://github.com/user-attachments/assets/c3ad2e01-8e5a-4e26-bf4e-24bc08a4c032" 
        alt="Decision Model for Algorithm Implementation" 
        width="1200" 
        height="738">
</p>

<p align="center"><b>Figure 8:</b> Decision model for selecting architecture patterns and strategies for algorithm implementation</p>

#### Interdependencies between Decision Models

This section shows how the six architecture decision models in the framework (Decomposition, Communication, Data Processing, Fault Tolerance, Integration & Optimization, and Algorithm Implementation) are not independent; a choice in one model constrains and shapes the choices available in the next. Using a graph-based dependency view, Figure 11 traces one example chain: choosing the **Quantum-Classic Split Pattern** in Decomposition drives communication pattern choices (Quantum API Gateway, Quantum Overlay, QKD), which shape data processing needs (Mediator Wrapper, Quantum Data Encoding, Measurement Pattern), which introduce error sources handled by Fault Tolerance patterns (Readout/Gate Error Mitigation, Comparison Pattern), which in turn inform Integration & Optimization choices (Decorator, Integration Pattern, Quantum Load Balancing), finally shaping Algorithm Implementation decisions (Hybrid Module, Classical-Quantum Interface, Quantum Circuit Translator).

The section also maps how quality attributes propagate across this chain — benefits like modularity, scalability, and reliability compound positively, while costs like performance overhead, complexity, and fault-isolation difficulty accumulate negatively.

A worked example, a **Hybrid Quantum Drug Discovery Platform** — illustrates the framework end-to-end, showing how the six models combine in a realistic pharmaceutical research pipeline (quantum microservices + layered architecture, API-gateway communication, amplitude/QRAM encoding, error mitigation, load balancing, and hybrid circuit execution).

<br>

<p align="center">
   <img src="https://github.com/user-attachments/assets/f127c426-f5cb-483c-ae3b-851c049a8a3d" 
        alt="An illustrative example of decision propagation and interdependencies among the six decision models" 
        width="1200" 
        height="838">
</p>

<p align="center"><b>Figure 9:</b> An illustrative example of decision propagation and interdependencies among the six decision models</p>

---

### Stage 3: Evaluation
<p>
To evaluate the proposed decision models, we conducted semi-structured interviews with 30 practitioners using a standardized <a href="https://tinyurl.com/bdcvzjjb">interview questionnaire</a>. The results of this evaluation are organized into two parts: (1) participant demographics and professional background, and (2) evaluation of the decision models with respect to familiarity, understandability, and correctness.
</p>

### Participant Demographics and Professional Background

<p>
To evaluate the decision models, we conducted semi-structured interviews with 30 practitioners from Asia, North America, Europe, Australia/Oceania, and Africa. Most participants had 6–10 years of experience in software development and 2–5 years in both quantum software development and software architecture/design. Their roles included researchers, developers, architects, physicists, and project managers, reflecting the interdisciplinary nature of the quantum software field. Participants were involved in diverse quantum application domains such as optimization and simulation, AI/ML, scientific software, quantum cryptography, data processing, education, and quantum software frameworks, with many contributing to multiple domains simultaneously.
</p>

<p align="center">
   <img src="https://github.com/user-attachments/assets/b19e30e0-5b58-4a3d-83a6-246080d0c8c2" 
        alt="Demographic details of the interview participants" 
        width="1200" 
        height="900">
</p>
<p align="center"><b>Figure 10:</b> Demography details of interviewed practitioners</p>


### Practitioner Feedback on Decision Models

<p>
Practitioners generally reported high familiarity with the architectural patterns and strategies in the six proposed decision models. They found the models understandable, well-structured, and easy to apply in practice. All six models were considered sufficient for supporting architectural decisions in quantum software systems. Suggestions included adding more explicit trade-offs, clarifying relationships between patterns and QAs, and improving directional guidance. These inputs were incorporated into updated versions of the models.
</p>

<p align="center">
   <img src="https://github.com/user-attachments/assets/980b6901-f39a-440a-ac8a-0a9f18aea965" 
        alt="Overview of practitioners’ responses for familiarity, understandability, and completeness of the decision models" 
        width="1200" 
        height="900">
</p>
<p align="center"><b>Figure 11:</b> Overview of practitioners’ responses for familiarity, understandability, and completeness of the
decision models</p>

## 📝 Citation

```bibtex
@article{aktar2025FasterPy,
  author = {Mst Shamima Aktar and Peng Liang and Muhammad Waseem and Amjed Tahir and Mojtaba Shahin and Muhammad Azeem Akbar and Arif Ali Khan and Aakash Ahmad and Musengamana Jean de Dieu and Ruiyin Li},
  title = {{Decision Models for Selecting Architecture Patterns and Strategies in Quantum Software Systems}},
  journal={arXiv preprint arXiv:2507.11671},
  year={2026}
}
```
