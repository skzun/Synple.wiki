# Guia de Interface e UX

O aplicativo aplica a filosofia de Clean Design, reduzindo a carga cognitiva e focando na agilidade do usuário.

## Identidade Visual

**Logotipo:** Baseado em um Diagrama de Venn (dois círculos minimalistas sobrepostos com um "S" na interseção).

**Paleta de Cores:**
* 🔵 **Azul Índigo (`#4F46E5`):** Cor primária (Sincronia/Confiança). Usada em botões de ação e abas ativas.
* 🟢 **Verde Menta (`#10B981`):** Cor de acento (Ação). Usada em ícones de sucesso e botões flutuantes (FAB).
* ⚪ **Branco Gelo (`#F8FAFC`):** Fundo das telas, reduzindo cansaço visual.
* ⚫ **Cinza Carvão (`#1E293B`):** Textos principais e títulos.

**Tipografia:**
* Títulos: **Poppins**.
* Corpo de Texto: **Inter** ou **Roboto**.

## Padrões de Telas e Navegação

1. **Bottom Tabs:** Quatro abas principais (Início, Calendário, Nova Reunião, Perfil).
2. **Regra dos 3 Cliques:** O fluxo principal de iniciar o agendamento de uma reunião não deve exigir mais que três interações a partir do Dashboard.
3. **Agendamento:** Horários livres ficam em Azul Índigo; horários conflitantes assumem tom cinza inativo.
4. **Feedback:** Erros utilizam cores quentes suaves (laranja/vermelho claro) para não gerar ansiedade.

## Suporte a Tema Claro e Escuro (Dynamic ThemeContext)

O Synple disponibiliza suporte nativo e reativo a **Tema Claro (`LIGHT`)** e **Tema Escuro (`DARK`)**:
* **Tema Claro:** Superfície `#F7F8FC`, cartões `#FFFFFF`, tipografia `#1E293B` e barra de status do sistema com ícones escuros.
* **Tema Escuro:** Superfície `#0B0F19` (Slate profundo), cartões e cabeçalho `#171E2E` (bordas `#283347`), tipografia `#F1F5F9`, inputs `#0F172A` e barra de status do sistema com ícones claros (`light`).
* A alternância é selecionável pelo usuário em **Perfil -> Tema preferido** e persiste localmente no dispositivo.