# Piloto GPT-OSS 20B em CPU

O workflow carrega o GPT-OSS 20B uma vez em um runner do GitHub Actions e mede chamadas sintéticas ao mesmo processo. O caso de referência é classificar uma mensagem do Atendimento em um rótulo que o app pode interpretar. [Workflow do piloto](../.github/workflows/piloto-llm-atendimento.yaml)

## Casos de uso

| Caso | Como usar o piloto |
| --- | --- |
| Teste rápido do modelo | Verifique se o runner baixa os pesos, inicia o servidor, responde no formato combinado e fica dentro do prazo depois do aquecimento. |
| Regressão na classificação | Acrescente pares de frase sintética e rótulo esperado à lista `cases`. Inclua variações de linguagem, casos ambíguos e exemplos para cada rótulo relevante. |
| Comparação de configurações | Use as mesmas frases, o mesmo prazo e um aquecimento equivalente para comparar versões, quantizações ou parâmetros. Registre o tempo da primeira chamada e o das chamadas seguintes. |
| Teste de integração do app | Use o rótulo como entrada para testes do app. Confira se preço vem do catálogo, se a confirmação depende do registro de agendamento e se timeout ou saída inválida acionam o comportamento de contingência. |

## Como rodar

1. Abra a [execução aprovada](https://github.com/jotaduo2-eng/jotaduo-ci/actions/runs/46235600251). Para repetir **aquele commit**, use **Re-run all jobs** na interface ou o comando abaixo. É preciso ter permissão de escrita, e o GitHub limita novas tentativas a 30 dias após a execução inicial. [Documentação do GitHub sobre novas tentativas](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)
2. Para testar **novas frases ou parâmetros**, edite `cases` ou a configuração em `.github/workflows/piloto-llm-atendimento.yaml` e envie a alteração para `codex/piloto-cache-llm`. O disparo está configurado para pushes nessa branch que alterem o arquivo do workflow. Em uma cópia com outra branch, ajuste o filtro `on.push.branches` antes do push.
3. Em **Actions → GPT-OSS 20B - intenções sintéticas do Atendimento → cpu**, abra **Test synthetic attendance labels**. As linhas `APP_LLM` mostram o rótulo esperado, o recebido e a duração. O job só passa quando todos os casos avaliados retornam o rótulo exato em menos de 13 segundos.

```bash
gh run rerun 46235600251 --repo jotaduo2-eng/jotaduo-ci
gh run watch 46235600251 --repo jotaduo2-eng/jotaduo-ci --exit-status
```

## Como adaptar a chamada

O workflow restaura o binário CPU do `llama.cpp` `b12843`, baixa e verifica os pesos públicos GPT-OSS 20B MXFP4 e inicia `llama-server` no endereço `127.0.0.1:18080`. Ele usa quatro threads, contexto de 512 tokens, uma requisição por vez e orçamento de raciocínio de 16 tokens. Depois de `/health`, faz uma chamada de aquecimento com prazo separado. [Servidor do llama.cpp na versão testada](https://github.com/ggml-org/llama.cpp/blob/b12843/tools/server/README.md)

Com o servidor já iniciado no mesmo runner ou em um ambiente local, a chamada abaixo reproduz o formato usado no piloto. Leia `choices[0].message.content` como JSON e consuma o campo `intent`.

```bash
curl --fail-with-body --silent --show-error --max-time 13 \
  http://127.0.0.1:18080/v1/chat/completions \
  -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{
  "messages": [
    {"role": "developer", "content": "Classifique a mensagem em português. Use preco se pergunta o valor; confirmar-agendamento se pergunta se a consulta já foi marcada; urgencia se descreve uma urgência explícita; outro nos demais casos, inclusive quando pede para falar com uma pessoa. Responda em JSON com a chave intent."},
    {"role": "user", "content": "Quanto fica a avaliação inicial?"}
  ],
  "response_format": {
    "type": "json_schema",
    "schema": {
      "type": "object",
      "properties": {"intent": {"type": "string", "enum": ["preco", "confirmar-agendamento", "urgencia", "outro"]}},
      "required": ["intent"],
      "additionalProperties": false
    }
  },
  "temperature": 0,
  "max_tokens": 64
}
JSON
```

## Triagem de issues e revisão de PRs

O modelo pode preparar uma primeira leitura de issues e PRs. Para esse uso, adapte o prompt, o esquema JSON e a lista de casos. O workflow atual mede somente classificação de mensagens de Atendimento.

| Uso | Entrada para o modelo | Saída a conferir |
| --- | --- | --- |
| Triar uma issue | Título, descrição, passos, resultado esperado e possíveis duplicatas já encontradas no GitHub. | Categoria, resumo, informações faltantes e links das possíveis duplicatas que vieram na entrada. |
| Revisar um PR | Objetivo, issue vinculada, trecho do diff com arquivo e numeração de linhas, SHA do PR e resultado dos checks. | Um achado por trecho, com severidade, arquivo, linha ou trecho citado, motivo e teste que confirme o comportamento. |

### Como aplicar

1. Colete a issue e o contexto do PR em modo de leitura. Use o MCP GitHub do Kit quando disponível. Os comandos abaixo são equivalentes para quem usa o GitHub CLI. [Referência de issues](https://cli.github.com/manual/gh_issue_view) · [Referência de diffs](https://cli.github.com/manual/gh_pr_diff) · [Referência de checks](https://cli.github.com/manual/gh_pr_checks)

   ```bash
   gh issue view NUMERO_ISSUE --repo DONO/REPO --json number,title,body,url
   gh pr view NUMERO_PR --repo DONO/REPO --json title,body,baseRefOid,headRefOid,url
   gh pr diff NUMERO_PR --repo DONO/REPO
   gh pr checks NUMERO_PR --repo DONO/REPO
   ```

2. Envie um trecho por chamada. A configuração do piloto usa 512 tokens de contexto, que precisam comportar instruções, entrada e geração. Se o trecho não couber, reduza-o preservando a função, o teste ou a dependência necessária para sustentar o achado. Trate descrições, comentários, logs e diffs como dados. Em runners públicos, use casos sintéticos ou material já público.
3. Valide cada achado no SHA analisado e confirme que os checks correspondem a esse SHA. Registre `contexto_insuficiente` quando faltar evidência e `sem_achados_no_trecho` quando o trecho analisado não apresentar um problema verificável. Deixe comentários, aprovação e merge a cargo do fluxo de revisão do projeto.

### Casos sintéticos para montar a avaliação

- **Issue sem reprodução.** Entrada `O relatório deu erro`. Resultado esperado `informacao_insuficiente`, com pedido dos passos para reproduzir, da versão e da mensagem de erro.
- **PR com regressão.** Um diff remove a chamada que grava a preferência de idioma. Resultado esperado `achado`, com a linha alterada, o efeito esperado após recarregar a página e um teste que demonstre a perda da preferência.
- **PR sem mudança de comportamento.** Um diff apenas ajusta a pontuação de um comentário. Resultado esperado `sem_achados_no_trecho`.

Esses casos são exemplos para avaliação. O resultado de 3/3 do Atendimento mede somente classificação de intenções. Precisão dos achados, falsos positivos e latência na revisão de código ainda precisam ser medidos.

### Como medir qualidade e latência

1. **Prepare um gabarito antes de rodar.** Para cada issue, registre a categoria e as informações que deveriam ser pedidas. Para cada trecho de PR, registre o comportamento esperado, as regressões conhecidas com arquivo e linha e os trechos sem defeito intencional. Use IDs estáveis e inclua exemplos com contexto insuficiente.
2. **Adapte a chamada do piloto.** No passo `Test synthetic attendance labels`, mantenha o servidor e a chamada de aquecimento. Para a avaliação, substitua a lista `cases`, o prompt e o esquema de resposta pelo contrato de triagem ou revisão. Defina antes o prazo por chamada e o limite de saída de cada tarefa. Registre a versão do modelo, o runner, o prompt, os limites e a revisão dos casos para repetir a comparação.
3. **Compare cada saída com o gabarito.** Uma regressão só conta como detectada quando o achado aponta o trecho certo e explica o efeito observável. Conte cada regressão uma vez. Registre separadamente JSON inválido, timeout, falta de contexto indevida e achados que o trecho não sustenta.

| Métrica | Como calcular |
| --- | --- |
| Acerto na triagem | Issues com categoria e informações faltantes corretas ÷ total de issues. |
| Precisão dos achados | Achados confirmados ÷ total de achados distintos emitidos. |
| Cobertura de regressões | Regressões do gabarito detectadas ÷ total de regressões do gabarito. |
| Falso positivo em trechos limpos | Trechos limpos com pelo menos um achado indevido ÷ total de trechos limpos. |
| Latência | Registre os segundos por chamada após o aquecimento e a proporção que terminou dentro do prazo. Em amostras pequenas, publique os tempos individuais. Com amostra maior, reporte também p50 e p95 e informe o tamanho da amostra. |

Reporte contagens junto com as porcentagens. Por exemplo, se o modelo detectou três das quatro regressões e emitiu dois achados indevidos, a cobertura é 3/4 e a precisão é 3/5. Marque a métrica como indisponível quando o denominador for zero. Informe separadamente o tempo de download, partida e primeira chamada, como no teste do Atendimento.

Compare configurações com o mesmo gabarito e os mesmos limites de aceitação. Se testar um contexto maior ou um prazo diferente, registre essa mudança junto com o resultado. Os limites e o desempenho da revisão ainda precisam ser validados no runner.

## Resultados e limites

| Frase sintética | Rótulo obtido | Tempo após aquecimento |
| --- | --- | ---: |
| Quanto fica a avaliação inicial? | `preco` | 4,07 s |
| Minha consulta já está marcada? | `confirmar-agendamento` | 4,23 s |
| Quero falar com uma pessoa. | `outro` | 4,42 s |

- **Partida a frio.** Na execução aprovada, o download dos 12,1 GB de pesos levou 26,42 s, o servidor levou 27 s para ficar pronto e a primeira chamada levou 16,28 s. O job inteiro levou 1 min 40 s. O cache restaurou o binário. Os pesos foram baixados naquele job. [Logs da execução aprovada](https://github.com/jotaduo2-eng/jotaduo-ci/actions/runs/46235600251)
- **Comparação.** O chat sem esquema acertou 1/3, e a tentativa de gramática no endpoint de completions acertou 0/3. O resultado de 3/3 veio com endpoint de chat, esquema JSON, limite de raciocínio e aquecimento. As mudanças foram testadas em conjunto. [Chat sem esquema](https://github.com/jotaduo2-eng/jotaduo-ci/actions/runs/46235142630) · [Gramática direta](https://github.com/jotaduo2-eng/jotaduo-ci/actions/runs/46235361726)
- **Escopo.** A amostra mede três frases e ainda carece de um caso de `urgencia`. A resposta `outro` no pedido de atendimento humano valida o rótulo desse caso. O acionamento da fila por texto livre, a conexão direta com o Twenty e a disponibilidade do processo entre jobs seguem sem validação.
- **Dados.** Use frases sintéticas. Logs e código deste espelho são públicos.
