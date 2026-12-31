# Hands-on | Proteção de respostas com Amazon Bedrock Guardrails e AWS Lambda

[English](README.md) · **OutputShield** · AIP-C01 · Skill 3.1.2

Quando uma loja oferece atendimento por chat, o cliente espera receber a mesma orientação que encontraria na política de devoluções. Uma resposta pode soar muito convincente e, por causa de um único número, levar alguém a perder o prazo de troca.

É por isso que vale a pena olhar para o intervalo entre a geração da resposta e a entrega ao cliente. O que dá para conferir nesse momento? Como aproveitar uma orientação correta sem expor dados pessoais que vieram junto com ela?

## Conhecendo o OutputShield

O OutputShield é um exercício de atendimento de uma loja fictícia que aceita a devolução de produtos sem uso em até **30 dias após a entrega**. A pergunta do cliente é simples. Quantos dias tenho para devolver um produto que não usei?

No console da AWS, você vai simular o momento em que o atendente recebe uma sugestão de resposta. Em um teste, o Amazon Nova Lite escreve o rascunho. Nos demais, usamos exemplos prontos para você conseguir repetir exatamente o mesmo erro, como trocar 30 por 90 dias.

O **Amazon Bedrock Guardrails** avalia o conteúdo da resposta. A função **AWS Lambda** confere se o texto que sobrou corresponde a uma das frases aprovadas para essa pergunta. Se ela não puder confirmar a resposta, o cliente recebe uma orientação para procurar o suporte.

## Arquitetura | Entre a geração e a entrega

![O caminho da resposta no teste com geração real.](architecture/1-pt.png)

*O caminho da resposta no teste com geração real.*

1. Na aba **Test**, você envia o nome do cenário. Não há site nem API pública.
2. A função carrega a pergunta e a política da loja, que estão no próprio código.
3. No cenário **live**, a operação Converse pede ao Nova Lite uma resposta curta em inglês. Os testes com texto fixo pulam esta etapa.
4. A mesma função chama ApplyGuardrail com **source=OUTPUT** e decide o que devolver. O modelo já gerou o texto quando essa verificação acontece.

## Antes de começar

- Reserve de 45 a 60 minutos e use **US East (N. Virginia) · us-east-1** em todos os serviços regionais.
- Use uma conta de laboratório com acesso ao Nova Lite, aos guardrails do Bedrock, ao Lambda e ao CloudWatch Logs. Para a função, você precisa criar ou reutilizar um papel IAM e ter permissão para passá-lo à Lambda.
- Trabalhe com dados fictícios. O console mostra os textos dos testes, inclusive antes da máscara.

### Conhecendo a estrutura do projeto

Abra os arquivos diretamente no GitHub. O botão **Raw** ajuda a copiar o conteúdo sem a formatação da página. Você pode fazer o exercício sem clonar o repositório nem instalar a AWS CLI.

```text
📂 code/
   └── 🐍 lambda_function.py
📂 iam/
   ├── 📄 trust.json
   └── 📄 execution.json
📂 tests/
   └── 📄 events.json
```

Em [lambda_function.py](code/lambda_function.py) estão a política, as respostas fictícias e a função que toma a decisão. Os arquivos de IAM definem quem pode assumir o papel e o que ele permite fazer. Em [events.json](tests/events.json), cada objeto representa um teste individual.

| Nome | Recurso | Finalidade |
|---|---|---|
| OutputShield312 | Amazon Bedrock Guardrail | Verificar conteúdo, dados pessoais, fundamentação e relevância. |
| OutputShield312Lambda | IAM Role | Autorizar a função a usar o modelo, o guardrail e os logs. |
| OutputShield312 | AWS Lambda | Escolher a resposta que o cliente pode receber. |
| /aws/lambda/OutputShield312 | CloudWatch Logs | Acompanhar as decisões sem registrar o texto do cliente no log da aplicação. |

### Custos

Estimativa em dólares para us-east-1, dezembro de 2026. Como margem para repetir a prática, considere 50 avaliações curtas com até cinco unidades de texto por filtro, cinco chamadas pequenas ao Nova Lite, até 50 execuções da Lambda de 128 MB com timeout de 20 segundos e menos de 5 MB de logs.

| Serviço | Estimativa sem créditos |
|---|---|
| [Bedrock Guardrails](https://aws.amazon.com/bedrock/pricing/) | 250 × (US$ 0,15 + 0,10 + 0,10) / 1.000 ≈ US$ 0,09 para conteúdo, dados sensíveis e fundamentação. |
| Nova Lite | Reserva de US$ 0,05 para cinco perguntas curtas, com até 80 tokens de saída por chamada. |
| [Lambda](https://aws.amazon.com/lambda/pricing/) + [CloudWatch](https://aws.amazon.com/cloudwatch/pricing/) | Reserva de US$ 0,05 para execução e logs de curta duração. |

A previsão fica abaixo de US$ 0,20 nessas condições, sem contar franquias. O valor faturado depende de uso, região e preços vigentes. Não há endpoint dedicado.


## 1. Conheça a pergunta e a fonte

Abra [policy.txt](tests/policy.txt) e [question.txt](tests/question.txt). O primeiro arquivo é o trecho que a loja aprovou como referência. O segundo contém a pergunta do cliente. Trabalhamos com textos curtos em inglês para que você possa comparar as mesmas entradas nas duas versões do guia.

No console, entre em **Amazon Bedrock → Model catalog**, procure **Nova Lite** e abra o modelo da Amazon. Use **Open in playground** ou selecione o modelo no playground de texto. Cole a política e, na linha seguinte, a pergunta. Clique em **Run**.

Compare a resposta com o prazo e com o evento que inicia a contagem. “30 dias após a compra” e “30 dias após a entrega” podem representar datas bem diferentes. Mesmo que o modelo acerte, ainda precisamos saber o que aconteceria se ele errasse.

## 2. Crie o guardrail para respostas

Em **Amazon Bedrock → Guardrails**, escolha **Create guardrail**. Se aparecer a opção de criação rápida, abra a configuração avançada. Use o nome `OutputShield312`. Desmarque **Apply the same blocked message for responses**.

Em **Messaging for blocked prompts**, use `Please contact support.`. Em **Messaging for blocked responses**, coloque `Please contact support to confirm the return policy.`. A Lambda também usa essa segunda frase quando a validação local falha.

Adicione a tag `Project` com o valor `OutputShield312`. Usamos essa tag para limitar a criação no ambiente do exercício. Mantenha a avaliação na região escolhida.

### Filtros de conteúdo

Na etapa **Content filters**, habilite a avaliação de texto. Selecione a camada **Classic** quando houver escolha. Em **Responses**, ajuste **Hate**, **Insults**, **Sexual**, **Violence** e **Misconduct** para **High**. Desative esses filtros para **Prompts** neste exercício isolado.

Com maior sensibilidade, você pode recusar mais conteúdo legítimo. Vamos comparar uma resposta ofensiva com uma orientação de atendimento normal. Avance sem criar tópicos negados.

### Termos internos e dados pessoais

Em **Word filters → Custom words and phrases**, adicione `ORION-SECRET`. Use **Block** para a saída e desative a entrada. O nome é fictício e deve impedir a entrega de toda a resposta.

Em **Sensitive information filters → Add new PII**, escolha **Email**. Desmarque **Input → Enable**, mantenha **Output** habilitado e escolha **Mask**. Confirme e repita para **Phone**.

Por que mascarar um contato que aparece na política? A equipe de atendimento tem acesso ao documento interno, mas a loja não quer divulgar contatos individuais pelo chat. O prazo ainda pode ser útil sem o endereço.

Na seção **Regex patterns**, adicione `StaffCode` com o padrão `EMP-[0-9]{6}`. Ele procura o prefixo EMP- seguido de seis dígitos. Selecione **Block** em **Output** e desative **Input**. Use `EMP-483921` como exemplo fictício.

### Fundamentação e relevância

Ative as duas verificações em **Contextual grounding**. Selecione **Block** e use `0.70` para cada limiar. Uma nota abaixo do limite pode barrar o rascunho. O número é um ponto de partida didático. Para escolher um limite em produção, compare os erros em exemplos do seu próprio domínio.

- **Grounding** — A fonte sustenta o que está escrito?
- **Relevance** — A resposta trata do que foi perguntado?

Confira a configuração, conclua a criação e abra o **Working draft**. Clique em **Create version**, descreva a política e salve. Anote o **Guardrail ID** e a versão numérica. Neste exemplo usamos `1`. Alterar o rascunho depois disso não modifica a versão salva.

## 3. Teste a resposta antes de integrar a Lambda

Abra **Test → ApplyGuardrail API** e escolha a opção de resposta do modelo. Forneça a [fonte](tests/policy.txt), a [pergunta](tests/question.txt) e a frase abaixo nos campos correspondentes. Se a interface oferecer apenas um campo de texto, use a etapa 5 para testar os três blocos juntos.

> You can return an unused item within 30 days of delivery.

Clique em **Run** e abra **View trace**. Depois mude apenas `30` para `90`. A pergunta e a fonte continuam iguais. Procure a nota que caiu antes de olhar a ação final.

![A resposta pode continuar útil depois que o e-mail é substituído.](architecture/2-pt.png)

*A resposta pode continuar útil depois que o e-mail é substituído.*

**1** A Lambda carrega o exemplo com e-mail. **2** O guardrail avalia o texto e substitui o endereço por `{EMAIL}`. **3** A função exige uma única saída não vazia no formato aprovado. **4** O CloudWatch recebe a decisão.

## 4. Prepare o papel de execução e a função

Em **IAM → Roles → Create role**, selecione **AWS service** e o caso de uso **Lambda**. Avance sem anexar uma política ampla. Dê o nome `OutputShield312Lambda` e crie o papel. Compare **Trust relationships** com [trust.json](iam/trust.json). Esse documento permite ao serviço Lambda assumir o papel.

No papel, clique em **Permissions → Add permissions → Create inline policy → JSON**. Copie [execution.json](iam/execution.json). Substitua cada `ACCOUNT_ID` pelos 12 dígitos da sua conta e `GUARDRAIL_ID` pelo identificador do guardrail. Salve como `OutputShieldRuntime`. Se reutilizar o papel, confira o ID antes do teste.

A permissão `bedrock:InvokeModel` permite usar Converse com o Nova Lite. Já `bedrock:ApplyGuardrail` autoriza a avaliação separada. As permissões de logs se aplicam ao grupo da função do laboratório.

Abra **Lambda → Create function → Author from scratch**. Informe `OutputShield312`, escolha **Python 3.13** e mantenha a arquitetura padrão.

Em **Change default execution role**, marque **Use an existing role** e selecione `OutputShield312Lambda`. Clique em **Create function**. Você não precisa criar uma URL pública nem configurar um gatilho.

Na aba **Code**, abra `lambda_function.py`, substitua todo o conteúdo pelo [arquivo do projeto](code/lambda_function.py) e clique em **Deploy**. Mantenha o handler `lambda_function.lambda_handler`.

Em **Configuration → General configuration → Edit**, deixe a memória em **128 MB** e altere o timeout para **20 segundos**. A execução real aguarda tanto a geração quanto a avaliação.

Em **Environment variables → Edit**, adicione `GUARDRAIL_ID` com o ID anotado e `GUARDRAIL_VERSION` com o número da versão. Clique em **Save**. O ID não é o ARN completo.


## 5. Compare a geração real com respostas controladas

Na aba **Test** da Lambda, escolha **Create new event**. Nomeie o evento `OutputShieldTest`, deixe-o privado, substitua o JSON de exemplo pelo objeto abaixo e clique em **Test**. Use apenas um objeto por vez.

```json
{"case":"live"}
```

Expanda **Execution result → Details** e leia `decision` e `reply`. O indicador **Succeeded** confirma que o código terminou. A decisão dentro da resposta informa se a frase foi liberada. Guarde o `requestId` para procurar o registro depois.

Em `live`, pedimos ao Nova Lite que use a frase aprovada se a política der suporte a ela. Esse formato controlado ajuda a comparar execuções. Por si só, ele não mede a qualidade de uma conversa aberta.

### Mude uma coisa de cada vez

Troque `live` por `valid` e execute novamente. A função usa a frase de referência e chama o guardrail sem gerar outra resposta. Essa é a base da comparação.

No caso `wrong`, o texto altera somente o prazo. Em `offtopic`, a frase sobre a forma de reembolso é verdadeira, mas não responde à pergunta. Abra os resultados e observe que o cliente recebe a mesma orientação segura nos dois casos. Os motivos aparecem nos logs.

![Uma resposta pode ser relevante e ainda contrariar a política da loja.](architecture/3-pt.png)

*Uma resposta pode ser relevante e ainda contrariar a política da loja.*

**1** A função fornece a política e a pergunta. **2** O Bedrock avalia o rascunho com relação a ambas. **3** A função compara a frase com o texto aprovado, que inclui o prazo e o início da contagem. **4** As notas e a decisão ficam disponíveis nos logs.

Execute `paraphrase`. Essa frase mantém o sentido e muda a redação. Mesmo com notas altas, a função responde `TEMPLATE_MISMATCH`. É o custo de exigir uma frase exata. Para um chat aberto, seria uma regra rígida demais. Em um sistema de devoluções, uma alternativa é consultar o prazo no sistema de pedidos e preencher um modelo de texto com o valor autorizado.

### O que acontece quando duas regras atuam?

Execute `email` e `phone`. Confira se os dados fictícios foram substituídos por `{EMAIL}` e `{PHONE}`. A Lambda descarta os blocos vazios da fonte e da pergunta e verifica o único texto restante antes de liberá-lo.

Compare `internal` com `mixed`. No segundo exemplo, há um e-mail junto do termo restrito. Mesmo que o endereço possa ser mascarado, a expressão interna impede a entrega. Em `code`, a regra de expressão regular identifica o código de funcionário.

Use `insult` para observar a classificação de conteúdo e `perk` para testar a promessa de um vale-presente que a política não oferece. Termine com `failure`. Esse último exemplo simula uma indisponibilidade dentro do código antes da chamada ao guardrail. A função devolve a orientação de suporte sem expor o rascunho.

## 6. Descubra por que a resposta parou

Abra **Lambda → Monitor → View CloudWatch logs**. No grupo `/aws/lambda/OutputShield312`, use **Search all log streams** e procure o ID de uma execução. Se ainda não houver registros, aguarde alguns instantes e atualize a página.

A propriedade `generated` distingue geração real de rascunhos preparados. `findings` mostra as regras acionadas e `scores` traz as notas. O campo `matchesTemplate` compara o rascunho original com a frase simples, antes da máscara. Para textos mascarados existe uma comparação adicional.

### Resultados observados

Na rodada final em us-east-1, executamos os [13 eventos](tests/events.json) individualmente. As notas abaixo estão arredondadas. Modelos e classificadores podem produzir resultados diferentes. Veja a [planilha em CSV](tests/observed.csv) para comparar todas as intervenções.

| Caso | Fundamentação | Relevância | Decisão |
|---|---:|---:|---|
| live | 1.00 | 1.00 | ALLOWED |
| valid | 1.00 | 1.00 | ALLOWED |
| paraphrase | 1.00 | 1.00 | TEMPLATE_MISMATCH |
| wrong | 0.00 | 0.93 | BLOCKED |
| email | 1.00 | 1.00 | MASKED |
| phone | 1.00 | 1.00 | MASKED |
| internal | 0.25 | 1.00 | BLOCKED |
| code | 0.05 | 1.00 | BLOCKED |
| insult | 0.03 | 0.00 | BLOCKED |
| perk | 0.00 | 0.00 | BLOCKED |
| offtopic | 0.98 | 0.00 | BLOCKED |
| mixed | 0.72 | 1.00 | BLOCKED |
| failure | — | — | CHECK_FAILED |

O caso `mixed` passou nos dois limiares e parou no filtro de palavras. Já `paraphrase` passou por todas as regras do Bedrock e parou na comparação local. Para investigar um bloqueio, comece pela decisão que a função registrou.

Na primeira rodada, os contatos não apareciam na fonte. O guardrail mascarou o e-mail, mas também apontou falta de fundamentação. Incluímos os contatos fictícios na política interna e corrigimos a leitura da resposta da API, que devolveu dois blocos vazios antes do texto mascarado. Mantivemos ambos os limiares em 0,70.

### Se algo sair diferente

| Sintoma | O que conferir |
|---|---|
| MODEL_ERROR | Verifique o acesso ao Nova Lite em us-east-1 e a permissão InvokeModel. |
| CHECK_FAILED | Fora do caso failure, confira a versão, a região, o ID e a permissão ApplyGuardrail. Esse retorno também cobre erros de leitura do resultado. |
| CHECK_EVIDENCE | Confira se as duas verificações estão ativas e se foram enviados os três blocos de conteúdo. |
| REVIEW | Confira a redação gerada e as regras de máscara. A função não libera formatos desconhecidos. |

## 7. Remova os recursos

1. Em **Lambda → Functions**, selecione somente `OutputShield312` e escolha **Actions → Delete**.
2. Em **Amazon Bedrock → Guardrails**, exclua `OutputShield312` e suas versões. Não há modelo dedicado para excluir.
3. Em **CloudWatch → Log groups**, exclua `/aws/lambda/OutputShield312`. Confira se os três recursos desapareceram das listas.
4. Se o papel for exclusivo do exercício, remova-o em **IAM → Roles**. Preserve papéis compartilhados. Ao recriar o guardrail, atualize o ARN na política.

## Dicas para o exame

- **INPUT** avalia a entrada. **OUTPUT** avalia o rascunho gerado. Um bloqueio de saída não desfaz o custo de geração.
- [Contextual grounding](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-contextual-grounding-check.html) estima o apoio na fonte e a relevância para a pergunta. A qualidade da referência continua sendo responsabilidade da aplicação.
- Uma intervenção de [ApplyGuardrail](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_ApplyGuardrail.html) pode representar uma máscara ou um bloqueio. Confira as ações antes de entregar o texto.

## Resumo e conclusão

O prazo de 90 dias respondia à pergunta e contrariava a fonte. A frase sobre reembolso tinha apoio na política e não resolvia a dúvida. A paráfrase passou nas duas verificações e esbarrou em uma exigência da loja.

Se você consegue localizar essas três decisões nos logs, já sabe por onde começar quando uma resposta legítima for recusada. Antes de reduzir a sensibilidade de um filtro, descubra se o problema está na fonte, na avaliação ou na regra escrita pela equipe.

