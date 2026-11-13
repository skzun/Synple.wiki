> Referência documental do código 0404e43, com erratas editoriais desta revisão. Para alterações recentes e limites de validação, consulte [Estado atual e pendências](Estado-atual-e-pendencias).

# Diagramas — Entrega definitiva

Pacote vigente selecionado e organizado em 12/11/2026: **34 diagramas**, com fontes PlantUML editáveis e imagens SVG. Use esta pasta na entrega ao professor.

## Revisão de 13/11/2026

Revisados a partir do código, conforme a avaliação de 29/10 (classes e mensagens de sequência devem ser as reais): `uc-incremento-3` (dividido em requisitos do slide e `uc-incremento-3-ajustes`), `classes-incremento-3` e as sequências `seq-ata`, `seq-pdf`, `seq-votacoes`, `seq-relatorio-participacao`, `seq-manual-consulta`, `seq-cadastro`, `seq-login`, `seq-recuperacao`, `seq-convite-org`, `seq-transferencia`, `seq-sincronizacao` e `seq-comando`. Nesses diagramas os participantes são os arquivos/módulos do código e cada mensagem é uma chamada existente (função, rota HTTP ou consulta SQL). As imagens SVG desses diagramas foram geradas localmente a partir das fontes `.puml` (Graphviz para casos de uso e classes; gerador de sequência do projeto para as sequências), por isso o visual difere levemente dos demais. `Synple/scripts/generate-uml.cjs` não sobrescreve essas fontes.

## Critério de seleção

Este é o conjunto completo usado pela especificação atual: cobre os 49 requisitos documentados, inclui os incrementos 2 e 3 e está associado aos dicionários e ao snapshot do DDL. As cinco fontes antigas isoladas não substituem esse conjunto e foram preservadas em [Versões anteriores](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/VERSOES_ANTERIORES/README.md). A seleção usa cobertura e correspondência com a documentação/código, não somente a data de modificação do arquivo.

As imagens e fontes foram realocadas sem alterar o conteúdo, com conferência SHA-256. “Entrega definitiva” identifica a versão escolhida para entregar; futuras mudanças de requisitos ou código exigem revisão dos diagramas correspondentes.

## Casos de uso (6)

| Diagrama | Visualizar | Editar |
| --- | --- | --- |
| uc-autenticacao | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/uc-autenticacao.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/uc-autenticacao.puml) |
| uc-incremento-3 | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/uc-incremento-3.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/uc-incremento-3.puml) |
| uc-incremento-3-ajustes | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/uc-incremento-3-ajustes.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/uc-incremento-3-ajustes.puml) |
| uc-operacao | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/uc-operacao.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/uc-operacao.puml) |
| uc-organizacoes | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/uc-organizacoes.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/uc-organizacoes.puml) |
| uc-reunioes | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/uc-reunioes.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/uc-reunioes.puml) |

## Classes e módulos (4)

| Diagrama | Visualizar | Editar |
| --- | --- | --- |
| classes-cadastro | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/classes-cadastro.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/classes-cadastro.puml) |
| classes-incremento-3 | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/classes-incremento-3.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/classes-incremento-3.puml) |
| classes-reunioes | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/classes-reunioes.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/classes-reunioes.puml) |
| classes-servicos | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/classes-servicos.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/classes-servicos.puml) |

## Modelo relacional (4)

| Diagrama | Visualizar | Editar |
| --- | --- | --- |
| relacional-cadastro | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/relacional-cadastro.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/relacional-cadastro.puml) |
| relacional-incremento-3 | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/relacional-incremento-3.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/relacional-incremento-3.puml) |
| relacional-reunioes | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/relacional-reunioes.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/relacional-reunioes.puml) |
| relacional-seguranca | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/relacional-seguranca.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/relacional-seguranca.puml) |

## Sequências (19)

| Diagrama | Visualizar | Editar |
| --- | --- | --- |
| seq-agendamento | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-agendamento.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-agendamento.puml) |
| seq-anexos | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-anexos.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-anexos.puml) |
| seq-ata | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-ata.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-ata.puml) |
| seq-biometria | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-biometria.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-biometria.puml) |
| seq-cadastro | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-cadastro.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-cadastro.puml) |
| seq-comando | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-comando.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-comando.puml) |
| seq-convite-org | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-convite-org.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-convite-org.puml) |
| seq-editar-reuniao | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-editar-reuniao.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-editar-reuniao.puml) |
| seq-login | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-login.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-login.puml) |
| seq-manual-consulta | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-manual-consulta.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-manual-consulta.puml) |
| seq-pdf | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-pdf.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-pdf.puml) |
| seq-presenca-pdf | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-presenca-pdf.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-presenca-pdf.puml) |
| seq-presenca | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-presenca.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-presenca.puml) |
| seq-recuperacao | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-recuperacao.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-recuperacao.puml) |
| seq-relatorio-participacao | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-relatorio-participacao.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-relatorio-participacao.puml) |
| seq-sincronizacao | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-sincronizacao.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-sincronizacao.puml) |
| seq-sistema | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-sistema.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-sistema.puml) |
| seq-transferencia | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-transferencia.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-transferencia.puml) |
| seq-votacoes | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/seq-votacoes.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/seq-votacoes.puml) |

## Implantação (1)

| Diagrama | Visualizar | Editar |
| --- | --- | --- |
| implantacao | [SVG](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/renderizados/implantacao.svg) | [PlantUML](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/fontes/implantacao.puml) |

## Documentos que acompanham os diagramas

- [Especificação dos requisitos](Incremento-1).
- [Dicionário de classes](Dicionario-de-Classes).
- [Dicionário do banco](Dicionario-do-Banco).
- [Catálogo com imagens incorporadas](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/Diagramas_Casos_de_Uso.md).
- [Manifesto de integridade](https://github.com/skzun/BRTPDS2/blob/0404e4322e01ab320a4a1cfd3d40a6dbcabc7846/docs/Diagramas/ENTREGA_DEFINITIVA/manifesto.json).

## Manutenção

Na raiz BRTPDS2, execute `node Synple/scripts/validate-documentation.cjs`. Os geradores já apontam para esta pasta; após atualizar fontes e renderizar SVGs, revise os diagramas antes de regenerar o índice/manifesto com `node Synple/scripts/index-diagrams.cjs`. Não substitua este pacote pelas fontes de versões anteriores.
