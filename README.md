# EnterBot — Sprint 07

Stefano Morosini · Ford Enter IA · Integração de Sistemas e Automação com IA · Professor Bruno

Assistente para dúvidas internas de uma empresa fictícia. A aplicação consulta 30 procedimentos, registra os atendimentos em SQLite e pode integrar o Gemini e o Make.

## Execução local

1. Instale o Node.js 24 e abra um terminal na pasta do projeto.
2. Execute `node server.mjs`. O projeto utiliza os módulos nativos do Node.js.
3. Acesse http://127.0.0.1:8789/ e mantenha o terminal aberto. Para encerrar, pressione Ctrl+C.

## Como funciona

- `base.txt` contém os termos de busca e as orientações separados por uma barra vertical.
- `server.mjs` importa a base na inicialização, valida a entrada, seleciona o procedimento e registra o atendimento.
- `index.html` exibe a resposta, a fonte e o histórico.

Sem credenciais, o sistema consulta a base local. Em **Integrações desta sessão**, informe sua própria chave do Gemini para gerar respostas. A pergunta e o procedimento são enviados ao Google. Use apenas exemplos fictícios.

## Automação no Make

Crie um cenário com **Custom webhook** como gatilho instantâneo. Configure a URL privada no campo de webhook do EnterBot. Envie uma pergunta de teste para identificar os campos. Conecte **Webhook response**, selecione HTTP 200 e mapeie os campos do primeiro módulo no formato abaixo.

```text
Recebido: [protocolo] | [fonte] | [modo]
```

Salve e ative o cenário. Quando configurado, o Make recebe o atendimento completo. Consulte http://127.0.0.1:8789/log para verificar o protocolo, o modo e a confirmação. O tempo em milissegundos exclui a chamada ao Make.

## Verificação

| Pergunta | Resultado esperado |
| --- | --- |
| Com quantos dias de antecedência peço férias? | RH-1, 30 dias |
| Preciso de um notebook | TI-8, aprovação do gestor |
| Qual filme está no cinema? | Revisão local |

A busca usa palavras-chave e pode perder sinônimos. A base é fictícia e não representa políticas da Ford ou do SENAI CIMATEC.
