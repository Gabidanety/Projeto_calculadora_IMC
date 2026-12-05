# 🧪 Calculadora de IMC — Laboratório de Townsville

Uma aplicação web interativa para cálculo do **Índice de Massa Corporal (IMC)** inspirada na estética e na paleta de cores da animação **As Meninas Superpoderosas** (*The Powerpuff Girls*).

Desenvolvida inteiramente em um único arquivo HTML utilizando **HTML5**, **CSS3** e **JavaScript Vanilla**, sem dependências ou frameworks externos.

---

## ✨ Funcionalidades

- **Cálculo de IMC em tempo real:** Calcula o índice com base no peso (`kg`) e na altura informados.
- **Alternância de unidade de altura:** Suporte para inserção da altura em centímetros (`cm`) ou metros (`m`), com conversão automática.
- **Seletor de tema das heroínas:** Alterne a paleta visual da interface entre **Florzinha**, **Lindinha** e **Docinho**.
- **Escala Elemento X:** Indicador visual dinâmico que posiciona o resultado entre as faixas *Abaixo*, *Ideal*, *Sobrepeso* e *Obesidade*.
- **Faixa de Peso Ideal:** Calcula automaticamente o intervalo de peso saudável (`IMC 18,5 – 24,9`) correspondente à altura informada.
- **Registros Recentes:** Histórico das últimas medições realizadas na sessão, com opção para limpar os registros.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** (estrutura semântica e ícones SVG embutidos)
- **CSS3** (CSS Custom Properties / variáveis de tema, Flexbox e CSS Grid)
- **JavaScript Vanilla** (manipulação do DOM, cálculos e gerenciamento de estado em memória)

---

## 📁 Estrutura do Projeto

```text
├── index.html   # Aplicação completa (HTML, CSS e JavaScript)
└── README.md    # Documentação do repositório
```

---

## 🚀 Como Executar

1. Clone este repositório ou baixe os arquivos:
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   ```
2. Acesse a pasta do projeto:
   ```bash
   cd seu-repositorio
   ```
3. Abra o arquivo `index.html` diretamente no navegador de sua preferência (ou utilize a extensão *Live Server* no VS Code).

---

## 📐 Fórmula Utilizada

$$\text{IMC} = \frac{\text{peso (kg)}}{\text{altura (m)}^2}$$

| Faixa de IMC | Classificação |
| :--- | :--- |
| `< 18,5` | Abaixo do peso |
| `18,5 – 24,9` | Peso Ideal |
| `25,0 – 29,9` | Sobrepeso |
| `≥ 30,0` | Obesidade |

---

> **Nota:** Esta aplicação tem caráter exclusivamente informativo e educacional, não substituindo avaliação médica ou nutricional.