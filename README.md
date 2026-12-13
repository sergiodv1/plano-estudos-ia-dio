# Plano de Estudos — 30 Dias (1h/dia): Agente de WhatsApp para Atendimento e Captação

Plano prático de **30 dias (1 hora por dia)** com a meta de terminar com um **agente de WhatsApp que atende quem pediu contato**, estruturando desde a conversa com IA e base de conhecimento da clínica até segurança, LGPD, automação (`n8n` ou `Make`), testes e publicação.

## Objetivo

Construir e colocar em operação, ao final de 4 semanas, um **agente de atendimento no WhatsApp** para leads que solicitaram contato (via formulário com *opt-in*), realizando resposta educativa com base de conhecimento da clínica, triagem leve, encaminhamento e lembretes.

## Princípios de Ética, Publicidade e LGPD

- **Limites clínicos e éticos:** sem diagnóstico e sem promessa de cura, seguindo as regras do seu conselho profissional sobre publicidade.
- **Privacidade e consentimento (LGPD):** coleta com consentimento explícito (*opt-in*), política de privacidade simples da clínica e opção clara de descadastro (`digite SAIR`).
- **Segurança operacional:** senhas fortes com gerenciador + verificação em duas etapas em tudo, atenção a phishing/golpes no WhatsApp, controle de acesso à planilha e uso de **número de teste do WhatsApp** (nunca o número pessoal durante a configuração).

## Visão Geral das Semanas

| Semana | Dias | Tema | Foco Principal |
| :--- | :--- | :--- | :--- |
| **Semana 1** | D1–D7 | Conversar bem com a IA | Fundamentos de LLM, estrutura de prompt, regras éticas, base com 15 Q&A da clínica e agente de teste no Claude ou ChatGPT |
| **Semana 2** | D8–D14 | Segurança e LGPD | Senhas/2FA, prevenção a phishing/golpes no WhatsApp, LGPD (dado sensível e base legal), texto de opt-in, política de privacidade e regras do conselho |
| **Semana 3** | D15–D21 | Automação | Conceitos de gatilho/ação/fluxo no `n8n` ou `Make`, Google Forms → planilha/e-mail/resumo com IA, API oficial do WhatsApp Business, número de teste e desenho do fluxo completo |
| **Semana 4** | D22–D30 | Montar o agente | Formulário com opt-in na planilha, gatilho no WhatsApp, base de conhecimento, triagem leve, encaminhamento, lembretes, testes com 3 amigos, segurança final (`SAIR`) e publicação (link na bio + Reels) |

## Estrutura desta Pasta

- [cronograma.md](./cronograma.md) — Roteiro diário completo (D1 a D30) separado por semana com checklists.
- [recursos.md](./recursos.md) — Artefatos, ferramentas e referências necessários por semana.
- [prompt-mestre-semana-01.md](./prompt-mestre-semana-01.md) — Prompt Mestre pronto para copiar, exemplos *few-shot* e roteiro de testes da Semana 1.
- [planilha-triagem-leve.md](./planilha-triagem-leve.md) — Estrutura da planilha de triagem leve com critérios de LGPD, *opt-in* e controle de `SAIR`.
- [anotacoes/semana-01.md](./anotacoes/semana-01.md) — Modelo de registro diário (D1–D7) para duplicar nas semanas seguintes.

## Como Usar

1. Consulte as tarefas do dia em [cronograma.md](./cronograma.md) e os insumos em [recursos.md](./recursos.md).
2. Ao começar uma nova semana, duplique [anotacoes/semana-01.md](./anotacoes/semana-01.md) para `semana-02.md`, `semana-03.md` e `semana-04.md` (ajustando os dias da semana correspondente).
3. Reserve **1 hora por dia** e marque `[x]` ao concluir cada dia e cada revisão semanal.
