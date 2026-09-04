# Testes e Garantia de Qualidade

A estabilidade do sistema será comprovada através de automação utilizando ferramentas específicas para cada camada da aplicação.

## 🧪 Bibliotecas de Teste Utilizadas

* **Vitest (Testes Unitários):**
  * Responsável por testar lógicas de negócios isoladas.
  * Validação de utilitários de fuso horário e schemas do Zod.
* **Supertest (Testes de Integração - Backend):**
  * Utilizado para simular chamadas HTTP na API Express.
  * Valida as operações de CRUD no banco de dados via Sequelize.
* **React Native Testing Library (Testes de Componentes - Frontend):**
  * Garante a renderização correta de botões, inputs e fluxos vitais do aplicativo no Expo.

## 📄 Documentação dos Resultados
A cobertura de código (*coverage*) gerada pelas ferramentas será exportada em formato HTML/texto e consolidada em uma pasta dedicada (`/docs/coverage`) no repositório, servindo como evidência das validações acadêmicas realizadas.