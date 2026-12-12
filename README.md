# Hi there, I'm Sangho An 👋

> **Robot Solutions Researcher @ LG Electronics** · Electrical Engineering @ Hanyang University
> 
> *Start Fearlessly. Build Steadily. Finish Fully.*

<!-- [![Website](https://img.shields.io/badge/Website-ansangho.com-0E4A84?style=flat-square&logo=googlechrome&logoColor=white)](https://www.ansangho.com) -->
[![Email](https://img.shields.io/badge/Email-parallel.ahn%40gmail.com-blue?style=flat-square&logo=gmail)](mailto:parallel.ahn@gmail.com)
<!-- [![LinkedIn](https://img.shields.io/badge/LinkedIn-ansangho-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/ansangho/) -->
[![Blog](https://img.shields.io/badge/Blog-eigenroom.com%2Fblog-174A8B?style=flat-square)](https://eigenroom.com/blog)
[![Tistory](https://img.shields.io/badge/Tistory-anhoya--lab-orange?style=flat-square&logo=tistory)](https://anhoya-lab.tistory.com/)

---

## 📌 About Me

- 🎓 **Education**: B.S. in Electrical Engineering, Hanyang University (expected Feb 2027) · GPA 4.32/4.5 · cumulative rank 2/75
- 💼 **Work**: Robot Solutions Researcher @ **LG Electronics** Production engineering Research Institute (PRI), Magok, Seoul (from Dec 21, 2026)
- 🔬 **Research**: Undergraduate Researcher @ **COLAB** (Control & Optimization Lab), Hanyang University (Jan–Dec 2026)
- 🔭 **Research Focus**: Policy learning for robotic manipulation: Diffusion Policy, World Models, VLA, Imitation & Reinforcement Learning

### ⏳ Now

- 💼 Joining **LG Electronics' Production engineering Research Institute (PRI)** as a robot solutions researcher (Dec 21, 2026)
- 🏆 **2nd place · Excellence Award** at KETI's **2026 Robot Manufacturing-Process Competition** (Nov 10, 2026) with Team WIC: vision-based bin-picking assembly on a Rainbow RB10
- 🎤 Presented our ICCAS 2026 paper in an **oral session** (Oct 28, 2026)

---

## 📝 Research & Publications

- **Enhancing Visuomotor Manipulation Control with a Predictive-Dynamics-Aware World-Model-Conditioned Diffusion Policy**
  - **Sangho An†**, Geunha Kim†, Jun Moon* (†equal contribution) · *ICCAS 2026*, oral presentation (Oct 28, 2026)
  - Conditioned Diffusion Policy on a lightweight GRU world-model latent: real-robot pick-and-place success **45.0% → 72.5%** on a Franka Panda, with no extra training data
  - [📄 Paper (PDF)](https://www.ansangho.com/papers/ICCAS2026_WM-DP_paper.pdf) \| [🌐 Project page](https://www.ansangho.com/projects/world-model-diffusion-policy) \| [📺 Experiment video](https://www.youtube.com/watch?v=dVcs-mAfopQ)

---

## 🚀 Key Projects

### 🤖 Robotics & Control

- **Vision-Based Bin-Picking Assembly on a Rainbow RB10**
  - 🏆 2nd place · Excellence Award, KETI 2026 Robot Manufacturing-Process Competition (3-person lab team, the only undergraduate)
  - Pick three kinds of randomly placed parts from a bin and insert them into matching guides. A GR00T VLA design I proposed proved too slow, so we built a modular pipeline: YOLO26 segmentation → calibrated geometric pose → force-controlled grasping through the official SDK.
  - Fine-tuned on real RealSense D415 images to overcome the camera's color shift: **144/144** held-out targets detected with 0 false positives (mask mAP 43.9% → 91.9%).
  - `YOLO26` `RealSense D415` `Rainbow RB10` `MuJoCo` `Python` `Docker`
  - [🌐 Project page](https://www.ansangho.com/projects/robot-manufacturing-competition) \| [💻 GitHub](https://github.com/JinMinChan/WIC-KETI/tree/wic_real_latest)

- **MACS: Magnetic AGV Contactless-charging System**
  - 🏆 2nd of 13 teams, Energy Up! 2026 · 🏆 President of KEEA Award (4th of 35), 2026 KIPE IE Competition
  - Waypoint-based dynamic wireless charging for indoor logistics AGVs (82–85 kHz WPT); 79.96% end-to-end efficiency at 5 mm aligned gap, up to 85.72%.
  - `WPT` `ROS` `Raspberry Pi` `Arduino` `Fusion 360`
  - [🌐 Project page](https://www.ansangho.com/projects/macs)

- **MATLAB Simulink Student Challenge 2025: Efficient Fault Recovery**
  - DDPG controller with curriculum learning for quadruped actuator fault recovery: **4.6× faster** training (3,900 → 850 episodes).
  - `MATLAB` `Simulink` `Simscape Multibody` `RL`
  - [🌐 Project page](https://www.ansangho.com/projects/quadruped-fault-recovery) \| [📺 YouTube](https://youtu.be/eeZr2bM1Hv0)

### 🌐 Products & Tools

- **[EIGENROOM](https://eigenroom.com/)**: an interactive control-engineering lab. Tune PID, LQR, and Kalman filters on a DC motor and cart-pole in the browser and see why systems respond as they do.
- **Industrial Manufacturing AI Agent** · 🏆 Excellence Award, Hyundai NGV × Hanyang University
  - Vision-LLM agent that classifies semiconductor defects and explains each decision; OpenCV edge detection for fine defects.
  - `LangChain` `OpenCV` `FastAPI` `React` `GPT-4o-mini` · [💻 GitHub](https://github.com/ANHOYA/Intermediate_Industrial_AI_Agent_NGV_HYU)
- **Small web tools**: [MEOW PDF Merger](https://meow-pdf-merger-web.vercel.app/) (merge one-sided scans into a double-sided PDF), [EXIF Framer](https://exif-framer-indol.vercel.app/), [Notion2Blogger](https://notion2blogger.vercel.app/)
  - `Next.js` `TypeScript` `Python` `Vercel` `Supabase`

---

## 🛠️ Technical Skills

| Category | Technologies & Tools |
| :-- | :-- |
| **Languages** | `Python`, `TypeScript`, `MATLAB` |
| **Robot Learning & Simulation** | `Isaac Sim`, `MuJoCo`, `Simulink`, `PSIM`, `Fusion 360` |
| **Robots & Embedded** | `Franka Panda`, `Doosan A0509`, `Raspberry Pi`, `ESP32`, `Arduino` |
| **Web & Tools** | `React`, `FastAPI`, `Git`, `LaTeX`, `Vercel`, `Supabase`, `Linux (Ubuntu)` |

---

## 📚 Writing

- 📝 **[eigenroom.com/blog](https://eigenroom.com/blog)**: English series such as *Diffusion from Zero* and *Coding in the Age of AI*
- 🇰🇷 **[anhoya-lab.tistory.com](https://anhoya-lab.tistory.com/)**: the Korean originals, plus paper readings on RL, robotics, and control
- 💻 **Problem solving**: Baekjoon [Silver I](https://www.acmicpc.net/user/shan1005)
