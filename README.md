<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0d1117,55:35156b,100:813dd1&text=Sistema%20de%20Sorteio&fontColor=ffffff&fontSize=42&fontAlignY=40&desc=Desenvolvimento%20Backend%20%7C%20Java%20%7C%20Aleatoriedade&descAlignY=62&descSize=16" width="100%" alt="Sistema de Sorteio"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-Backend-813dd1?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/L%C3%B3gica-Gera%C3%A7%C3%A3o_Aleat%C3%B3ria-813dd1?style=for-the-badge&logo=visualstudiocode&logoColor=white"/>
  <img src="https://img.shields.io/badge/Console-Application-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
</p>

<p align="center">
  <b>Aplicação desenvolvida em Java para realização de sorteios aleatórios de itens ou números a partir de listas e parâmetros configuráveis.</b>
</p>

---

## 📌 Sobre o projeto

O **Sistema de Sorteio (Lottery System)** é uma aplicação de console desenvolvida em Java com o objetivo de automatizar sorteios de forma simples, rápida e imparcial.

A ferramenta permite que o usuário configure os parâmetros da rodada — definindo a quantidade de sorteios e os itens ou números participantes — e realiza a seleção aleatória exibindo os resultados diretamente no terminal.

---

## 🎯 Objetivos

- Aplicar conceitos fundamentais da linguagem Java e lógica de programação.
- Utilizar algoritmos de geração de números pseudoaleatórios para garantir imparcialidade nos sorteios.
- Manipular coleções ou listas de itens e números predefinidos.
- Oferecer uma interface de console simples e flexível para configurar a quantidade de sorteios e participantes.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| **Java** | Linguagem principal para implementação da lógica de sorteio, laços e controle de fluxo |
| **Java Standard Library (`java.util`)** | Leitura de configurações do usuário (`Scanner`), sorteio aleatório (`Random`) e manipulação de listas (`ArrayList` / `Arrays`) |

---

## 🏗️ Arquitetura e estrutura

A aplicação organiza o fluxo de configuração, processamento aleatório e exibição em uma estrutura direta:

- **Configuração de Parâmetros:** Captura os itens ou faixa numérica definida pelo usuário, bem como a quantidade de sorteios a serem realizados.
- **Motor de Sorteio (`Random`):** Gera índices ou valores aleatórios dentro dos limites estabelecidos para selecionar os ganhadores de cada rodada.
- **Exibição de Resultados:** Apresenta os itens ou números sorteados de forma clara no console.

<pre>
Sistema-de-Sorteio/
├── src/
│   └── App.java        # Código-fonte principal com a configuração e lógica do sorteio
├── bin/
│   └── App.class       # Bytecode compilado da aplicação
└── README.md           # Documentação do repositório
</pre>

---

## ⚙️ Pré-requisitos

Para executar o projeto localmente, é necessário ter:

- **Java JDK** (versão 11 ou superior) instalado e configurado nas variáveis de ambiente.
- IDE de desenvolvimento, como **Visual Studio Code** (com *Extension Pack for Java*), **IntelliJ IDEA** ou **Eclipse**.
- Git instalado para clonar o repositório.

---

## 🚀 Como executar o projeto

### 1. Clone o repositório

<pre>
git clone https://github.com/GuxtaPires/Sistema-de-Sorteio.git
</pre>

### 2. Acesse a pasta do projeto

<pre>
cd Sistema-de-Sorteio
</pre>

### 3. Compile e execute a aplicação

Compile o arquivo principal e execute pelo terminal a partir da pasta `src`:

<pre>
cd src
javac App.java
java App
</pre>

*(Alternativamente, abra o projeto na sua IDE e execute o método `main` da classe `App`).*

---

## 📚 Conhecimentos aplicados

O desenvolvimento deste projeto envolve conceitos essenciais da programação em Java:

- Geração de valores aleatórios utilizando a classe `Random` (`nextInt`).
- Manipulação de arrays ou listas dinâmicas (`List` / `ArrayList`) para armazenamento dos itens participantes.
- Estruturas de repetição (`for` / `while`) para execução de múltiplos sorteios sequenciais.
- Captura e tratamento de entradas via console utilizando `Scanner`.

---

## 🔮 Possíveis evoluções

- Opção de sorteio sem repetição (removendo ou marcando itens já sorteados na mesma rodada).
- Importação de listas de participantes a partir de arquivos externos (`.txt` ou `.csv`).
- Exportação automática do histórico e comprovante dos resultados sorteados.
- Criação de interface gráfica desktop com JavaFX ou aplicação web interativa.

---

## 👨‍💻 Desenvolvedor

**Gustavo Pires**

Estudante e profissional da área de tecnologia, com interesse em desenvolvimento de software, análise de dados, Business Intelligence e automação de processos.

<p align="left">
  <a href="https://github.com/GuxtaPires">
    <img src="https://img.shields.io/badge/GitHub-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/gustavodasilvapires">
    <img src="https://img.shields.io/badge/LinkedIn-813dd1?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <i>Projeto desenvolvido para praticar lógica de programação, manipulação de listas e geração aleatória em Java.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:813dd1,55:35156b,100:0d1117&section=footer" width="100%" alt="Footer"/>
</p>
