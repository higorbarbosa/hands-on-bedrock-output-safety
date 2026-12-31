# OutputShield | Guia de gravação

```mermaid
flowchart TD
    A[Pessoa no console] -->|Evento de teste| B
    R[Papel IAM de execução] -. Autoriza .-> B
    subgraph Conta AWS
    R
    subgraph us-east-1
    B[Lambda OutputShield312] -->|live| C[Nova Lite]
    C -->|Rascunho| D[Lambda avalia a saída]
    B -->|Amostra fixa| D
    D -->|OUTPUT| E[Bedrock Guardrails]
    E -->|Notas e ações| F[Lambda confere a frase]
    F -->|Decisão| G[CloudWatch Logs]
    end
    end
    F -->|Resposta ou orientação de suporte| A
```

[Mostre a arquitetura.] Imagine que você quer devolver um produto. O atendente responde 90 dias, mas a política da loja diz 30. Em que ponto do atendimento dá para perceber essa diferença?

[Mostre o papel.] Você vai executar o teste pelo console. Quem consulta o modelo e avalia o rascunho é a função Lambda, com as permissões desse papel.

[Selecione live.] Aqui temos geração real. Nos próximos testes vamos escolher uma frase pronta. Assim conseguimos comparar respostas que mudam em um único detalhe.

[Compare wrong e offtopic.] A primeira resposta fala do prazo, mas erra o número. A segunda diz algo verdadeiro sobre o reembolso e deixa a pergunta sem resposta. Veja qual coluna cai em cada caso.

[Mostre paraphrase.] Agora as duas notas são altas. Mesmo assim, a loja só libera um texto aprovado. Esse cuidado tem um custo. Também recusamos uma frase que estava correta.

[Encerre com os logs.] Antes de ajustar a sensibilidade, procure qual regra atuou. Uma máscara pode funcionar e, ainda assim, outra regra impedir a entrega. Agora vamos remover os recursos usados na demonstração.
