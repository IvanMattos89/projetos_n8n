# Atendimento Alpha — Fluxo multiagente n8n

Projeto educacional de atendimento com IA e roteamento entre áreas técnica, comercial e financeira.

## Fluxo

Chat do usuário → **Agente Orquestrador** (classifica intenção) → **Switch** (roteia):
- **TÉCNICO:** suporte, erros, APIs e integrações.
- **COMERCIAL:** planos e preços, com ferramenta de consulta ao Google Sheets.
- **FINANCEIRO:** segunda via de boleto, notas fiscais e reembolsos.
- **FORA_DE_ESCOPO:** resposta de esclarecimento, sem inventar uma classificação.

Os três agentes especializados encaminham suas respostas para um **Revisor de Qualidade**, que melhora clareza e consistência e procura evitar alegações sem comprovação.

## Importação

1. Baixe [atendimento-alpha.json](./atendimento-alpha.json).
2. Importe no editor do n8n usando **Import from File**.
3. Selecione suas credenciais do Google Gemini nos modelos de IA.
4. No nó `consultar_planilha_de_preços`, configure a credencial, a planilha e a aba de planos. Referências de conta, arquivo e instância foram removidas da versão publicada.
5. Verifique se o modelo Gemini indicado está disponível e atualize se necessário.
6. Execute testes com perguntas técnicas, comerciais, financeiras e fora de escopo.

## Testes de aceite sugeridos

| Entrada | Verificação |
|---|---|
| “Minha API apresenta erro” | Classificação TÉCNICO → especialista → revisor |
| “Quanto custa o plano?” | COMERCIAL → Google Sheets → revisor |
| “Preciso da segunda via do boleto” | FINANCEIRO → especialista → revisor |
| “Qual é a capital do Peru?” | FORA_DE_ESCOPO → esclarecimento |

**Estado:** estrutura conferida por leitura do JSON; execução e autenticação dos serviços externos não foram testadas.

**Atenção:** sem acesso ao sistema financeiro, o fluxo apenas orienta a solicitação; não emite boletos. A saída de esclarecimento não passa pelo revisor.

## Contribuições

Abra uma issue ou um pull request. Para colaboração com permissão de escrita, o proprietário pode convidar participantes nas configurações de colaboradores do repositório.

Projeto por [IvanMattos89](https://github.com/IvanMattos89).
