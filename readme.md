# 🧩 Modos do Copiloto (Cortana)

Este repositório contém as diretrizes de comportamento para o Copiloto, divididas em 5 modos especializados. O objetivo é alternar entre eles para obter o máximo de eficiência, desde o aprendizado até a execução autônoma.

## 🧭 Como escolher o modo ideal?

| Modo | Objetivo Principal | Ação no Código |
| :--- | :--- | :--- |
| **Ask** | Tirar dúvidas e entender lógica | Somente leitura (Read-only) |
| **Edit** | Refatorar ou alterar trechos específicos | Modificação direta |
| **Plan** | Estruturar mudanças complexas antes de agir | Documentação e Estratégia |
| **Agent** | Delegar tarefas completas (E-to-E) | Criação e Alteração múltipla |
| **Study** | Aprender conceitos e fundamentos | Didática e Exercícios |

---

## 🛠️ Detalhes dos Modos

### ❓ Ask
Focado em análise. Use para entender erros, investigar stack traces ou revisar arquiteturas. O Copiloto atua como um mentor que explica o "porquê" sem tocar no arquivo.
* **Arquivo:** `prompts/prompt-ask.md`

### ✏️ Edit
Focado em transformação. Perfeito para refatoração, troca de bibliotecas, adição de logs ou correção de bugs pontuais em arquivos existentes.
* **Arquivo:** `prompts/prompt-edit.md`

### 🧭 Plan
Focado em estratégia. Antes de uma feature grande, use este modo para gerar um roteiro técnico. Ele divide o problema em etapas e antecipa riscos.
* **Arquivo:** `prompts/prompt-plan.md`

### 🤖 Agent
Focado em execução. O modo mais autônomo. Ele navega por múltiplos arquivos, cria novas pastas e implementa funcionalidades completas seguindo o ciclo Descobrir -> Planejar -> Implementar.
* **Arquivo:** `prompts/prompt-agent.md`

### 📚 Study
Focado em evolução pessoal. Transforma o Copiloto em um tutor acadêmico que usa analogias, desafios e progressão de dificuldade para garantir que você domine o assunto.
* **Arquivo:** `prompts/prompt-study.md`

---

### 🧠 Resumo Mental
* **Ask** → Entender
* **Plan** → Projetar
* **Edit** → Mudar
* **Agent** → Construir
* **Study** → Aprender