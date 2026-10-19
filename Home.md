Welcome to the mapsgame wiki!

# Introdução

Um **workflow de desenvolvimento** é um conjunto de estratégias de ramificação (**branching**) adotadas em projetos de software para organizar o **versionamento**, minimizar **conflitos** e garantir a **qualidade** do **código** e do **processo** de desenvolvimento. Existem diferentes workflows propostos para atender a essas necessidades, cada um com características específicas para otimizar a gestão do projeto e o fluxo de trabalho da equipe. 

Nosso projeto irá adotar o **Gitflow Workflow**.

## Gitflow Workflow

O **Gitflow** é um modelo de branching para o Git que facilita o gerenciamento de projetos com um ciclo de vida de desenvolvimento mais complexo. Define um conjunto de regras e convenções para nomear branches e organizar o fluxo de trabalho. Proposto por Vincent Driessen, é um modelo mais estruturado, ideal para projetos de grande escala e ciclos de lançamento previsíveis.

---
## Branches Principais (permanentes)

Em vez de uma única branch `main`, o Gitflow  utiliza **duas branches permanentes** para registrar o histórico do projeto. A branch `main`, que armazena o histórico oficial de releases, sendo conveniente marcar todos os commits na branch `main` com um número de versão; e a branch `develop`, que serve como a branch de base para as novas funcionalidades, correção de bugs não críticos, e branches de `release`.

### 1. Branch `main`

A branch `main` é a branch principal do projeto. Contém o código atual em produção, e versão estável e pronto para nova(s) release(s). Todos os commits na branch `main` são marcados com um número de versão (`tag`).

### 2. Branch `develop`

A branch `develop` é a branch de desenvolvimento principal. Todas as novas features são originadas nesta branch e também devem ser mescladas nela ao final do desenvolvimento da funcionalidade. É a partir desta branch que novas branch de releases também são criadas. Os bugfixes não críticos também devem ser originados e mesclados nesta branch ao final da correção.

#### Representação gráfica das branches `main` e `develop`.
<img width="800" height="328" alt="image" src="https://github.com/user-attachments/assets/627c8f6c-ce12-4b9a-9702-79349a9e0bec" />



---
## Branches Auxiliares

### 1. Branches de Feature

Branches de `feature/` são criadas para desenvolver **novas funcionalidades**. São criadas a partir da branch `develop` e, quando finalizadas, são mescladas de volta na branch `develop`. Feature branches **nunca devem interagir diretamente** com a branch `main`.

#### Representação gráfica das branches de `feature/`.
![Imagem com as branchs princioais.](https://github.com/emerson-prof-carvalho/sismet/blob/main/docs/images/workflow/feature_branches.png)

#### Criando uma Branch de Feature

> Para **criar uma nova feature**, siga os passos abaixo.

```bash
git checkout develop  # Garante que você está na branch 'develop'
git pull origin develop  # Atualiza a branch 'develop' local com a branch 'develop' remota
git checkout -b feature/<nome-da-feature>  # Cria e muda para a nova branch 'nome-da-feature'
```

#### Desenvolvendo uma Branch de Feature

> Durante o **desenvolvimento** da nova feature, siga os passos abaixo.

1. **Diariamente**
   - Atualize a branch `develop`.
     ```bash
     git checkout develop # Garante que você está na branch develop
     git pull origin develop # Atualiza a branch develop local
     ```
   - Faça um **merge** da branch `develop` local para a sua branch de `feature` local.
     ```bash
     git checkout feature/<nome-da-feature> # Garante que você está na branch `feature/nome-da-feature`
     git branch # Verifique se está na branch `* feature/nome-da-feature`
     git merge develop # Faça o merge da branch `develop` local para a branch `feature/nome-da-feature local`<br>
     ```
     - Caso aconteça, **resolva todos os conflitos do merge** e **teste** a aplicação. 
       > 
       > Se você precisou resolver conflitos, **comite as alterações**.
       > 

2. Realize **commits locais regulares**, a medida que o desenvolvimento da feature avança (e também em casos de merges conflituosos).
   ```bash
   git status # Verifique os arquivos alterados
   git diff # Verifique as alterações nos arquivos (opcional)
   git add <arquivos-alterados/criados> # Adiciona os arquivos alterados para o commit
   git commit -m "Mensagem descritiva do commit" # Realiza o commit das alterações
   ```
3. A **cada commit local**, ou **conjunto de commits locais**, ou ainda **ao final de um dia de trabalho**, atualize a **branch de `feature/` remota** para refletir as mudanças locais (**backup do seu trabalho**).
   ```bash
   git push origin feature/<nome-da-feature> # Envia a 'feature/nome-da-feature' para o github
   ```
4. Ao **final do desenvolvimento** da feature
   - Atualize a branch `develop` local.
   - Faça um **merge** da branch `develop` local para a sua branch de `feature/` local (para verificar e resolver conflitos, se houver).
   - Atualize a branch de `feature/` remota para refletir as mudanças locais.
   - Abra um **Pull Request** da branch de `feature/` para a branch `develop`
     - No **Github**, _**crie um Pull Request**_ selecionando a branch de **origem** ('feature/nome-da-feature') e a branch de **destino** (`develop`).
       > 
       > O Pull Request vai abrir um **processo de revisão** no código desenvolvido.
       > 
5. Após o Pull Request **ser aceito** e **mergeado na branch `develop`**
   - Remova a **branch do repositório local** (branch `feature/nome-da-feature`)
     ```bash
     git branch -d feature/<nome-da-feature>
     ```
   - Remova a **branch do repositório remoto** (branch `feature/nome-da-feature`)
     ```bash
     git push origin --delete feature/<nome-da-feature>
     ```

---
### 2. Branches de Bugfix

Branches de `bugfix/` são criadas para **corrigir erros não críticos** que não vão imediatamente para a produção, mas devem fazer parte do próximo release. São criadas a partir da branch `develop` e, quando finalizadas, são mescladas de volta na branch `develop`. Bugfix branches **nunca devem interagir diretamente** com a branch `main`.

#### Criando uma Branch de Bugfix

> Para **corrigir um bug não crítico**, siga os passos abaixo.

```bash
git checkout develop  # Garante que você está na branch develop
git pull origin develop  # Atualiza a branch develop local
git checkout -b bugfix/<nome-do-bug>  # Cria e muda para a nova branch de bugfix
```

#### Desenvolvendo uma Branch de Bugfix

> Durante a **correção de um bug não crítico**, siga os mesmas práticas definidas para a criação de uma nova feature.


---
### 3. Branches de Release

Branches de `release/` são criadas a partir da branch `develop` para a **preparação de uma versão estável para produção** (release). Neste tipo de branch, são aplicadas apenas pequenos ajustes e correções de erros encontrados nos testes de homologação.

#### Representação gráfica das branches de `release/`.
![Imagem com as branchs princioais.](https://github.com/emerson-prof-carvalho/sismet/blob/main/docs/images/workflow/release_branches.png)

#### Criando uma Branch de Release

> Para **preparar uma nova release**, siga os passos abaixo.

```bash
git checkout develop  # Garante que você está na branch develop
git pull origin develop  # Atualiza a branch develop local
git checkout -b release/<versao-da-release>  # Cria e muda para a nova branch de release
```

#### Desenvolvendo uma Branch de Release

> Durante a **preparação de um nova release**, siga as mesmas práticas definidas para a correção de bugfixes. No entando, a branch base para a criação das branches de `bugfix/` é a branch de `release` (`release/versao-da-release`).

1. Para **cada bug identificado**
   - Criação de uma branch de `bugfix/` (`bugfix/<versao-da-release>/<nome-do-bug>`).
   - A **correção** do bug de release segue o **mesmo processo** que a correção de um **bug de desenvolvimento**.
   - Ao **final da correção do bug**, abre-se um **Pull Request** da branch de **origem** (`bugfix/<versao-da-release>/<nome-do-bug>`) para a branch de **destino** (`release/<versao-da-release>`).

2. Ao **corrigir todos os bugs** e finalizar a release
   -  Mergear a **branch de `release/`** (`release/<versao-da-release>`) na **branch `develop`**
      ```bash
      git checkout develop
      git pull origin develop
      git merge release/<versao-da-release>
      ```
   -  Mergear a **branch de `release/`** (`release/<versao-da-release>`) na **branch `main`**
      ```
      git checkout main
      git pull origin main
      git merge release/<versao-da-release>
      ```
   -  Cria a **tag** para a **versão da release**
      ```bash
      git checkout main
      git tag -a <versao-da-release> -m "Mensagem da release (p.e., 'Versão 1.0.0')"
      ```
   - **Envia as alterações** para o **repositório remoto** (Github)
      ```bash
      git push origin develop
      git push origin main
      git push origin --tags
      ```
   - **Remova** a branch de `release` **local**:
     ```bash
     git branch -d release/<versao-da-release>
     ```
   - **Remova** a branch de `release` **remota**:
     ```bash
     git push origin --delete release/<versao-da-release>
     ```


---
### 4. Branches de Hotfix

Esta é a única branch que deve ser criada diretamente a partir da branch `main`. Branches de `hotfix/` são criadas a partir da branch `main` para **corrigir problemas críticos em produção**. Assim que a correção for concluída, ela deve ser mergeada tanto na branch `main` quanto na branch `develop` (ou na branch de `release` atual, caso exista), para a correção entrar no código de desenvolvimento principal. A branch `main` **deve ser marcada (tag) com um número de versão atualizado**.

#### Representação gráfica das branches de `hotfix/`.
![Imagem com as branchs princioais.](https://github.com/emerson-prof-carvalho/sismet/blob/main/docs/images/workflow/hotfix_branches.png)

#### Criando uma Branch de Hotfix

> Para **corrigir** um **erro crítico**, siga os passos abaixo.

```bash
git checkout main # Garante que você está na branch main  
git pull origin main  # Atualiza a branch main local
git checkout -b hotfix/<nome-do-bug> # Cria e muda para a nova branch de hotfix
```

#### Desenvolvendo uma Branch de Hotfix

> Durante a **correção** de um bug **crítico**, siga os passos abaixo.

1. Faça as alterações necessárias para corrigir o problema **seguindo o fluxo de desenvolvimento** de um bug/feature
   ```
   # Correções de código
   git add .
   git commit -m "Corrige problema crítico de produção" 
   git push origin hotfix/<nome-do-bug> # Envia o 'hotfix/<nome-do-bug>' para o github (backup)
   ```
   - Até **terminar a correção**.

2. Ao **terminar a correção do bug**
   - **Teste localmente para garantir que o erro foi corrigido e está funcionando corretamente**.
   - Sincronização com a branch `main` (caso alguém tenha feito outros hotfixes recentemente ou uma release tenha sido lançada)
      -  Mergear a **branch de `hotfix/`** (`hotfix/<nome-do-bug>`) na **branch `main`**
         ```bash
         git checkout main
         git pull origin main
         git checkout `hotfix/<nome-do-bug>`
         git merge main
         ```
      - Enviar a branch **`hotfix/<nome-do-bug>`** para o **repositório remoto** para iniciar os **Pull Requests**
         ```bash
         git push origin `hotfix/<nome-do-bug>`
         ```
      - **Pull Request** para a **branch `main`**
         - No GitHub, crie um **Pull Request** da branch (origem) **`hotfix/<nome-do-bug>`** para a branch (destino) **`main`**.
         - Solicite **revisão** e aguarde **aprovação** e **merge**.
         - **Após o merge**, uma **nova tag** de versão **deve ser criada para identificar a correção em produção do bug crítico**
         ```bash
         git tag -a <versao-da-release> -m "Mensagem da release (hotfix) (p.e., 'Versão 1.0.1')"
         git push origin <versao-da-release>
         ```
   - **Sincronização** com a **branch `develop`**. Após o Pull Request na branch `main`, é **necessário integrar a correção também na branch `develop`** para que o problema **não volte no próximo release**.
      - **Após o merge do Pull Request** de `hotfix/<nome-do-bug>` na branch `main`, **o fluxo deve seguir os seguintes passos antes do Pull Request para a branch `develop`**.
      - **Atualize a branch develop**, para ter as alterações mais recentes
      ```bash
      git checkout develop
      git pull origin develop 
      ```
      - **Sincronize** a branch **`hotfix/<nome-do-bug>`** com branch **`develop`** (importante para **evitar conflitos no Pull Request**)
      ```bash
      git checkout `hotfix/<nome-do-bug>`
      git merge develop
      ```
      - Se **houver conflitos**, **resolva-os** e **faça o commit**.
      - **Envie** as **alterações** para o **repositório remoto** (Github)
      ```bash
      git push origin `hotfix/<nome-do-bug>`
      ```
      - No **Github**, abra um **Pull Request** da branch (origem) **`hotfix/<nome-do-bug>`** para a branch (destino) `develop`.
   - Após **atualizar** as **branchs** **`main`** e **`develop`**      
      - **Remova** a branch de `hotfix/<nome-do-bug>` **local**
      ```bash
      git branch -d `hotfix/<nome-do-bug>`
      ```
      - **Remova** a branch de `hotfix/<nome-do-bug>` **remota**
      ```bash
      git push origin --delete `hotfix/<nome-do-bug>`
      ```

# Referências
## Referências para o Git
* [A Visual Git Reference Guide](https://marklodato.github.io/visual-git-guide/index-en.html)
* Desenvolvido pelo Prof. Emerson Carvalho