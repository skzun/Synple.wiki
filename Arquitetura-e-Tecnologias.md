# Arquitetura e Tecnologias

A arquitetura do Synple foi desenhada para garantir o cumprimento do requisito "custo zero", utilizando tecnologias de ponta, 100% gratuitas e open-source.

---

## 📱 Frontend - Mobile
* **Framework:** Expo (React Native) — Simplifica a configuração e o build cross-platform (iOS/Android).
* **Linguagem:** JavaScript (ES6+).
* **Navegação:** React Navigation 7.x (Stack + Bottom Tabs).
* **UI & Estilização Dinâmica:** Design System próprio acoplado ao `ThemeContext` para alternância reativa e instantânea entre **Tema Claro** e **Tema Escuro**.
* **Armazenamento Local & Cache:** `react-native-mmkv` / `AsyncStorage` para persistência offline de credenciais e preferências.

---

## ⚙️ Backend - API (Node.js)
* **Runtime & Framework:** Node.js 22 LTS + Express.js 5.
* **Banco de Dados:** **PostgreSQL 16**.
* **ORM:** Sequelize / Prisma para mapeamento objeto-relacional com tipagem estrita.
* **Autenticação & Segurança:** Tokens JWT assinados com RSA/HMAC, senhas criptografadas com **Bcrypt** (fator de custo 10).
* **Validação:** Schemas Zod para sanitização de payloads HTTP.

---

## ⚖️ Decisão Arquitetural: PostgreSQL vs. MongoDB

Um questionamento comum na concepção do sistema foi a escolha entre banco de dados relacional (SQL) ou documental (NoSQL):

| Critério de Comparação | PostgreSQL (Escolhido) 🏆 | MongoDB (NoSQL) |
| :--- | :--- | :--- |
| **Integridade Referencial** | **Excelente:** Chaves estrangeiras com `ON DELETE CASCADE` garantem que reuniões e comissões não fiquem órfãs se um usuário for desativado. | Frágil: Requer validação manual na camada da aplicação, sujeito a inconsistências. |
| **Transações ACID** | Nativas e completas para agendamento concorrente (evita conflito de horário em reuniões simultâneas). | Suportadas em versões recentes, mas com maior sobrecarga de recursos. |
| **Modelagem de Domínio** | Altamente estruturada (Usuários $\leftrightarrow$ Comissões $\leftrightarrow$ Reuniões $\leftrightarrow$ Convites). | Flexível, mas gera duplicação de dados e desnormalização excessiva. |
| **Consultas Analíticas** | `JOINs` otimizados para relatórios de presença e métricas de comissões. | Pipelines de agregação mais complexos para relacionamentos M:N. |
| **Conclusão** | **Ideal para sistemas de agendamento corporativo e acadêmico.** | Melhor para logs, mensagens não estruturadas ou catálogos dinâmicos. |

---

## 🐳 Infraestrutura & Custo Zero
* **Ambiente de Desenvolvimento:** Baseado inteiramente em **Docker**, utilizando **Docker Compose** para orquestrar os contêineres da aplicação backend e do banco de dados PostgreSQL de forma isolada e reproduzível.
* **Exposição Segura:** Cloudflare Tunnel para gerar endpoints HTTPS apontando para o ambiente Docker local sem necessidade de IP público fixo ou abertura de portas no roteador.

---

## 🛡️ Requisitos Não Funcionais
* **Segurança (RNF01, RNF02):** Hash Bcrypt para senhas, tokens de sessão com expiração configurável, sanitização contra SQL Injection e sanitização de dados no app.
* **Disponibilidade (RNF03):** Capacidade offline de visualização da agenda e perfis através de cache local.
* **Desempenho (RNF04):** Respostas de API em menos de 500ms e cold start do aplicativo inferior a 2 segundos.