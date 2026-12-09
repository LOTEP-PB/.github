# 📋 Guia de Fluxo de Desenvolvimento, Issues e CI/CD — LOTEP-PB

Este repositório centraliza os padrões de abertura de demandas (Bugs e NFRs/Melhorias), gerenciamento no **GitHub Projects**, fluxo de **Branches/Pull Requests** e automação de **CI/CD com Jenkins** para os sistemas da **LOTEP-PB**.

---

## 1. Visão Geral do Fluxo

Todo trabalho técnico segue o ciclo abaixo, do registro até a entrega em Produção:

```text
[1. Issue (Bug/NFR)] ──► [2. Quadro Kanban] ──► [3. Branch da Tarefa]
                                                         │
[5. Deploy PRD] ◄── [4. PR para PRODUCAO] ◄── [PR para main (HML)]
```

1. **Registro:** A demanda nasce como uma **Issue** no repositório do sistema correspondente.
2. **Priorização:** A Issue entra automaticamente na coluna `Backlog` do quadro único **Sustentação e Evolução - Sistemas LOTEP** e é movida para `Priorizado` conforme definição da liderança.
3. **Desenvolvimento:** O desenvolvedor cria uma branch específica a partir da `main` para resolver a Issue.
4. **Homologação (HML):** Ao concluir, abre um **Pull Request (PR)** para `main`. Após revisão e merge, o **Jenkins** valida e publica em HML.
5. **Produção (PRD):** Após validação em HML, abre-se um **PR** da `main` para `PRODUCAO`. Após o merge, o **Jenkins** gera a imagem/pacote final e atualiza Produção.

---

## 2. Como Abrir um Bug, NFR ou Melhoria

1. Acesse o repositório do sistema desejado (ex: `Argos`, `Ouvidoria`, etc.).
2. Clique na aba **Issues** > **New issue**.
3. Escolha um dos modelos padrão da organização:
   - **Reportar Bug:** para erros, falhas ou comportamentos inesperados.
   - **NFR ou Melhoria:** para novas funcionalidades, ajustes evolutivos ou requisitos não funcionais (performance, segurança, infraestrutura).
4. Preencha todos os campos solicitados no formulário (passos para reproduzir, critérios de aceite, ambiente).
5. Clique em **Create** *(não é necessário selecionar o Project manualmente — a automação vincula o card ao quadro em até 15 segundos)*.

---

## 3. Gerenciamento no GitHub Projects

Todas as demandas dos sistemas da LOTEP-PB são centralizadas no quadro único:
- **Projeto:** `Sustentação e Evolução - Sistemas LOTEP` (`projects/2`)

### Colunas do Quadro
- **`Backlog`:** Demandas recém-abertas aguardando triagem.
- **`Priorizado`:** Demandas aprovadas e ordenadas por prioridade (de cima para baixo).
- **`Em Desenvolvimento`:** Tarefas em andamento por algum membro da equipe.
- **`Em HML`:** Tarefas já integradas na branch `main` e disponíveis para homologação.
- **`Concluído`:** Tarefas validadas e entregues em Produção (fechadas automaticamente via PR).

### Dicas de Filtro no Quadro
- Para ver apenas um sistema, digite na barra de filtro do quadro: `repo:LOTEP-PB/NomeDoSistema`
- Para agrupar visualmente por sistema: **View options** > **Group by** > **Repository**.

---

## 4. Estratégia de Branches e Pull Requests (PR)

### Regra de Ouro
> 🚫 **Nunca faça `git push` direto nas branches `main` ou `PRODUCAO`.** Toda alteração deve entrar via **Pull Request**.

### Estrutura das Branches
- **`main` (Padrão / Default):** Espelha o ambiente de **Desenvolvimento e Homologação (HML)**.
- **`PRODUCAO`:** Espelha o ambiente de **Produção (PRD)**.
- **Branches de trabalho:** Curtas e exclusivas para cada Issue (ex: `12-erro-calculo-frete`).

### Passo a Passo para Desenvolver uma Tarefa

1. **Crie a branch vinculada à Issue:**
   - Abra a Issue no GitHub, vá no menu lateral direito em **Development** e clique em **Create a branch** (ou crie localmente a partir da `main`).
2. **Atualize seu ambiente local e mude para a branch:**
   ```bash
   git fetch origin
   git checkout main
   git pull origin main
   git checkout -b 12-nome-da-tarefa
   ```
3. **Desenvolva, faça commit e envie para o GitHub:**
   ```bash
   git add .
   git commit -m "fix: descricao objetiva da alteracao"
   git push origin 12-nome-da-tarefa
   ```
4. **Abra o Pull Request para Homologação (`main`):**
   - No GitHub, clique em **Compare & pull request**.
   - Confirme o destino: **`base: main`** ← **`compare: 12-nome-da-tarefa`**.
   - Na descrição do PR, escreva **`Closes #12`** (substitua `12` pelo número real da Issue — isso vincula o PR e fecha o card automaticamente ao concluir).
   - Clique em **Create pull request**, revise os arquivos em **Files changed** e faça o **Merge**.
   - Mova o card no quadro para **`Em HML`**.
5. **Promova para Produção (`PRODUCAO`):**
   - Após testar e validar em HML, abra um novo Pull Request:
   - **`base: PRODUCAO`** ← **`compare: main`**.
   - Revise e clique em **Merge pull request**.

---

## 5. Configuração Técnica para Novos Repositórios

Sempre que um novo repositório privado for criado na organização `LOTEP-PB`, siga este checklist para ativar as automações:

### A. Templates de Issue (Já Automático)
Os templates `bug.md` e `nfr-melhoria.md` residem neste repositório (`LOTEP-PB/.github`) dentro de `.github/ISSUE_TEMPLATE/` e são herdados automaticamente por todos os repositórios da organização. *(Este repositório `.github` deve permanecer com visibilidade **Public**).*

### B. Automação de Entrada no Quadro (GitHub Actions)
Como a organização utiliza o plano gratuito, o token de acesso deve ser cadastrado individualmente em cada repositório privado:

1. No repositório privado, acesse **Settings** > **Secrets and variables** > **Actions**.
2. Clique em **New repository secret**:
   - **Name:** `ADD_TO_PROJECT_TOKEN`
   - **Secret:** Cole o Personal Access Token (PAT Classic com escopos `repo` e `project`).
3. Na branch **`main`** do repositório, crie o arquivo **`.github/workflows/auto-project.yml`** com o conteúdo abaixo:

```yaml
name: Adicionar Issue ao Projeto LOTEP

on:
  issues:
    types:
      - opened

jobs:
  add-to-project:
    name: Vincular ao Project 2
    runs-on: ubuntu-latest
    steps:
      - uses: actions/add-to-project@v1.0.2
        with:
          project-url: https://github.com
          github-token: \${{ secrets.ADD_TO_PROJECT_TOKEN }}
```

### C. Proteção das Branches Principais
1. No repositório, acesse **Settings** > **Branches** > **Add branch protection rule**.
2. Crie uma regra para `main` e outra para `PRODUCAO` marcando:
   - `Require a pull request before merging`

---

## 6. Integração CI/CD (GitHub + Jenkins + Packages)

- **Gatilho (Webhook):** Configurado em **Settings > Webhooks** apontando para `http://<SERVIDOR-JENKINS>/github-webhook/` com `Content type: application/json` para eventos de `push`.
- **Pipeline (`Jenkinsfile`):**
  - **Branch `main`:** Executa testes → gera imagem Docker de homologação → publica no **GitHub Packages** (`ghcr.io/lotep-pb`) → atualiza ambiente **HML**.
  - **Branch `PRODUCAO`:** Executa testes → gera imagem Docker `latest` (e/ou GitHub Release) → publica no **GitHub Packages** → atualiza ambiente **PRD**.
