<style>
  @keyframes bubble-morph {
    0% {
      border-radius: 60% 40% 30% 70% / 60% 30% 70% 40%;
      transform: translate(0, 0) scale(1);
    }
    25% {
      border-radius: 30% 60% 70% 40% / 50% 60% 30% 60%;
      transform: translate(-10px, -10px) scale(1.05);
    }
    50% {
      border-radius: 70% 30% 66% 33% / 33% 66% 33% 66%;
      transform: translate(10px, 10px) scale(0.95);
    }
    75% {
      border-radius: 40% 60% 30% 70% / 40% 70% 30% 60%;
      transform: translate(-5px, 5px) scale(1.02);
    }
    100% {
      border-radius: 60% 40% 30% 70% / 60% 30% 70% 40%;
      transform: translate(0, 0) scale(1);
    }
  }

  @keyframes float {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-20px); }
  }

  @keyframes glow {
    0%, 100% { box-shadow: 0 0 10px rgba(255, 255, 255, 0.3), inset 0 0 20px rgba(255, 255, 255, 0.1); }
    50% { box-shadow: 0 0 30px rgba(255, 255, 255, 0.6), inset 0 0 30px rgba(255, 255, 255, 0.2); }
  }

  .animated-bubble-container {
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 40px 20px;
    background: linear-gradient(135deg, #f5f5f5 0%, #ffffff 100%);
  }

  .bubble {
    width: 150px;
    height: 150px;
    background: linear-gradient(135deg, #ffffff 0%, #f0f0f0 100%);
    border: 2px solid #e0e0e0;
    animation: bubble-morph 6s ease-in-out infinite, float 3s ease-in-out infinite, glow 2s ease-in-out infinite;
  }

  .title-animated {
    display: inline-block;
    background: linear-gradient(135deg, #333 0%, #666 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  @keyframes slide-in {
    from { opacity: 0; transform: translateX(-20px); }
    to { opacity: 1; transform: translateX(0); }
  }

  .section-title {
    animation: slide-in 0.6s ease-out;
  }

  @keyframes pulse-icon {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.7; transform: scale(1.1); }
  }

  .icon-pulse {
    display: inline-block;
    animation: pulse-icon 2s ease-in-out infinite;
  }

  .tech-tag {
    display: inline-block;
    padding: 6px 12px;
    margin: 4px;
    background: #f5f5f5;
    border: 1px solid #e0e0e0;
    border-radius: 20px;
    font-size: 0.85em;
    transition: all 0.3s ease;
  }

  .tech-tag:hover {
    background: #ffffff;
    border-color: #333;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    transform: translateY(-2px);
  }
</style>

<div align="center">
  <div class="animated-bubble-container">
    <div class="bubble"></div>
  </div>

  # <span class="title-animated">Hi there, I'm Adrian Masoumi</span> <span class="icon-pulse">👋</span>
  
  **Software Developer | Backend & Web Enthusiast**
  
  A dedicated developer focused on building functional, responsive, and data-driven web applications and software tools.
</div>

---

### <span class="section-title">🚀 Currently Working On</span>

- **[Ariakhan](https://github.com/your-username/ariakhan)** — A dedicated platform for discovering book summaries and podcasts, making knowledge and stories accessible and engaging.

---

### <span class="section-title">🛠️ Languages & Technologies</span>

#### Languages
<span class="tech-tag">Python</span>
<span class="tech-tag">PHP</span>
<span class="tech-tag">JavaScript</span>
<span class="tech-tag">SQL</span>
<span class="tech-tag">HTML5</span>
<span class="tech-tag">CSS3</span>

#### Frameworks & Libraries
<span class="tech-tag">Laravel</span>
<span class="tech-tag">Flask</span>
<span class="tech-tag">Express.js</span>
<span class="tech-tag">Node.js</span>
<span class="tech-tag">Tailwind CSS</span>
<span class="tech-tag">Tkinter</span>

---

### <span class="section-title">📌 About Me</span>

- 🔭 Focusing on scalable backends and clean user interfaces.
- 💡 Exploring modern full-stack architectures and desktop tooling.
- 📫 How to reach me: *(add your email or preferred social handle here)*
