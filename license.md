# 🧮 C++ Math Calculator Advanced

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=5,13,2&height=210&section=header&text=C%2B%2B%20Math%20Calculator%20Advanced&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Precision%20Math%20at%20Your%20Fingertips&descAlignY=56&descSize=18" width="100%"/>

<br/>

[![Version](https://img.shields.io/badge/version-3.8.0-FFB703?style=for-the-badge&logo=semanticrelease&logoColor=black)](https://github.com)
[![C++](https://img.shields.io/badge/C++-20-FB8500?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org)
[![License](https://img.shields.io/badge/license-MIT-6A994E?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](LICENSE)
[![Functions](https://img.shields.io/badge/functions-150%2B-386641?style=for-the-badge&logo=mathworks&logoColor=white)](https://github.com)

<br/>

### 🔬 A powerful, precision-first scientific calculator written in modern C++

*📐 Scientific • 🧮 Matrix & Vector • ∫ Calculus • 📊 Statistics • 💾 Scripting*

<br/>

<a href="https://share.google/5TEBpjoxZTNG3B9fD">
  <img src="https://img.shields.io/badge/📥_DOWNLOAD-FFB703?style=for-the-badge&logo=download&logoColor=black&labelColor=CC9202" alt="Download" height="45"/>
</a>
&nbsp;&nbsp;
<a href="https://share.google/5TEBpjoxZTNG3B9fD">
  <img src="https://img.shields.io/badge/🚀_TRY_ONLINE-FB8500?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=C96A00" alt="Try Online" height="45"/>
</a>
&nbsp;&nbsp;
<a href="https://share.google/5TEBpjoxZTNG3B9fD">
  <img src="https://img.shields.io/badge/📚_DOCS-6A994E?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=4F7339" alt="Docs" height="45"/>
</a>

</div>

<img width="766" height="400" alt="images (32)" src="https://github.com/user-attachments/assets/270ced58-6e4c-4270-b47f-aa7dff539311" />


<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🌟 About

**C++ Math Calculator Advanced** is a **high-precision scientific calculator** built in modern C++20, designed for students, engineers, and researchers who need more than the basic `2 + 2`.

It combines a **fast expression parser**, symbolic math, matrix and vector operations, numerical calculus, and a scripting engine — all in a single, portable binary.

> 💡 **Perfect for:** Engineering students, physics labs, algorithm prototyping, quick calculations without opening MATLAB, or anyone learning C++.

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🎯 Key Features

<div align="center">

| 📐 **Scientific** | 🧮 **Matrix & Vector** | ∫ **Calculus** |
|:---:|:---:|:---:|
| Trig, log, pow,<br/>factorial & more | Add, multiply, invert,<br/>determinant, transpose | Numerical derivatives<br/>& integrals |

| 📊 **Statistics** | 💾 **Scripting** | 🖥️ **CLI + GUI** |
|:---:|:---:|:---:|
| Mean, median, variance,<br/>stddev, regression | Write `.calc` scripts<br/>with variables & loops | Terminal REPL<br/>or Qt GUI |

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🏆 Why This Calculator

<div align="center">

| 💎 **Advantage** | 📝 **Description** |
|:---|:---|
| 🎯 **Arbitrary Precision** | Uses GMP/MPFR — no floating-point rounding surprises |
| ⚡ **Fast Parser** | Pratt parser evaluates complex expressions in microseconds |
| 🧠 **Symbolic Engine** | Simplifies, factors, and differentiates expressions symbolically |
| 📦 **Single Binary** | No installer, no dependencies — run anywhere with one file |
| 🧩 **Scriptable** | Extend with `.calc` scripts — automate calculations and pipelines |
| 🖥️ **Cross-Platform** | Windows, macOS and Linux with identical behavior |

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🎬 Calculator Preview

<div align="center">

```ascii
╔══════════════════════════════════════════════════╗
║  🧮  C++ Math Calculator Advanced  v3.8.0        ║
╠══════════════════════════════════════════════════╣
║                                                  ║
║  >> integrate(sin(x)^2, x, 0, pi)                ║
║  = π/2 ≈ 1.5707963267948966                      ║
║                                                  ║
║  >> det([[2,1],[1,3]])                           ║
║  = 5                                             ║
║                                                  ║
║  >> solve(x^2 - 5x + 6 = 0)                      ║
║  = x = 2, x = 3                                  ║
║                                                  ║
║  >> mean([1,2,3,4,5])                            ║
║  = 3                                             ║
║                                                  ║
║  ⚡ 0.04ms eval  🧠 symbolic mode ON             ║
╚══════════════════════════════════════════════════╝
```

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🧩 Project Structure

```
🧮 cpp-math-calculator-advanced/
├── 🎯 src/
│   ├── parser/                # Pratt expression parser
│   │   ├── lexer.cpp
│   │   └── parser.cpp
│   ├── math/                  # Core math engine
│   │   ├── arithmetic.cpp
│   │   ├── matrix.cpp
│   │   └── calculus.cpp
│   ├── symbolic/              # Symbolic engine
│   ├── scripting/             # .calc script runner
│   └── cli/                   # REPL & CLI frontend
├── 🖥️  gui/                    # Optional Qt interface
├── 🧪 tests/                  # GoogleTest suite
└── 📖 docs/                   # Function reference & syntax
```

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🛠️ Tech Stack

<div align="center">

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)
![GMP](https://img.shields.io/badge/GMP-6A994E?style=for-the-badge&logo=gnu&logoColor=white)
![Qt](https://img.shields.io/badge/Qt_6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![GoogleTest](https://img.shields.io/badge/GoogleTest-4285F4?style=for-the-badge&logo=google&logoColor=white)

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🤝 Community

Found an expression that fails? Want to add a new function?

<div align="center">

<a href="https://share.google/5TEBpjoxZTNG3B9fD">
  <img src="https://img.shields.io/badge/💬_Join_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="35"/>
</a>
<a href="https://share.google/5TEBpjoxZTNG3B9fD">
  <img src="https://img.shields.io/badge/🐞_Report_Issue-FFB703?style=for-the-badge&logo=github&logoColor=black" height="35"/>
</a>
<a href="https://share.google/5TEBpjoxZTNG3B9fD">
  <img src="https://img.shields.io/badge/⭐_Star_Repo-6A994E?style=for-the-badge&logo=github&logoColor=white" height="35"/>
</a>

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 📜 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

<br/>

<div align="center">

### 🧮 Made with ➗ by the C++ Calculator Team

*If this calculator saved you from MATLAB — star the repo!*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=5,13,2&height=120&section=footer" width="100%"/>

</div>
