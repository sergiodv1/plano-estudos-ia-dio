# Estrutura da Planilha de Triagem Leve (LGPD + Automação)

Especificação da planilha que receberá os contatos do formulário com *opt-in* (D16, D22) e servirá de apoio ao fluxo do agente no WhatsApp (D23–D29).

> **Regra de ouro (LGPD — minimização):** esta planilha é para **captação e triagem leve**, não é prontuário clínico. Nunca armazene histórico médico detalhado, diagnósticos, laudos, exames, medicações ou CPF aqui.

---

## 1. Colunas Recomendadas

| Ordem | Nome da Coluna | Tipo / Formato | Preenchido por | Finalidade |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `lead_id` | Texto curto (ex.: `L-0001`) | Automação (`n8n`/`Make`) | Identificador único sem expor dados pessoais em logs |
| 2 | `data_hora_entrada` | `AAAA-MM-DD HH:MM` | Formulário / Automação | Controle de SLA e ordem de atendimento |
| 3 | `origem` | Lista (`Bio Instagram`, `Formulário Site`, `Outro`) | Formulário | Saber qual canal gerou o contato |
| 4 | `nome_contato` | Texto curto (primeiro nome ou nome social) | Formulário | Personalizar o acolhimento inicial |
| 5 | `whatsapp_e164` | Número padrão `+55DDD9XXXXXXXX` | Formulário + validação | Disparo via API oficial do WhatsApp |
| 6 | `opt_in_confirmado` | `SIM` / `NÃO` | Formulário (checkbox obrigatório) | Prova de consentimento para receber mensagens (D11/D22) |
| 7 | `data_opt_in` | `AAAA-MM-DD HH:MM` | Formulário / Automação | Registro temporal do consentimento (LGPD) |
| 8 | `queixa_geral` | Texto curto (máx. ~120 caracteres) | Triagem leve do agente (D25) | Motivo geral em termos simples (ex.: "desconforto lombar", "ansiedade/sono") |
| 9 | `cidade_regiao` | Texto curto | Triagem leve do agente (D25) | Verificar compatibilidade de atendimento/unidade |
| 10 | `melhor_horario` | Lista (`Manhã`, `Tarde`, `Noite`, `Flexível`) | Triagem leve do agente (D25) | Facilitar agendamento ou retorno humano |
| 11 | `resumo_ia` | Texto curto (1–2 frases) | IA na automação (D18) | Resumo objetivo para você bater o olho e assumir rápido |
| 12 | `status_atendimento` | Lista fixa (ver abaixo) | Automação / Você | Acompanhar em qual etapa o lead está |
| 13 | `lembrete_enviado` | `SIM` / `NÃO` | Automação (D27) | Controlar envio de lembrete/pós-sessão |
| 14 | `opt_out_sair` | `NÃO` / `SIM - AAAA-MM-DD` | Automação (`digite SAIR` - D29) | Bloquear imediatamente novos envios automáticos |

---

## 2. Valores Padronizados para `status_atendimento`

Use validação de dados (lista suspensa) na planilha para evitar textos livres inconsistentes:

1. `Novo (aguardando 1ª msg)`
2. `Em triagem no WhatsApp`
3. `Pronto para agendar`
4. `Assumido por humano`
5. `Agendado`
6. `Atendido / Pós-sessão`
7. `Descadastrado (SAIR)`

---

## 3. O Que **NÃO** Colocar na Planilha

- Diagnósticos clínicos, hipóteses médicas ou resultados de exames.
- Lista de medicamentos, alergias ou histórico clínico completo (isso pertence ao prontuário seguro, após o paciente entrar em atendimento).
- Documentos como CPF, RG ou endereço residencial completo.
- Transcrições longas e íntimas da conversa inteira do WhatsApp.

---

## 4. Cabeçalho CSV Pronto para Importar (Google Sheets / Excel)

```csv
lead_id,data_hora_entrada,origem,nome_contato,whatsapp_e164,opt_in_confirmado,data_opt_in,queixa_geral,cidade_regiao,melhor_horario,resumo_ia,status_atendimento,lembrete_enviado,opt_out_sair
L-0001,2026-12-14 09:30,Bio Instagram,Ana,+5551999990001,SIM,2026-12-14 09:30,Desconforto cervical,Porto Alegre - Centro,Tarde,Lead com opt-in busca atendimento para desconforto cervical no turno da tarde.,Pronto para agendar,NÃO,NÃO
L-0002,2026-12-14 11:15,Bio Instagram,Carlos,+5551999990002,SIM,2026-12-14 11:15,,,,Solicitou contato inicial; aguardando resposta da triagem leve.,Em triagem no WhatsApp,NÃO,NÃO
```

---

## 5. Checklist de Segurança da Planilha (D14 e D29)

- [ ] **Acesso restrito:** compartilhamento configurado como restrito apenas às contas estritamente necessárias (nunca "qualquer pessoa com o link").
- [ ] **Conta protegida:** conta Google da planilha protegida com senha forte no gerenciador e verificação em duas etapas (2FA).
- [ ] **Separação teste × produção:** usar uma aba ou planilha separada para os testes (D16–D28) antes de publicar o link na bio (D30).
- [ ] **Regra do `SAIR`:** antes de enviar lembrete ou mensagem pós-sessão (D27), o fluxo sempre checa se `opt_out_sair` está como `NÃO` e `opt_in_confirmado` está como `SIM`.
- [ ] **Higienização periódica:** definir uma rotina (ex.: mensal) para remover ou arquivar leads antigos não convertidos.
