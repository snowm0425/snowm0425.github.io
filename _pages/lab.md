
---
layout: page
title: Computer Vision Lab (CVL)
permalink: /lab/
---

**Department of Electrical Engineering**  
**National Central University, Taiwan**

Welcome to the Computer Vision Lab (CVL)!

Our research focuses on efficient artificial intelligence, 
computer vision, multimodal learning, and hardware–software 
co-design. We aim to develop intelligent systems that are 
accurate, computationally efficient, and deployable on 
resource-constrained platforms.

Our research bridges fundamental AI algorithms and practical 
applications in embedded systems, robotics, 3D vision, 
and intelligent autonomous systems.

---

## Research Areas

### 1. Efficient Multimodal AI

- Vision-language models (VLMs) and large language models (LLMs)
- Low-bit model quantization and compression
- Hardware-friendly quantization using Power-of-Two (PoT) 
  and Canonical Signed Digit (CSD) representations
- Efficient multimodal inference

### 2. Edge AI and Hardware Acceleration

- AI deployment on NVIDIA Jetson and embedded platforms
- Energy-efficient deep learning inference
- Performance, memory, and power profiling
- FPGA-based acceleration and hardware–software co-design
- Exploration of domain-specific accelerator architectures

### 3. 3D Vision and Generative AI

- Semantic-guided 3D object generation
- Image-to-3D reconstruction
- Multimodal understanding of 3D environments
- 3D assets for simulation and robotic applications

### 4. Human Motion and Robotics

- 3D human pose estimation and motion prediction
- Biomechanics-aware human motion modeling
- Intelligent robotic perception
- Vision-based human–robot interaction

### 5. AI for Hardware Design

- LLM-based RTL code generation
- Automated functional verification
- Reliability evaluation of AI-generated hardware designs

---

## Research Highlights

### Energy-Efficient Vision-Language Models on Edge Devices

We investigate hardware-friendly quantization methods 
for deploying vision-language models on resource-constrained 
edge devices.

Our recent experiments demonstrate the potential of 
PoT/CSD-based quantization for energy-efficient BLIP-2 
inference on the NVIDIA Jetson Orin Nano Super.

<div style="display: flex; flex-wrap: wrap; gap: 15px; margin: 20px 0;">

  <div style="flex: 1 1 180px; padding: 20px; background: #f0f6fa; border-radius: 8px; text-align: center;">
    <div style="font-size: 32px; font-weight: bold; color: #176b87;">14.5% ↓</div>
    <div style="color: #333;">Energy per Image</div>
  </div>

  <div style="flex: 1 1 180px; padding: 20px; background: #f0f6fa; border-radius: 8px; text-align: center;">
    <div style="font-size: 32px; font-weight: bold; color: #176b87;">12.9% ↓</div>
    <div style="color: #333;">Average Inference Power</div>
  </div>

  <div style="flex: 1 1 180px; padding: 20px; background: #f0f6fa; border-radius: 8px; text-align: center;">
    <div style="font-size: 32px; font-weight: bold; color: #176b87;">12.74 W</div>
    <div style="color: #333;">Measured Average Power</div>
  </div>

</div>

| Metric | Q-VLM NVFP4 | PoT/CSD (Ours) |
| --- | ---: | ---: |
| Average power (W) | 14.62 | 12.74 |
| Energy per image (J) | 479.57 | 409.87 |
| Inference latency (s/image) | 32.76 | 32.13 |
| Peak PyTorch allocated memory (MB) | 2298.3 | 2182.8 |

*Experimental setup: NVIDIA Jetson Orin Nano Super, 
100 COCO evaluation images, fixed decoding workload, 
batch size = 1, and three repeated runs.*

*These results are based on recent laboratory experiments.*

Potential applications include energy-efficient visual 
understanding, autonomous inspection, and high-level 
semantic perception on edge devices.

---

### Semantic-Guided 3D Generation

We investigate multimodal approaches to generating and 
reconstructing 3D objects from images and natural language.

Our research explores the integration of vision-language 
models, segmentation models, and 3D generative models 
for interactive environments and robotic simulation.

---

### Biomechanics-Aware Human Motion Prediction

We develop learning-based approaches to human motion 
prediction by incorporating biomechanical knowledge 
and temporal modeling.

Potential applications include human motion analysis, 
rehabilitation, virtual reality, and human–robot interaction.

---

## Research Projects and Collaboration

Our research activities include projects supported by 
the National Science and Technology Council (NSTC), Taiwan.

We also have an approved research collaboration project 
with the NVIDIA AI Technology Center (NVAITC).

<div style="display: flex; align-items: center; flex-wrap: wrap; gap: 30px; margin: 20px 0;">
  <img src="/images/NSTC_logo.png" 
       alt="NSTC" 
       style="max-width: 200px; height: auto;">
</div>

### Industry–Academia Collaboration

We welcome collaboration with industry and academic 
partners in the following areas:

- AI model quantization and optimization
- Embedded AI deployment and performance evaluation
- Energy-efficient vision-language models
- FPGA and ASIC accelerator exploration
- Multimodal perception for autonomous systems
- 3D vision and robotic simulation

We are open to joint research projects, technical 
consultation, and student research collaboration.

---

## Publications

For our recent research publications, please visit the 
[Publications](/publications/) page.

---

## Lab Members

### Master's Students

<!-- Add current master's students here. -->
- Shi-Hsuan Shen
- Wei-Jie Lu 
- Bing-Han Hsieh
- Yen-Chen Chen
- Yu-Chen Cheng
- Chia-Lin Chang

<!--
<table style="width: 100%; text-align: center;">
  <tr>
    <td style="vertical-align: middle; text-align: center;">
      <img src="/images/student1.jpg"
           alt="Student Name"
           style="border-radius: 50%; width: 150px; height: 150px; object-fit: cover;">
      <p><strong>Student Name</strong></p>
      <p>Research Topic</p>
    </td>
    <td style="vertical-align: middle; text-align: center;">
      <img src="/images/student2.jpg"
           alt="Student Name"
           style="border-radius: 50%; width: 150px; height: 150px; object-fit: cover;">
      <p><strong>Student Name</strong></p>
      <p>Research Topic</p>
    </td>
  </tr>
</table>
-->

### Undergraduate Research Projects

Selected research topics include:

- Efficient vision-language models
- AI model deployment on embedded platforms
- FPGA-based deep learning acceleration
- EEG signal classification
- LLM-based RTL generation and verification
- Intelligent robotics and simulation
<!--
### Selected Previous Undergraduate Projects

- Real-Time Human Segmentation — Wenjin Don
- Depth and Semantic Aware Image Generation — Pei-Mao Sun and Han Fu
- Error Correction for Few-Shot Semantic Segmentation — Nhi Tuyet Nguyen
  

### Alumni

- Han Fu (Master's Program, Lund University)
- Pei-Mao Sun (Master's Program, National Taiwan University of Science and Technology)


Previous member records — confirm current status before publishing:

Master's Students:
- Chun An Chou (/images/CA_Chou.jpg)
- Ching Yen Tseng (/images/CY_Tseng.jpg)

Interns:
- Nattapat Sudprasert
- Rattanun Khempimuk

Previously listed collaborators:
- Google Research
- Industrial Technology Research Institute (ITRI)
-->

---

## Join Us

We welcome motivated students interested in computer 
vision, machine learning, multimodal AI, embedded systems, 
and hardware–software co-design.

Prospective students are encouraged to contact us with 
a brief introduction, research interests, and relevant 
academic or project experience.

We also welcome inquiries regarding industry–academia 
collaboration.

---

## Contact

**Prof. Yu-Hui Huang**  
Assistant Professor  
Department of Electrical Engineering  
National Central University

**Lab:** Computer Vision Lab (CVL)  
**Location:** Engineering Building II, NCU  
**Email:** [yhhuang@ncu.edu.tw](mailto:yhhuang@ncu.edu.tw)  
**Homepage:** [Personal Website](https://snowm0425.github.io/)
