<p align="center">
  <img src="assets/favicon.svg" alt="Logo Focus Timer" width="90">
</p>

<h1 align="center">Focus Timer</h1>

<p align="center">
  <strong>Temporizador de foco no estilo Pomodoro.</strong><br>
  Direto no navegador, com música de fundo e tema claro ou escuro.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript ES6">
</p>

<p align="center">
  <a href="#-prévia">Prévia</a> •
  <a href="#-funcionalidades">Funcionalidades</a> •
  <a href="#-tecnologias">Tecnologias</a> •
  <a href="#-como-usar">Como usar</a> •
  <a href="#-estrutura">Estrutura</a> •
  <a href="#%E2%80%8D-autor">Autor</a>
</p>

---

## 📸 Prévia

![Temporizador marcando 25 minutos](docs/previa.png)

---

## ✨ Funcionalidades

| Recurso | O que faz |
|---|---|
| ⏱️ **Contagem regressiva** | Começa em 25 minutos, com iniciar, pausar e parar |
| ✏️ **Tempo ajustável** | Defina os minutos, até o limite de 60 |
| 🔔 **Aviso sonoro** | Toca um alarme quando o tempo acaba |
| 🎵 **Música de fundo** | Liga e desliga com um clique |
| 🌗 **Tema claro e escuro** | Botão no canto superior direito |

---

## 🛠 Tecnologias

- **Interface:** HTML e CSS com variáveis
- **Lógica:** JavaScript puro, separado em módulos ES
- **Ícones:** Phosphor Icons

---

## 🚀 Como usar

O projeto usa módulos do JavaScript, que o navegador bloqueia quando o arquivo é aberto direto da pasta. Por isso, use um servidor local.

Com o [Node.js](https://nodejs.org) instalado:

```bash
git clone https://github.com/Salasfernando/focus-time.git
cd focus-time
npx serve
```

Abra o endereço que aparecer no terminal. Outra opção é a extensão **Live Server** do VS Code.

---

## 📁 Estrutura

```text
focus-time/
├── index.html
├── style.css
├── assets/             # Sons e ícones
├── docs/               # Imagem deste README
└── src/
    ├── main.js         # Ponto de entrada
    ├── toggle-mode.js  # Tema claro e escuro
    └── Focus_timer/    # Estado, ações, eventos, sons e contagem
```

---

## 👨‍💻 Autor

**Fernando Salas Ferreira**
*Desenvolvedor Full-Stack e fundador da Salas Tech*

- 🌐 Site: [salastech.com.br](https://www.salastech.com.br)
- 💼 LinkedIn: [salas-fernando](https://www.linkedin.com/in/salas-fernando/)
- 🐙 GitHub: [@Salasfernando](https://github.com/Salasfernando)

---

<p align="center">Desenvolvido com 💻 e ☕ por <strong>Salas Tech</strong>.</p>
