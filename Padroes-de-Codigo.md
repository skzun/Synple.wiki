# Padrões de Código e Versionamento

Para manter o código limpo e organizado, todo o time deve seguir as convenções abaixo durante o desenvolvimento com JavaScript e Node.js.

## 📝 Nomenclatura de Arquivos e Variáveis

* **Variáveis e Funções:** `camelCase` (ex: `formatDate`, `getMeetings`).
* **Componentes React e Telas:** `PascalCase`. (ex: `MeetingCard.jsx`, `LoginScreen.jsx`).
* **Constantes Globais:** `UPPER_SNAKE_CASE` (ex: `API_BASE_URL`).
* **Arquivos Utilitários e de Configuração:** `kebab-case` (ex: `date-utils.js`, `docker-compose.yml`).

## 🌳 Versionamento (Git)

O uso do padrão **Conventional Commits** é obrigatório para todos os commits no repositório.

**Formatos permitidos:**
* `feat:` para novas funcionalidades (ex: `feat: adiciona componente de calendário`).
* `fix:` para correções de bugs (ex: `fix: corrige timezone no banco de dados`).
* `docs:` para alterações na documentação.
* `style:` para formatação de código (espaços, ponto e vírgula).
* `refactor:` para refatoração de código sem mudar funcionalidades.
* `test:` para adição ou correção de testes.