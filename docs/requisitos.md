# Requisitos — project-llm-failure-classifier

> 🇬🇧 English version: [`requirements.md`](requirements.md)

Documento vivo. Cada seção nasce de uma fase de estudo de engenharia de requisitos e é escrita antes do código que depende dela. Seções ainda não escritas aparecem como pendentes.

## 1. Problema e escopo

### Problema
Quem coloca chamadas a APIs de LLM em produção não sabe, quando uma chamada falha, **por que** ela falhou: se foi atraso, resposta inútil, erro do próprio lado ou do provedor, falha passageira ou permanente. Sem a razão, o sistema reage às cegas. Pode tentar de novo o que já foi processado (pagando duas vezes e duplicando a ação), insistir num limite de taxa, ou trocar de provedor quando o erro é local.

### Para quem
Desenvolvedores que integram APIs de LLM em produtos e respondem por eles em produção.

### Decisões
| Decisão | Motivo |
|---|---|
| O projeto **classifica** a falha e **recomenda** a ação; não a executa. | O foco é entender e classificar falhas de chamada a LLM. Executar a ação exige estar no caminho de cada chamada, com outro escopo e outro risco (o que fica no meio pode derrubar a chamada que deveria proteger). |
| O **gateway** que executa as ações é **outro projeto**, feito depois. | Ele vai usar esta classificação; separar mantém este projeto pequeno e verificável. |
| A **v1** usa só uma **API falsa** de provedor, que produz as falhas de propósito. | Falhas reproduzíveis, com um comando e sem custo de API. |
| **Mais de um provedor** é considerado desde o início. | A recomendação "trocar de provedor" só faz sentido com mais de um. |
| **Depois da v1:** chamar as APIs reais dos provedores **e** expor o classificador como serviço com API própria. | O projeto deixa de ser só demonstrativo. |

### Dentro do escopo (v1)
- Uma API falsa de provedor de LLM que provoca falhas sob demanda.
- Um classificador que, para cada falha provocada, devolve a **classe** da falha e a **ação recomendada**.
- Testes que verificam classe e ação de cada falha da lista da v1, rodando com um comando.

### Fora do escopo (v1)
- Executar a ação recomendada (retry, fallback, devolver erro): é o projeto do gateway.
- Chamar APIs reais de provedores.
- Expor o classificador como serviço para outras aplicações.

### Sucesso e fracasso (v1)
- **Sucesso:** para cada falha da lista da v1, a API falsa a provoca, e o classificador devolve a classe certa e a ação recomendada certa; tudo verificado por testes que rodam com um comando, sem custo de API.
- **Fracasso:** alguma falha da lista sai com classe ou ação errada, ou só dá para saber a classe lendo o log à mão.

### Lacunas e perguntas em aberto
- **A lista de falhas da v1 ainda não existe.** Será definida na seção 2 (políticas).
- Atraso é falha? A partir de quanto tempo? Quem decide o limite?
- Resposta com status de sucesso que não serve (corpo vazio, cortada no meio, formato quebrado) é falha? De que classe?
- De quem é a culpa: do nosso lado (credencial, rede local) ou do provedor? A ação recomendada muda.
- A falha é passageira ou permanente? A ação recomendada muda.

## 2. Glossário e políticas
_Pendente._

## 3. Histórias de usuário
_Pendente._

## 4. Cenários de qualidade
_Pendente._

## 5. Utility tree
_Pendente._

## 6. Critérios de aceite
_Pendente._

## 7. Plano do tracer bullet, nome e stack
_Pendente._
