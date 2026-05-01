# 📚 Revisão N1 — EADS

Plataforma de estudo interativa para revisão da **N1 de EADS** (Engenharia e Análise de Desenvolvimento de Sistemas). Desenvolvida em HTML/CSS/JavaScript puro, roda direto no navegador sem precisar de servidor.

---

## 🧭 Disciplinas Cobertas

| Disciplina | Tópicos Principais |
|---|---|
| ⚙️ **Sistemas Distribuídos** | Teorema CAP, Microsserviços, Docker, Kubernetes, Kafka |
| 💻 **Programação Web** | HTTP, Arquitetura 3 Camadas, HTML5, CSS (Box Model, Flexbox) |
| 🔧 **Fábrica de Software** | PMBOK, 5 Fases de Projeto, Tipos de Manutenção, Reengenharia |
| ⭐ **Design Thinking** | 5 Etapas, Personas, Brainstorming, Prototipação, Priorização |

---

## ✨ Funcionalidades

- **Resumos interativos** com acordeões, tabelas e diagramas de fluxo
- **Flashcards** com carrossel interativo — clique para virar o cartão e marque se sabia ou não
- **Quiz com 50+ questões** — feedback visual em tempo real com explicações
- **Checklists de estudo** com progresso salvo no navegador (`localStorage`)
- **Anéis de progresso** por disciplina no topo da página
- Design escuro responsivo com glassmorphism

---

## 🚀 Como Usar

1. Clone o repositório:
   ```bash
   git clone https://github.com/kahuasantos1-ui/revisao-EAD-N1.git
   ```
2. Abra o arquivo `revisao-provas-EADS.html` no navegador
3. Navegue pelas abas e comece a estudar!

> Não precisa instalar nada. Funciona 100% offline.

---

## 📂 Estrutura

```
revisao-EAD-N1/
└── revisao-provas-EADS.html   # Arquivo único com toda a plataforma
```

---

## 🗂️ Conteúdo por Disciplina

### ⚙️ Sistemas Distribuídos
- Definição de Tanenbaum e características (D-A-E-T-T)
- Desafios: sincronização (Relógios de Lamport), consistência, tolerância a falhas
- Teorema CAP (Consistência, Disponibilidade, Tolerância a Partição)
- Evolução: Monolito → SOA → Microsserviços
- Padrões: API Gateway, Circuit Breaker, Service Discovery, SAGA
- Tecnologias: Docker, Kubernetes, Kafka, Redis

### 💻 Programação Web
- Arquitetura cliente-servidor, HTTP/HTTPS
- Métodos HTTP: GET, POST, PUT, PATCH, DELETE
- Códigos de status: 200, 201, 301, 404, 500
- Arquitetura em 3 camadas (Apresentação / Lógica / Dados)
- HTML5: estrutura básica, tags semânticas, novidades
- CSS: seletores, Box Model, Flexbox

### 🔧 Fábrica de Software
- Crise do Software (1960-70) e origem da Engenharia de Software
- 5 fases do gerenciamento: Iniciação → Planejamento → Execução → Monitoramento → Encerramento
- PMBOK: Tríplice Restrição (Escopo + Tempo + Custo) e 10 áreas de conhecimento
- 5 tipos de manutenção (C-A-E-P-E): Corretiva, Adaptativa, Evolutiva, Preditiva, Emergencial
- Reengenharia: Engenharia Reversa → Reestruturação → Engenharia Avante

### ⭐ Design Thinking
- Processo iterativo centrado no usuário
- 5 etapas: Empatizar → Definir → Idear → Prototipar → Testar
- Técnicas de empatia: Mapa de Empatia, Personas, Jornada do Usuário
- Técnicas de ideação: Brainstorming, SCAMPER, Crazy 8s
- Prototipação: baixa, média e alta fidelidade
- Ferramentas de priorização: Matriz Impacto × Esforço, Dot Voting, 5 Porquês

---

## 🛠️ Tecnologias

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

- HTML5 + CSS3 + JavaScript puro (sem frameworks)
- Google Fonts: Inter + JetBrains Mono
- Armazenamento: `localStorage` para persistência do progresso

---

*Feito para facilitar os estudos — bons estudos!*
