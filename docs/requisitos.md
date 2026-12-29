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
- ~~A lista de falhas da v1 ainda não existe.~~ Definida na seção 2 (2026-12-29).
- Atraso é falha? A partir de quanto tempo? Quem decide o limite?
- Resposta com status de sucesso que não serve (corpo vazio, cortada no meio, formato quebrado) é falha? De que classe?
- De quem é a culpa: do nosso lado (credencial, rede local) ou do provedor? A ação recomendada muda.
- A falha é passageira ou permanente? A ação recomendada muda.

## 2. Glossário e políticas

### Requisito × política
Requisito é a necessidade estável; política é o detalhe que muda. Todo limite e toda escolha abaixo é **política**: fica na configuração e muda sem mudar o código. O requisito é o projeto aceitar configurá-la.

### Requisitos desta seção
- Classificar a falha de uma chamada a um provedor de LLM, **inclusive quando nenhuma resposta chega**.
- Classificar **cada tentativa** e mostrar tudo o que aconteceu, mesmo quando a chamada termina em sucesso. Quem executa as tentativas é a aplicação; ela passa cada tentativa ao classificador, e o resultado da chamada sai do conjunto das tentativas.
- A classe e a ação recomendada devem poder ser lidas por um programa, num formato estável (o gateway, projeto seguinte, vai consumi-las).

### Falhas da v1
Critério de entrada: só entra uma falha que pede uma ação recomendada diferente, ou que exige provar algo diferente no classificador.

| # | Falha | Onde acontece |
|---|---|---|
| 1 | O nome do provedor não resolve (DNS) | antes de sair, do nosso lado |
| 2 | Conexão recusada | ao conectar |
| 3 | Tempo esgotado ao conectar | ao conectar |
| 4 | Tempo esgotado esperando a resposta (nada chega) | depois do pedido enviado |
| 5 | Conexão cortada no meio (reset) | durante a troca |
| 6 | 401: chave inválida ou vencida | resposta do provedor, culpa nossa |
| 7 | 429: limite de taxa | resposta do provedor |
| 8 | 503 / 5xx do provedor | resposta do provedor |
| 9 | 200 com corpo vazio | resposta "de sucesso" inútil |
| 10 | 200 cortado no meio pela conexão | resposta "de sucesso" inútil |
| 11 | 200 com formato quebrado | resposta "de sucesso" inútil |
| 12 | Resposta lenta, mas completa (acima do limite configurado) | resposta chega inteira, tarde |
| 13 | Primeiro byte demorado | início da resposta |
| 14 | 400: pedido mal formado | resposta do provedor, culpa nossa, permanente |
| 15 | 404: modelo ou endereço inexistente | resposta do provedor, culpa nossa, permanente |
| 16 | 5xx de intermediário (502 / 504) | proxy na frente do provedor |
| 17 | 429 com "tente depois de N segundos" × sem esse aviso | resposta do provedor |
| 18 | 200 cortado pelo limite de tokens do modelo | resposta completa na conexão, texto incompleto |

**Fora da v1:** falhas de TLS (certificado vencido ou inválido); resposta recusada pelo filtro de conteúdo do provedor (o formato varia por provedor).
**A conferir:** como cada provedor usa cada código HTTP (por exemplo, qual código indica limite de contexto excedido) — conferir na documentação de cada provedor ao construir a API falsa.

### Políticas (valores iniciais de demonstração, sem base em medição)
| Política | Falhas que dependem dela | Valor inicial |
|---|---|---|
| Limite para conectar | 3 | 10 s |
| Limite esperando a resposta (nada chega) | 4 | 30 s |
| Limite de resposta lenta (chegou inteira, mas tarde) | 12 | 15 s (precisa ser menor que o anterior) |
| Limite de primeiro byte | 13 | 5 s |
| Tentativas recomendadas para falha passageira | 2, 3, 4, 5, 7, 8, 16 | 3 |
| Espera recomendada no 429 sem aviso | 7, 17 | crescente: 1 s, 2 s, 4 s |
| Ordem dos provedores para troca | 4, 7, 8, 15, 16 | provedor A → provedor B |
| Escada de ações | todas as passageiras | insistir no mesmo provedor; esgotou → trocar |

### Glossário
- **Chamada:** um pedido que a aplicação quer fazer a um LLM, do começo ao fim, contando todas as tentativas até o resultado final.
- **Tentativa:** um envio daquele pedido a um provedor. Uma chamada tem uma ou mais tentativas.
- **Erro da tentativa:** o que deu errado numa tentativa específica (por exemplo, um 503 na primeira). Pode acontecer mesmo numa chamada que termina bem.
- **Falha da chamada:** a chamada terminou sem uma resposta útil para a aplicação, depois de todas as tentativas. Se uma tentativa posterior deu certo, houve erro de tentativa, mas não falha da chamada. A resposta lenta, mas completa (falha 12) conta como útil: há erro de tentativa, não falha da chamada.
- **Classe de falha:** o nome do tipo de erro, que vem com a ação recomendada para ele. Cada uma das falhas da v1 recebe uma classe; duas falhas podem dividir a mesma classe se pedem a mesma ação.
- **Ação recomendada:** o que o projeto diz que a aplicação deve fazer diante de uma classe (tentar de novo, esperar N segundos, trocar de provedor, corrigir o pedido, avisar um humano, só registrar). O projeto recomenda; quem executa é a aplicação.
- **Falha passageira:** pode não se repetir se a tentativa for refeita mais tarde, sem mudar nada (por exemplo, 503, 429, timeout).
- **Falha permanente:** vai se repetir enquanto nada for corrigido (por exemplo, 401 com a chave vencida, 400, modelo inexistente). Tentar de novo igual nunca resolve.
- **Culpa nossa × culpa do provedor:** nossa, se a causa está do lado de quem chama (credencial, pedido, rede ou DNS local); do provedor, se está nele ou na infraestrutura dele (sobrecarga, intermediário com erro). Junto com passageira × permanente, decide a ação.
- **Política:** um limite ou escolha que muda sem mudar o código. Fica na configuração; o valor de hoje é exemplo, não regra.
- **Provedor:** um serviço que responde a pedidos de LLM por uma API. A v1 considera mais de um desde o início.
- **API falsa:** um provedor simulado, local, que imita a API de um provedor real e produz de propósito cada falha da lista da v1. Na v1, é o único provedor contra o qual o projeto roda.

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
