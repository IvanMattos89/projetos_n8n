# Projetos n8n

Repositório com fluxos de automação e experiências com agentes de IA no **n8n**.

## Atendimento Alpha — triagem técnica, comercial e financeira

Fluxo multiagente de atendimento com classificação por intenção, roteamento e revisão final de qualidade.

**Arquivo:** [Atendimento Alpha (JSON)](./atendimento-alpha/atendimento-alpha.json)

### Arquitetura

```text
Chat Trigger
  └─ Agente Orquestrador (Google Gemini)
      └─ Switch / Roteador
          ├─ TÉCNICO → Especialista Técnico ───────┐
          ├─ COMERCIAL → Especialista Comercial ───┼─ Revisor de Qualidade → Resposta
          │                └─ Google Sheets        │
          ├─ FINANCEIRO → Especialista Financeiro ─┘
          └─ Outros/ambíguos → Solicitar esclarecimento
```

### Funcionalidades

- Classificação das mensagens em **TÉCNICO**, **COMERCIAL**, **FINANCEIRO** e **FORA_DE_ESCOPO**.
- Roteamento pelo nó Switch para agentes especializados.
- Consulta de planos e preços pelo agente comercial através do Google Sheets.
- Orientação financeira sobre boletos, notas fiscais e reembolsos sem inventar transações ou solicitar dados sensíveis.
- Revisão das respostas técnicas, comerciais e financeiras por um agente de qualidade.
- Resposta de esclarecimento para mensagens não identificadas.

### Requisitos

- Instância do **n8n** com suporte aos nós de AI Agent, Google Gemini Chat Model, Chat Trigger, Switch, Edit Fields (Set) e Google Sheets Tool.
- Credenciais válidas de **Google Gemini** e **Google Sheets**.
- Planilha de preços acessível à credencial do Google Sheets, com aba de planos.
- Acesso à configuração de um chat n8n.

### Como importar e configurar

1. Baixe o [arquivo JSON do fluxo](./atendimento-alpha/atendimento-alpha.json).
2. No editor n8n, escolha **Import from File** e selecione o JSON.
3. Configure as credenciais dos modelos **Gemini** em todos os nós correspondentes.
4. No nó `consultar_planilha_de_preços`, selecione sua credencial Google Sheets, o documento de preços e a aba correta. Os IDs e URLs associados à conta original foram removidos do arquivo publicado.
5. Verifique se o modelo `models/gemini-3.1-flash-lite` está disponível na sua conta. Substitua-o por um modelo compatível se necessário.
6. Confira os quatro caminhos do `Roteador` e a ligação dos três especialistas ao `Agente 3 - Revisor de Qualidade`.
7. Teste o chat antes de ativar/publicar o fluxo em produção.

### Testes recomendados

| Mensagem | Rota esperada |
| --- | --- |
| Minha API retornou erro 401, como resolvo? | TÉCNICO |
| Quais planos e preços vocês oferecem? | COMERCIAL; consulta à planilha |
| Preciso da segunda via do boleto | FINANCEIRO; revisão de qualidade |
| Pode me indicar um filme? | FORA_DE_ESCOPO; esclarecimento |
| Quero suporte e reembolso ao mesmo tempo | FORA_DE_ESCOPO; esclarecer qual assunto tratar primeiro |

> **Observação:** a análise do arquivo confirmou a estrutura e conexões do fluxo, mas não substitui testes de execução no n8n. O tratamento de `FORA_DE_ESCOPO` segue diretamente para um nó Set, sem passar pelo revisor. A exportação original continha referências específicas de credenciais, documento Google Sheets e instância; a versão compartilhada foi higienizada para colaboração.

### Segurança e boas práticas

- Não armazene chaves de API, tokens, dados bancários ou senhas no repositório.
- Use credenciais gerenciadas pelo n8n; configure-as após importar.
- Não divulgue dados reais de clientes nos testes.
- Não confunda uma orientação sobre segunda via de boleto com a emissão efetiva de um documento.

### Colaboração

Para propor alterações, crie uma branch e abra um pull request. O proprietário pode convidar membros em **Settings → Collaborators → Add people** no repositório. Os convites dependem da autenticação e das permissões do GitHub.

---

**Autor:** [IvanMattos89](https://github.com/IvanMattos89)
