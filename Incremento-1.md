# Especificação de Engenharia de Software — Incremento 1 (Synple)

Documento elaborado conforme as diretrizes e padrões acadêmicos da disciplina **Projeto e Desenvolvimento de Sistemas II (IFSP Câmpus Barretos)** para o **Incremento 1**.

---

## 1. Diagrama de Casos de Uso

Abaixo está a representação dos atores e casos de uso do Incremento 1:

```mermaid
flowchart LR
  subgraph Atores
    AdminSys["Administrador do Sistema"]
    AdminOrg["Administrador da Organização"]
    User["Usuário Comum"]
  end

  subgraph Incremento 1 - Gestão e Acesso
    UC01(["UC01 - Cadastrar Organização"])
    UC02(["UC02 - Aprovar/Rejeitar Organização"])
    UC03(["UC03 - Gerenciar Organizações do Sistema"])
    UC04(["UC04 - Autocadastro e Login de Usuário"])
    UC05(["UC05 - Solicitar Entrada em Organização"])
    UC06(["UC06 - Decidir Acesso e Gerenciar Membros"])
    UC07(["UC07 - Cadastrar Comissão/Grupo"])
    UC08(["UC08 - Gerenciar Comissões"])
    UC09(["UC09 - Gerenciar Equipe da Comissão"])
    UC10(["UC10 - Gerenciar Perfil, Senha e Tema"])
    UC11(["UC11 - Monitorar Subsistemas e Relatórios"])
  end

  User --> UC01
  User --> UC04
  User --> UC05
  User --> UC10

  AdminOrg --> UC06
  AdminOrg --> UC07
  AdminOrg --> UC08
  AdminOrg --> UC09

  AdminSys --> UC02
  AdminSys --> UC03
  AdminSys --> UC11
```

---

## 2. Especificação dos Casos de Uso (Formulário Padrão)

---

### UC01: Cadastrar Organização
* **Identificador:** UC01
* **Nome:** Cadastrar Organização
* **Requisitos Funcionais Associados:** RF01
* **Atores:** Usuário Comum
* **Sumário:** Permite que qualquer usuário cadastrado submeta uma organização para análise, informando Nome e CNPJ.
* **Pré-condições:** O usuário deve estar autenticado no sistema.
* **Pós-condições:** A organização é registrada com o status `PENDING` (Pendente) aguardando avaliação do Administrador do Sistema.
* **Fluxo Principal:**
  1. O usuário acessa a opção "Minha organização" / "Criar organização".
  2. O sistema apresenta o formulário solicitando Nome e CNPJ.
  3. O usuário digita o nome e o CNPJ (com máscara automática `00.000.000/0000-00`).
  4. O usuário aciona "Enviar cadastro".
  5. O sistema valida se o nome foi preenchido e se o CNPJ possui exatamente 14 dígitos válidos.
  6. O sistema verifica a inexistência de duplicidade de CNPJ.
  7. O sistema grava a organização associando o usuário como criador (`ownerId`) e define status `PENDING`.
  8. O sistema exibe mensagem de sucesso informando que o cadastro aguarda aprovação.
* **Fluxos Alternativos:**
  * *FA01 - Organização em análise:* Se o usuário já possuir uma organização submetida ainda em status `PENDING`, o sistema permite cadastrar outra ou acompanhar o status na listagem.
* **Exceções:**
  * *EX01 - Campos obrigatórios ausentes:* Sistema emite alerta "Informe o nome e o CNPJ da organização".
  * *EX02 - CNPJ incompleto ou inválido:* Sistema emite alerta "O CNPJ deve conter 14 dígitos".
  * *EX03 - CNPJ duplicado:* Sistema emite alerta "Já existe uma organização com este CNPJ".

---

### UC02: Aprovar ou Rejeitar Organização
* **Identificador:** UC02
* **Nome:** Autorizar ou Rejeitar Organização
* **Requisitos Funcionais Associados:** RF02
* **Atores:** Administrador do Sistema
* **Sumário:** O Administrador do Sistema analisa solicitações de novas organizações e decide por aprovação ou recusa.
* **Pré-condições:** Estar autenticado como Administrador do Sistema; existir pelo menos uma organização em estado `PENDING`.
* **Pós-condições:** Caso aprovada, a organização muda para `APPROVED` e o usuário criador torna-se Administrador da Organização. Caso recusada, muda para `REJECTED`.
* **Fluxo Principal:**
  1. O Administrador do Sistema acessa a aba "Gestão".
  2. O sistema lista as organizações cadastradas destacando as pendentes com as opções "Aprovar" e "Recusar".
  3. O administrador escolhe "Aprovar" na organização desejada.
  4. O sistema atualiza o status da organização para `APPROVED`.
  5. O sistema atualiza os privilégios contextuais do criador, permitindo que ele acerte comissões e membros.
* **Fluxos Alternativos:**
  * *FA01 - Recusa da organização:* No passo 3, o administrador aciona "Recusar". O sistema atualiza o status para `REJECTED`.
* **Exceções:**
  * Nenhuma.

---

### UC03: Gerenciar Comissões e Grupos de Trabalho
* **Identificador:** UC03
* **Nome:** Gerenciar Comissões / Grupos de Trabalho
* **Requisitos Funcionais Associados:** RF09, RF10
* **Atores:** Administrador da Organização
* **Sumário:** Permite criar comissões/grupos de trabalho vinculados à sua organização aprovada, editar dados, alterar situação (Ativa/Inativa) ou excluí-las.
* **Pré-condições:** O usuário deve ser criador de uma organização com status `APPROVED`.
* **Pós-condições:** Comissão cadastrada, editada, alternada ou removida junto às associações de sua equipe.
* **Fluxo Principal:**
  1. O Administrador da Organização acessa a aba "Comissões" ou "Minha Organização -> Gerenciar comissões".
  2. O sistema exibe o formulário de cadastro e a lista de comissões existentes da organização ativa.
  3. O administrador preenche Nome, seleciona o Tipo ("Comissão", "Grupo de Trabalho", "Comitê", "Subcomissão") e Descrição.
  4. O administrador aciona "Criar comissão".
  5. O sistema valida os campos, garante unicidade de nome dentro da organização e grava a nova comissão como `ACTIVE`.
  6. A comissão é incluída na listagem e fica disponível para montagem da equipe.
* **Fluxos Alternativos:**
  * *FA01 - Edição de comissão:* O administrador clica em "Editar", altera nome/tipo/descrição/status e confirma em "Salvar alterações".
  * *FA02 - Alternar ativação:* O administrador clica em "Inativar" ou "Ativar". O sistema altera a situação operacional.
  * *FA03 - Exclusão:* O administrador clica em "Excluir". O sistema exibe confirmação e, ao aceitar, exclui a comissão e desvincula os membros associados.
* **Exceções:**
  * *EX01 - Nome ausente:* Sistema avisa "Informe o nome da comissão ou grupo de trabalho".
  * *EX02 - Nome duplicado na mesma organização:* Sistema avisa "Já existe outra comissão com este nome nesta organização".

---

### UC04: Gerenciar Equipe da Comissão
* **Identificador:** UC04
* **Nome:** Gerenciar Equipe da Comissão
* **Requisitos Funcionais Associados:** RF11
* **Atores:** Administrador da Organização
* **Sumário:** Permite alocar usuários pertencentes à organização dentro de uma comissão, atribuir papéis (Membro / Coordenador) e remover participantes.
* **Pré-condições:** Existir ao menos uma comissão cadastrada e membros aprovados na organização.
* **Pós-condições:** Vínculos de membresia e papéis atualizados.
* **Fluxo Principal:**
  1. O Administrador da Organização seleciona uma comissão na listagem.
  2. O sistema exibe a seção "Equipe da comissão" contendo os membros já integrados e os membros da organização disponíveis para inclusão.
  3. O administrador localiza o usuário desejado e aciona "+ Adicionar".
  4. O sistema vincula o usuário à comissão com papel inicial `MEMBER` (Membro).
  5. A lista de equipe é atualizada em tempo real.
* **Fluxos Alternativos:**
  * *FA01 - Promover a Coordenador / Rebaixar a Membro:* O administrador aciona "Tornar Coordenador" ou "Tornar Membro". O sistema atualiza o papel funcional do membro na comissão.
  * *FA02 - Remover da equipe:* O administrador aciona "Remover". O sistema desvincula o usuário da comissão.
* **Exceções:**
  * *EX01 - Usuário já alocado:* Não é exibido na lista de disponíveis; tentativa de inserção duplicada é rejeitada.

---

### UC05: Solicitar e Gerenciar Acessos à Organização
* **Identificador:** UC05
* **Nome:** Solicitar Entrada e Decidir Acessos
* **Requisitos Funcionais Associados:** RF06, RF07, RF08
* **Atores:** Usuário Comum, Administrador da Organização
* **Sumário:** Usuários solicitam acesso a organizações aprovadas; o administrador da respectiva organização aprova, recusa, altera o papel (Ex.: Membro, Gestor) ou revoga o acesso.
* **Pré-condições:** Organização deve estar aprovada (`APPROVED`).
* **Pós-condições:** Solicitação gerada com status `PENDING` ou atualizada para `APPROVED`/`REJECTED`/`REVOKED`.
* **Fluxo Principal:**
  1. O usuário localiza a organização na tela "Organizações" e clica em "Solicitar entrada".
  2. O sistema verifica se já não existe solicitação prévia e cria um registro com status `PENDING`.
  3. O Administrador da Organização acessa "Minha organização" e visualiza a solicitação na área "Solicitações pendentes".
  4. O administrador clica em "Aprovar".
  5. O usuário é incluído como membro formal da organização.
* **Fluxos Alternativos:**
  * *FA01 - Recusa da solicitação:* Administrador clica em "Recusar". Status passa a `REJECTED`.
  * *FA02 - Revogação de acesso:* Administrador clica em "Remover membro". Usuário perde acesso e é desvinculado de todas as comissões.
* **Exceções:**
  * *EX01 - Solicitação duplicada:* O sistema bloqueia com a mensagem "Este usuário já possui uma solicitação ou acesso nesta organização".

---

### UC06: Autenticação, Perfil e Credenciais
* **Identificador:** UC06
* **Nome:** Autocadastro, Login e Gestão de Perfil
* **Requisitos Funcionais Associados:** RF05, RF12, RF13, RF14, RF15
* **Atores:** Usuário Comum, Administrador do Sistema
* **Sumário:** Registro de novos usuários com validação, login com conferência rigorosa de senha, edição de dados (com máscara de telefone), troca de senha validada e seleção de tema.
* **Pré-condições:** Nenhuma para cadastro/login; autenticado para edição de perfil.
* **Pós-condições:** Conta criada ou autenticada; perfil atualizado no armazenamento.
* **Fluxo Principal:**
  1. No registro: usuário informa Nome, E-mail, Telefone (máscara automática), Senha (mínimo 6 dígitos) e Confirmação.
  2. O sistema valida unicidade de e-mail e confere se a senha e a confirmação coincidem.
  3. O usuário é cadastrado e automaticamente autenticado.
  4. No login: usuário digita e-mail e senha. O sistema valida se a senha coincide com a cadastrada.
  5. Em "Perfil": usuário pode editar nome, e-mail e telefone, ou alterar sua senha digitando a senha atual correta e a nova senha.
* **Exceções:**
  * *EX01 - Senha incorreta no login:* Sistema rejeita acesso e alerta "Senha incorreta: A senha informada não confere".
  * *EX02 - Senha atual errada na alteração:* Sistema bloqueia atualização e alerta "Senha atual incorreta".
  * *EX03 - E-mail já existente:* Sistema avisa "E-mail já cadastrado".

---

## 3. Diagrama de Classes e Dicionário de Dados

### 3.1 Diagrama de Classes UML

```mermaid
classDiagram
  class User {
    +String id
    +String name
    +String email
    +String phone
    +String password
    +String systemRole
    +String theme
    +DateTime createdAt
    +login(password) Boolean
    +updateProfile(name, email, phone) void
    +updatePassword(currentPass, newPass) Boolean
  }

  class Organization {
    +String id
    +String name
    +String document
    +String ownerId
    +String status
    +DateTime createdAt
    +approve() void
    +reject() void
  }

  class AccessRequest {
    +String id
    +String organizationId
    +String userId
    +String status
    +String organizationRole
    +DateTime createdAt
    +approve() void
    +reject() void
    +revoke() void
  }

  class Commission {
    +String id
    +String organizationId
    +String name
    +String type
    +String description
    +String status
    +DateTime createdAt
    +activate() void
    +inactivate() void
  }

  class CommissionMember {
    +String commissionId
    +String userId
    +String role
    +DateTime addedAt
    +setRole(newRole) void
  }

  class SystemStatus {
    +Boolean initialized
    +DateTime initializedAt
    +List~Subsystem~ subsystems
    +restartSubsystem(id) void
    +resetData() void
  }

  User "1" -- "0..*" Organization : cria / administra
  Organization "1" -- "0..*" Commission : possui
  Organization "1" -- "0..*" AccessRequest : recebe
  User "1" -- "0..*" AccessRequest : solicita
  Commission "1" -- "0..*" CommissionMember : contém
  User "1" -- "0..*" CommissionMember : participa
```

### 3.2 Dicionário de Dados das Classes

| Entidade / Atributo | Tipo de Dado | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- |
| **User.id** | String (UUID) | Sim | Identificador único do usuário. |
| **User.name** | String (100) | Sim | Nome completo do usuário. |
| **User.email** | String (120) | Sim | E-mail corporativo ou pessoal (único, normalizado em minúsculas). |
| **User.phone** | String (20) | Não | Telefone/celular formatado com DDD: `(00) 00000-0000`. |
| **User.password** | String (Hash) | Sim | Senha do usuário (armazenada com hash Bcrypt no backend). |
| **User.systemRole** | String (20) | Sim | Papel global no sistema: `SYSTEM_ADMIN` ou `USER`. |
| **User.theme** | String (10) | Sim | Preferência de interface: `LIGHT` ou `DARK`. |
| **Organization.id** | String (UUID) | Sim | Identificador único da organização. |
| **Organization.name**| String (120) | Sim | Nome fantasia ou razão social da organização. |
| **Organization.document**| String (18) | Sim | CNPJ único da organização formatado: `00.000.000/0000-00`. |
| **Organization.ownerId**| String (UUID) | Sim | Referência ao usuário criador/administrador da organização. |
| **Organization.status** | String (20) | Sim | Situação de autorização: `PENDING`, `APPROVED`, `REJECTED`, `REVOKED`. |
| **Commission.id** | String (UUID) | Sim | Identificador único da comissão/grupo. |
| **Commission.organizationId**| String (UUID)| Sim | Chave estrangeira da organização mantenedora. |
| **Commission.name** | String (100) | Sim | Nome da comissão ou grupo de trabalho. |
| **Commission.type** | String (50) | Sim | Categoria: `Comissão`, `Grupo de Trabalho`, `Comitê`, `Subcomissão`. |
| **Commission.status**| String (20) | Sim | Situação operacional: `ACTIVE` ou `INACTIVE`. |
| **CommissionMember.commissionId**| String (UUID)| Sim | Referência à comissão associada. |
| **CommissionMember.userId** | String (UUID)| Sim | Referência ao usuário participante. |
| **CommissionMember.role** | String (20) | Sim | Papel do membro: `COORDINATOR` ou `MEMBER`. |

---

## 4. Diagrama Relacional (DER / MER) e Dicionário do Banco de Dados

### 4.1 Diagrama Físico Relacional (PostgreSQL)

O banco de dados relacional oficial do Synple é o **PostgreSQL**, modelado com suporte a integridade referencial e fusos horários via ORM **Sequelize**:

```mermaid
erDiagram
  USERS ||--o{ ORGANIZATIONS : "administra (owner_id)"
  USERS ||--o{ ACCESS_REQUESTS : "solicita (user_id)"
  ORGANIZATIONS ||--o{ ACCESS_REQUESTS : "recebe (organization_id)"
  ORGANIZATIONS ||--o{ COMMISSIONS : "possui (organization_id)"
  COMMISSIONS ||--o{ COMMISSION_MEMBERS : "possui (commission_id)"
  USERS ||--o{ COMMISSION_MEMBERS : "integra (user_id)"

  USERS {
    uuid id PK
    varchar_120 name
    varchar_150 email UK
    varchar_20 phone
    varchar_255 password_hash
    varchar_30 system_role
    varchar_10 theme
    timestamptz created_at
    timestamptz updated_at
  }

  ORGANIZATIONS {
    uuid id PK
    varchar_150 name
    varchar_18 document UK
    uuid owner_id FK
    varchar_20 status
    timestamptz created_at
    timestamptz updated_at
  }

  ACCESS_REQUESTS {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    varchar_20 status
    varchar_30 organization_role
    timestamptz created_at
    timestamptz updated_at
  }

  COMMISSIONS {
    uuid id PK
    uuid organization_id FK
    varchar_120 name
    varchar_50 type
    text description
    varchar_20 status
    timestamptz created_at
    timestamptz updated_at
  }

  COMMISSION_MEMBERS {
    uuid commission_id PK,FK
    uuid user_id PK,FK
    varchar_20 role
    timestamptz created_at
  }
```

### 4.2 Dicionário de Dados do Banco de Dados Relacional (PostgreSQL)

#### Tabela `users`
* `id` (`UUID`, PRIMARY KEY, DEFAULT `gen_random_uuid()`): Identificador único da tupla.
* `name` (`VARCHAR(120)`, NOT NULL): Nome do usuário.
* `email` (`VARCHAR(150)`, NOT NULL, UNIQUE): E-mail único de login.
* `phone` (`VARCHAR(20)`, NULL): Telefone de contato no padrão `(00) 00000-0000`.
* `password_hash` (`VARCHAR(255)`, NOT NULL): Hash Bcrypt da senha.
* `system_role` (`VARCHAR(30)`, NOT NULL, DEFAULT `'USER'`): Papel sistêmico (`SYSTEM_ADMIN`, `USER`).
* `theme` (`VARCHAR(10)`, NOT NULL, DEFAULT `'LIGHT'`): Preferência de tema (`LIGHT`, `DARK`).
* `created_at` (`TIMESTAMPTZ`, NOT NULL): Data e hora de criação.
* `updated_at` (`TIMESTAMPTZ`, NOT NULL): Data e hora da última modificação.

#### Tabela `organizations`
* `id` (`UUID`, PRIMARY KEY, DEFAULT `gen_random_uuid()`): Identificador único da organização.
* `name` (`VARCHAR(150)`, NOT NULL): Nome fantasia/razão social.
* `document` (`VARCHAR(18)`, NOT NULL, UNIQUE): CNPJ formatado da organização.
* `owner_id` (`UUID`, NOT NULL, FOREIGN KEY -> `users(id)` ON DELETE RESTRICT): Usuário criador / administrador.
* `status` (`VARCHAR(20)`, NOT NULL, DEFAULT `'PENDING'`): Estado (`PENDING`, `APPROVED`, `REJECTED`, `REVOKED`).
* `created_at` (`TIMESTAMPTZ`, NOT NULL): Data de submissão.
* `updated_at` (`TIMESTAMPTZ`, NOT NULL): Data de atualização.

#### Tabela `access_requests`
* `id` (`UUID`, PRIMARY KEY, DEFAULT `gen_random_uuid()`): Identificador da solicitação.
* `organization_id` (`UUID`, NOT NULL, FOREIGN KEY -> `organizations(id)` ON DELETE CASCADE): Organização alvo.
* `user_id` (`UUID`, NOT NULL, FOREIGN KEY -> `users(id)` ON DELETE CASCADE): Usuário solicitante.
* `status` (`VARCHAR(20)`, NOT NULL, DEFAULT `'PENDING'`): Estado (`PENDING`, `APPROVED`, `REJECTED`, `REVOKED`).
* `organization_role` (`VARCHAR(30)`, NOT NULL, DEFAULT `'MEMBER'`): Cargo concedido (`MEMBER`, `MANAGER`).
* `created_at` / `updated_at` (`TIMESTAMPTZ`, NOT NULL): Auditoria temporal.
* Restrição: `UNIQUE (organization_id, user_id)` para prevenir solicitações redundantes ativas.

#### Tabela `commissions`
* `id` (`UUID`, PRIMARY KEY, DEFAULT `gen_random_uuid()`): Identificador da comissão.
* `organization_id` (`UUID`, NOT NULL, FOREIGN KEY -> `organizations(id)` ON DELETE CASCADE): Organização proprietária.
* `name` (`VARCHAR(120)`, NOT NULL): Nome da comissão ou grupo de trabalho.
* `type` (`VARCHAR(50)`, NOT NULL, DEFAULT `'Comissão'`): Tipo de colegiado.
* `description` (`TEXT`, NULL): Descrição de objetivos e atribuições.
* `status` (`VARCHAR(20)`, NOT NULL, DEFAULT `'ACTIVE'`): Situação (`ACTIVE`, `INACTIVE`).
* `created_at` / `updated_at` (`TIMESTAMPTZ`, NOT NULL): Auditoria temporal.
* Restrição: `UNIQUE (organization_id, LOWER(name))` para evitar comissões homônimas na mesma organização.

#### Tabela `commission_members`
* `commission_id` (`UUID`, NOT NULL, FOREIGN KEY -> `commissions(id)` ON DELETE CASCADE): Chave composta PK/FK.
* `user_id` (`UUID`, NOT NULL, FOREIGN KEY -> `users(id)` ON DELETE CASCADE): Chave composta PK/FK.
* `role` (`VARCHAR(20)`, NOT NULL, DEFAULT `'MEMBER'`): Função (`COORDINATOR`, `MEMBER`).
* `created_at` (`TIMESTAMPTZ`, NOT NULL): Data de adição à equipe.
* Chave Primária Composta: `PRIMARY KEY (commission_id, user_id)`.

---

## 5. Requisitos Não-Funcionais (RNFs)

* **RNF01 - Usabilidade e Acessibilidade:**
  * O aplicativo deve prover feedback visual imediato para qualquer ação (alertas modais, indicadores de status com cores semânticas e badges).
  * Os campos de Telefone e CNPJ devem aplicar máscaras em tempo real conforme digitação e validação de quantidade de caracteres.
  * O sistema deve disponibilizar alternância entre Tema Claro (`LIGHT`) e Tema Escuro (`DARK`).

* **RNF02 - Persistência e Tolerância a Falhas (Offline-First):**
  * Na camada cliente móvel, todas as entidades e alterações de estado devem ser persistidas localmente via `AsyncStorage` (chave `@synple:incremento-1`), garantindo que o aplicativo mantenha dados e sessão mesmo após o fechamento ou reinicialização do app.

* **RNF03 - Segurança e Proteção de Acesso:**
  * O acesso administrativo deve ser restrito: usuários sem a permissão `SYSTEM_ADMIN` são bloqueados de acessar recursos e painéis do sistema.
  * A conta de administrador do sistema ativo é protegida contra exclusão acidental.
  * A validação de login exige correspondência estrita de senha com bloqueio de credenciais incorretas.
  * A alteração de senha exige validação prévia da senha atual antes de gravar a nova credencial.

* **RNF04 - Desempenho e Eficiência:**
  * O tempo de inicialização (cold start) da interface do aplicativo com exibição de splash e carregamento dos dados armazenados deve ser inferior a 2 segundos.
  * As transições de tela e filtragens em listas de comissões e organizações devem ocorrer de forma reativa e instantânea.

* **RNF05 - Portabilidade e Arquitetura Multiplataforma:**
  * A aplicação cliente é construída sobre **Expo SDK 54 / React Native**, garantindo execução nativa tanto em ambiente Android quanto iOS sem alteração de código-base.
  * A arquitetura backend foi desenhada para execução em contêineres **Docker**, eliminando divergências de ambiente entre desenvolvimento e produção.

---

## 6. Diagramas de Sequência

### 6.1 Cadastro e Aprovação de Organização

```mermaid
sequenceDiagram
  autonumber
  actor User as Usuário Comum
  participant App as Aplicativo Mobile
  participant Storage as Armazenamento (Local/DB)
  actor Admin as Administrador do Sistema

  User->>App: Preenche Nome e CNPJ na tela de Organizações
  App->>App: Aplica máscara CNPJ e valida 14 dígitos
  User->>App: Clica em "Enviar cadastro"
  App->>Storage: Grava organização com status PENDING e ownerId
  App-->>User: Alerta de sucesso: aguarda aprovação

  Admin->>App: Acessa visão Gestão do Sistema
  App->>Storage: Consulta organizações pendentes
  Storage-->>App: Retorna lista de organizações
  Admin->>App: Clica em "Aprovar"
  App->>Storage: Atualiza status para APPROVED
  App-->>Admin: Confirmação de aprovação
  Note over User,Admin: O criador agora é Administrador da Organização
```

### 6.2 Criação de Comissão e Gestão de Equipe

```mermaid
sequenceDiagram
  autonumber
  actor AdminOrg as Administrador da Organização
  participant App as Aplicativo Mobile
  participant Storage as Armazenamento (Local/DB)

  AdminOrg->>App: Acessa Comissões da Organização Aprovada
  AdminOrg->>App: Informa Nome, Tipo e Descrição
  AdminOrg->>App: Clica em "Criar comissão"
  App->>App: Valida campos e unicidade de nome
  App->>Storage: Salva comissão com status ACTIVE
  App-->>AdminOrg: Comissão criada com sucesso

  AdminOrg->>App: Seleciona a comissão para montar equipe
  App->>Storage: Recupera membros aprovados da organização
  Storage-->>App: Retorna membros disponíveis
  AdminOrg->>App: Clica em "+ Adicionar" para um membro
  App->>Storage: Registra vínculo commissionMembers (role = MEMBER)
  App-->>AdminOrg: Lista de equipe atualizada

  AdminOrg->>App: Clica em "Tornar Coordenador"
  App->>Storage: Atualiza papel para COORDINATOR
  App-->>AdminOrg: Papel alterado com sucesso
```

### 6.3 Autenticação e Verificação Estrita de Senha

```mermaid
sequenceDiagram
  autonumber
  actor User as Usuário
  participant App as Aplicativo Mobile
  participant Storage as Armazenamento (Local/DB)

  User->>App: Informa e-mail e senha incorreta ("1")
  User->>App: Clica em "Entrar"
  App->>Storage: Busca usuário pelo e-mail
  Storage-->>App: Retorna registro do usuário (senha esperada = "x")
  App->>App: Compara senha informada ("1") !== senha esperada ("x")
  App-->>User: Alerta de Erro: "Senha incorreta: A senha informada não confere" (Acesso negado)

  User->>App: Informa senha correta ("x")
  User->>App: Clica em "Entrar"
  App->>App: Compara senha informada ("x") === senha esperada ("x")
  App->>Storage: Carrega contexto e perfil do usuário autenticado
  App-->>User: Autentica com sucesso e navega para tela inicial
```
