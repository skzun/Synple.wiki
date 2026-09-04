# Arquitetura e Tecnologias

A arquitetura do Synple foi desenhada para garantir o cumprimento do requisito "custo zero", utilizando tecnologias de ponta, 100% gratuitas e open-source.

## 📱 Frontend - Mobile
* **Framework:** Expo (React Native) - Simplifica a configuração e o build cross-platform (iOS/Android).
* **Linguagem:** JavaScript.
* **Navegação:** React Navigation 7.x.
* **UI Components:** React Native Paper (Material Design 3).
* **Calendário:** `react-native-calendars`.
* **Armazenamento Local:** `react-native-mmkv`.

## ⚙️ Backend - API (Node.js)
* **Runtime & Framework:** Node.js 22 LTS + Express.js 5.
* **Banco de Dados & ORM:** PostgreSQL + Sequelize (fácil integração via JavaScript).
* **Autenticação:** Lucia Auth (gestão baseada em tokens).
* **Validação:** Zod.

## 🐳 Infraestrutura (Custo Zero)
* **Ambiente Local/Servidor:** Baseado inteiramente em **Docker**, utilizando **Docker Compose** para orquestrar os contêineres da aplicação backend e do banco de dados de forma isolada.
* **Exposição para Internet:** Cloudflare Tunnel para gerar um link HTTPS apontando para o ambiente Docker local.

## 🔒 Requisitos Não Funcionais
* **Segurança:** Utilização do algoritmo **Bcrypt** para hash de senhas no banco de dados. Tokens de sessão no celular serão protegidos via MMKV. Comunicação via HTTPS/TLS.
* **Disponibilidade (Offline-First):** Utilizando o armazenamento do MMKV, o usuário poderá visualizar sua agenda atualizada mesmo sem internet momentaneamente.
* **Desempenho:** O tempo de abertura inicial (cold start) do aplicativo deve ser inferior a **2 segundos**.