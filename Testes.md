# Testes e Garantia de Qualidade

A estabilidade do sistema Synple é comprovada através de automação e testes de regras de negócio, formatação de dados e componentes.

---

## 🧪 Suíte de Testes Automatizados Implementada

No diretório `Synple/mobile/test/validation.test.js`, o projeto conta com uma suíte de testes automatizados cobrindo as regras críticas de entrada de dados do Incremento 1:

### Casos de Teste Ativos

| Teste | Escopo | Entrada | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- | :---: |
| **01** | Formatação de Telefone Celular | `31999998888` | `(31) 99999-8888` | ✅ Aprovado |
| **02** | Formatação de Telefone Fixo | `3133334444` | `(31) 3333-4444` | ✅ Aprovado |
| **03** | Validação de Telefone Inválido | `12345` (incompleto) | Rejeição amigável | ✅ Aprovado |
| **04** | Formatação de CNPJ | `12345678000195` | `12.345.678/0001-95` | ✅ Aprovado |
| **05** | Validação de CNPJ Inválido | `123` (incompleto) | Rejeição amigável | ✅ Aprovado |
| **06** | Senha Válida | `Admin@123` | Aceita com sucesso | ✅ Aprovado |
| **07** | Senha Sem Letra Maiúscula | `admin@123` | Rejeitada (exige maiúscula) | ✅ Aprovado |
| **08** | Senha Sem Caractere Especial | `Admin123` | Rejeitada (exige símbolo) | ✅ Aprovado |
| **09** | Senha Curta | `Ad@1` (< 6 caracteres) | Rejeitada (tamanho mínimo) | ✅ Aprovado |
| **10** | Validação de E-mail | Formatos válidos vs. inválidos | Rejeição de formatos anômalos | ✅ Aprovado |

### Como Executar os Testes Localmente

No terminal, na pasta `Synple/mobile`:
```bash
node test/validation.test.js
```
*Resultado obtido:* `✔ 10 tests passed (100% success rate)`.

---

## 📚 Próximas Camadas de Teste Planejadas
* **Testes de Integração Backend (Supertest):** Validação de endpoints HTTP do Express e persistência no PostgreSQL.
* **Testes de Componentes (React Native Testing Library):** Renderização de telas com alternância de tema e verificação de acessibilidade.