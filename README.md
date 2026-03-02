# 🎮 Detona Ralph — Mini Game Web

Mini-game desenvolvido durante a trilha de **JavaScript da Digital Innovation One (DIO)**, recriando uma experiência inspirada no universo do filme *Detona Ralph*.

O projeto consiste em um jogo de reflexo e velocidade onde blocos são ativados aleatoriamente na tela e o jogador precisa clicar rapidamente no inimigo para acumular pontos antes que o tempo termine.

---

## 🎯 Objetivo do Projeto

Aplicar conceitos fundamentais de desenvolvimento web por meio da construção prática de um jogo interativo, explorando:

* manipulação do DOM
* eventos de usuário
* controle de estado em JavaScript
* temporizadores (`setInterval`)
* lógica de gameplay baseada em tempo

---

## 🧠 Conceito do Jogo

O jogo segue a lógica clássica de **“acertar o alvo”**:

* Um personagem aparece aleatoriamente em um dos blocos.
* O jogador deve clicar rapidamente no inimigo.
* Cada acerto gera pontos.
* O tempo é limitado.
* Ao final do cronômetro, o jogo exibe a pontuação final.

O foco está na velocidade de reação e precisão do jogador.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5** — estrutura da interface
* **CSS3** — estilização e layout do jogo
* **JavaScript (Vanilla)** — lógica completa do gameplay
* **Google Fonts — Press Start 2P** — estética retrô arcade

---

## ⚙️ Funcionalidades

### 🎮 Mecânica do Jogo

* Seleção aleatória de posições do inimigo
* Sistema de pontuação em tempo real
* Contador regressivo de tempo
* Detecção de clique correto (hitbox)
* Encerramento automático da partida

### 🧩 Lógica Implementada

* Controle centralizado de estado (`state object`)
* Atualização dinâmica da interface via DOM
* Intervalos independentes para:

  * movimentação do inimigo
  * cronômetro da partida

### 🎨 Interface

* Layout inspirado em jogos arcade
* Fonte pixelada retrô
* Feedback visual imediato ao jogador

---

## 📁 Estrutura do Projeto

```
/
├── index.html
├── src/
│   ├── styles/
│   │   ├── reset.css
│   │   └── main.css
│   ├── scripts/
│   │   └── engine.js
│   └── images/
│       ├── ralph.png
│       ├── parede.png
│       └── vida.png
```

---

## 🚀 Como Executar o Projeto

Clone o repositório:

```bash
git clone https://github.com/agatml/desafio-dio-detonaralph
```

Acesse a pasta do projeto:

```bash
cd detona-ralph-game
```

Execute o projeto:

* Abra o arquivo `index.html` diretamente no navegador, ou
* utilize a extensão **Live Server** no VS Code.

---

## 🎮 Como Jogar

1. Aguarde o início da partida.
2. Observe o bloco onde o personagem aparece.
3. Clique rapidamente no inimigo.
4. Ganhe pontos antes que o tempo acabe.
5. Veja sua pontuação final ao término do cronômetro.

---

## 📚 Conceitos Praticados

* Seletores DOM (`querySelector`, `querySelectorAll`)
* Eventos de mouse (`mousedown`)
* Manipulação de classes CSS
* Funções temporizadas (`setInterval`)
* Organização de código orientada a estado
* Separação entre lógica, estilo e estrutura

---

## 🔎 Decisões Técnicas

* Uso de **JavaScript puro** para fortalecer fundamentos antes de frameworks.
* Estrutura de estado centralizada para facilitar manutenção.
* Separação clara entre interface e lógica do jogo.
* Intervalos independentes garantindo controle preciso do tempo e da movimentação.

---

## 📈 Possíveis Melhorias Futuras

* Sistema de níveis progressivos
* Aumento dinâmico da velocidade
* Sons e efeitos visuais
* Sistema de vidas funcional
* Ranking de pontuação (LocalStorage)
* Versão mobile com suporte a toque

---


## 📄 Licença

Projeto desenvolvido para fins educacionais durante a formação em desenvolvimento web.
