## Hi there, I'm Spandan <img src="https://github.com/TheDudeThatCode/TheDudeThatCode/blob/master/Assets/Hi.gif"  height="29px">

I am a Mechanical Engineering undergraduate at the Indian Institute of Technology (IIT) Guwahati, graduating in the class of 2028. My work sits at the intersection of low-level software engineering, artificial intelligence, and physical systems. I focus on building high-performance computational tools from the ground up.

When I am not writing code or studying mathematics, you can usually find me competing on Codeforces (400+ problems solved, [solutions here](https://github.com/spandan11106/codeforces)), endlessly configuring my Hyprland setup on NixOS, or stepping away from the screen to try out new cooking recipes.

I am always open to contributions, advice, and collaborative help on my open-source projects!

---

### 🚀 What I'm Building

#### **[InferCore](https://github.com/spandan11106/InferCore)** · *new*
*An LLM inference engine written in C++, from the file loader up.*

* **The Idea:** After writing the training side in GradCore, the natural next step is to run real models: load the weights and generate tokens, with no Python in the loop.
* **So Far:** A SafeTensors loader that memory-maps the model file (`mmap` with read-ahead hints, move-only RAII ownership), parses the JSON header and exposes the weights without copying them.
* **Built in the Open:** Every step is written up in a [dev journal](https://github.com/spandan11106/InferCore/tree/main/docs/journal).

#### **[GradCore](https://github.com/spandan11106/GradCore-Tensor)** ⭐ 16
*A zero-dependency C++17 machine learning framework built entirely from scratch.* · [Docs](https://spandan11106.github.io/GradCore-Tensor/)

* **The Journey:** What started as a fun side project has quickly evolved into an ambitious challenge to conquer. The ultimate goal? To evolve this into a complete, standalone C++ deep learning library akin to PyTorch.
* **Under the Hood:**
  * Custom automatic differentiation (autograd) engine.
  * Arena memory allocation to minimize overhead.
  * Tensor-based architecture capable of handling up to 6 dimensions.
  * Hardware accelerated via OpenMP, AVX2, and FMA, with benchmarks comparing scalar, SIMD and SIMD + OpenMP builds.
  * PyTorch-style `nn` module: `Linear`, `BatchNorm`, `Dropout`, `Sequential`, losses, optimizers, and `Dataset` / `DataLoader` / CSV loading.
* **Next Up:** 1D, 2D, and 3D Convolutional layers.

---

### 🧪 Other Projects

| Project | What it is |
|---|---|
| [BDH-Explainer](https://github.com/spandan11106/BDH-Explainer) ⭐ 11 | Implements, visualizes and teaches the Baby Dragon Hatchling (BDH) architecture, a biologically inspired, linear-scaling alternative to Transformer attention. |
| [strata](https://github.com/lgse/strata) · Co-maintainer | A fast, keyboard-first file manager for Linux, written in Rust. I've had [67 PRs merged](https://github.com/lgse/strata/pulls?q=is%3Apr+author%3Aspandan11106+is%3Amerged), covering remote SSH/SFTP shells, image preview zoom, document templates, privacy for encrypted vaults, and listing and preview performance. |

---

### 🛠️ Tech Stack & Domain Expertise

* **Languages:** C++, C, Python, Rust, TypeScript
* **AI & Computation:** PyTorch, TensorFlow, NumPy, Pandas, Scikit-learn
* **Systems & Performance:** SIMD (AVX2/FMA), OpenMP, memory-mapped I/O, custom allocators, CMake
* **Core Concepts:** Data Structures & Algorithms, Object-Oriented Programming, Solid Mechanics
* **Workflow:** Git, Linux, Bash, LaTeX, Claude Code

---

### 📈 Let's Connect

* **Email:** spandanmhapsekar@gmail.com
* **LinkedIn:** [in/spandan-mhapsekar](https://linkedin.com/in/spandan-mhapsekar)
