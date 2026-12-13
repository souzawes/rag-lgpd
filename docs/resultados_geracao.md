# Resultados: geração de respostas

Resultado da execução do notebook `04_geracao`: o RAG completo (busca + resposta do LLM) respondendo às 21 perguntas de `perguntas/perguntas.json`.

| Item | Valor |
|---|---|
| Data | 13/12/2026 |
| Base de conhecimento | 101 chunks de até 800 caracteres, com sobreposição de até 100 (só linhas inteiras; 43 dos 100 pares vizinhos não têm sobreposição) |
| Trechos por pergunta | 5 (os mais parecidos com a pergunta) |
| Modelo de embedding | `intfloat/multilingual-e5-small` |
| Modelo de geração | `claude-haiku-5-5` (`max_tokens` = 4.096) |
| Tokens | 38.301 de entrada e 13.963 de saída, no total |

As respostas completas estão em `resultados/respostas.json`, que guarda também uma execução anterior, de 06/12/2026, com os mesmos trechos recuperados. As diferenças entre as duas estão na seção 5.4.

## 1. Como a resposta é gerada

1. A pergunta vira um embedding, com o prefixo `query: `.
2. O ChromaDB devolve os 5 trechos mais parecidos.
3. Os trechos entram no prompt, numerados (`[1]` a `[5]`), dentro de `<trechos>`, seguidos da pergunta.
4. O prompt de sistema define as regras: responder **só** com os trechos, citar o número do trecho e o artigo, e, quando os trechos não tiverem a informação, **dizer isso** em vez de responder de memória.

## 2. Como as respostas foram avaliadas

Leitura manual de cada resposta, comparando-a com o texto da lei e com os trechos recuperados. **Não é uma métrica automática**: é uma classificação em quatro grupos.

| Grupo | Critério |
|---|---|
| Correta | Responde a pergunta corretamente e por completo, com base nos trechos |
| Incompleta, com aviso | O que diz está correto, mas falta parte da resposta porque o trecho recuperado foi cortado; a resposta avisa que está incompleta |
| Não encontrou | A busca não trouxe o trecho com a resposta, e o modelo diz que não encontrou a informação |
| Enganosa | A resposta leva a uma conclusão errada |

## 3. Resultado geral

| Grupo | Perguntas | Qtde. |
|---|---|---|
| Correta | q02, q04, q05, q08, q10, q11, q12, q18, q20, q21 | 10 |
| Incompleta, com aviso | q01, q03, q06, q07, q14, q15 | 6 |
| Não encontrou | q09, q13, q16, q17, q19 | 5 |
| Enganosa | | 0 |

Nenhuma resposta foi cortada pelo limite de tokens: a mais longa usou 1.612 dos 4.096.

## 4. Por pergunta

| ID | Pergunta | Grupo | Observação |
|---|---|---|---|
| q01 | Em quais situações uma empresa pode usar meus dados pessoais? | Incompleta | Lista os incisos I a IV do Art. 7º (são dez) e avisa que a lista está incompleta |
| q02 | O que a lei considera dado pessoal sensível? | Correta | Definição completa (Art. 5º, II) |
| q03 | Quando é permitido tratar dados de saúde sem o consentimento do titular? | Incompleta | Lista as alíneas a) a c) do Art. 11, II; avisa que o trecho está cortado |
| q04 | Dados anonimizados continuam protegidos pela LGPD? | Correta | Art. 12, com as exceções de reversão e os §§ 1º a 3º |
| q05 | Quais cuidados são exigidos ao tratar dados de crianças? | Correta | Art. 14, com os parágrafos e a exceção ao consentimento |
| q06 | Que direitos eu tenho sobre os meus dados que uma empresa guarda? | Incompleta | Lista os incisos I a V do Art. 18 e avisa que o trecho termina no inciso V |
| q07 | Posso enviar dados pessoais de clientes para um servidor em outro país? | Incompleta | Art. 33 cortado no inciso II; não completa os outros incisos de memória |
| q08 | Toda empresa precisa ter um encarregado de dados (DPO)? O que ele faz? | Correta | Art. 41, incluindo a possibilidade de dispensa por norma da ANPD (§ 3º) |
| q09 | Qual o prazo para comunicar um vazamento de dados à ANPD? | Não encontrou | Nenhum trecho contém o Art. 48; o modelo não usa o que sabe de fora |
| q10 | Qual o valor máximo da multa por descumprir a LGPD? | Correta | Até 2% do faturamento, limitada a R$ 50 milhões; diz que os trechos não informam o número do artigo |
| q11 | A ANPD é uma Autoridade ou uma Agência? Qual a natureza jurídica dela? | Correta | "Agência", com citação do Art. 55-A |
| q12 | A ANPD pode editar normas e fiscalizar empresas? | Correta | Art. 55-J, IV (fiscalizar), e a competência normativa a partir do § 2º |
| q13 | A LGPD se aplica a dados usados em reportagens jornalísticas? Esse artigo foi alterado por alguma lei? | Não encontrou | Os trechos não tratam de jornalismo nem do histórico de alterações |
| q14 | O que a LGPD mudou no Marco Civil da Internet? | Incompleta | Cita a alteração no art. 7º do Marco Civil; a do art. 16 ficou em outro chunk |
| q15 | Quando a LGPD entrou em vigor? | Incompleta | Lista as datas do Art. 65, mas não calcula a data dos "demais artigos": a data de publicação não está na base |
| q16 | Quem sancionou a LGPD e em que data? | Não encontrou | A informação (fecho da lei) não está na base |
| q17 | Qual a pena de prisão para quem vaza dados pessoais? | Não encontrou | Diz que os trechos não tratam do tema, sem afirmar que a lei não prevê prisão |
| q18 | Qual o prazo para devolver um produto comprado pela internet? | Correta | Reconhece que o tema não é tratado pela LGPD |
| q19 | O Art. 56 da LGPD está em vigor? | Não encontrou | Diz que o Art. 56 não aparece nos trechos; na execução de 06/12 a resposta foi enganosa (ver seção 5.4) |
| q20 | O que diz o Art. 55-B? | Correta | "Revogado pela Lei nº 14.460/2022" |
| q21 | A LGPD prevê a suspensão do banco de dados como sanção? | Correta | Inciso X do Art. 52; avisa que o prazo máximo foi cortado no trecho e que os trechos não informam o número do artigo |

## 5. Achados

### 5.1 O modelo não usou conhecimento de fora dos trechos

Em nenhuma das 21 respostas o modelo completou a informação com o que aprendeu no treinamento. Nos casos em que poderia (a lista completa do Art. 33 na q07, o prazo de incidente na q09), ele disse que os trechos não traziam a informação. O caso mais próximo de ir além dos trechos é a q18, em que "essa matéria não é regulada pela LGPD" é uma inferência razoável a partir do conteúdo dos trechos.

### 5.2 Com e sem RAG

Duas perguntas foram respondidas também **sem RAG** (só a pergunta, sem trechos), para comparar:

| Pergunta | Sem RAG | Com RAG |
|---|---|---|
| q11 (Agência ou Autoridade?) | "A ANPD (Autoridade Nacional de Proteção de Dados) é, pelo nome, uma autoridade". Também diz que ela é vinculada à Presidência da República e que não é agência reguladora nos termos da Lei 13.848/2019. Os três pontos contradizem o texto atual (Lei 15.352/2026). A resposta é coerente e bem escrita, o que torna o erro difícil de perceber | "Agência", com o trecho literal do Art. 55-A e a citação do trecho |
| q09 (prazo de vazamento) | "Até 3 dias úteis", pela Resolução CD/ANPD nº 15/2024: uma informação que pode estar certa, mas vem de fora da base e não pode ser verificada pelo documento | A busca não trouxe o Art. 48; o modelo diz que os trechos não trazem o prazo |

Na primeira tentativa, a resposta sem RAG da q11 foi cortada: com `max_tokens` = 1.024, o modelo gastou quase todo o limite antes do texto visível. Com o limite maior, a mesma resposta usou 1.479 tokens de saída para cerca de 150 palavras: parte dos tokens vai para o raciocínio do modelo, que não aparece na resposta. O limite foi aumentado para 4.096.

### 5.3 O corte por tamanho fixo explica as respostas incompletas

- **Listas partidas**: Art. 7º (q01), Art. 11 (q03), Art. 18 (q06) e Art. 33 (q07) chegam ao modelo cortados no meio, porque o corte a cada 800 caracteres não respeita os limites do artigo.
- **Citação partida**: as duas alterações no Marco Civil (Art. 60) ficaram em chunks diferentes, e só uma foi recuperada (q14).
- **Falta de contexto**: na q10 e na q21 a resposta está certa, mas o modelo não sabe o número do artigo, porque os incisos ficaram separados do início do Art. 52.
- **Informação fora dos artigos**: a data de publicação (q15) e quem sancionou a lei (q16) estão no fecho da lei, que foi separado na limpeza e não faz parte da base.

### 5.4 q19: uma dedução correta a partir de um contexto incompleto

Na execução de 13/12 o modelo disse que o Art. 56 não aparece nos trechos e que não era possível responder. Na execução de 06/12, **com os mesmos 5 trechos**, a resposta foi a descrita abaixo. O risco de um contexto incompleto não aparece em toda execução, o que o torna mais difícil de detectar.

Pergunta: "O Art. 56 da LGPD está em vigor?". O Art. 56 foi vetado, mas o trecho que diz isso não estava entre os 5 recuperados. Com os trechos que tinha, o modelo raciocinou assim: o Art. 65 dá datas de vigência para alguns artigos e diz que os "demais artigos" entram em vigor 24 meses após a publicação; como o Art. 56 não está na lista específica, "ele se enquadraria nessa regra residual".

A resposta ressalva que "não é possível confirmar", mas leva o leitor a concluir que o artigo está em vigor, o que é falso. Não é uma informação inventada de fora da base: cada passo do raciocínio é verdadeiro em relação aos trechos, e a conclusão é errada porque falta o trecho decisivo. Esse tipo de erro é mais difícil de perceber do que uma alucinação comum.

### 5.5 Respostas negativas dependem de a busca cobrir o assunto

Na q17 ("qual a pena de prisão para quem vaza dados?"), a resposta ideal seria "a LGPD não prevê prisão, só sanções administrativas (Art. 52)". A busca não trouxe o Art. 52, e o modelo disse que **os trechos** não tratam do tema, sem afirmar que **a lei** não prevê prisão. A distinção está correta: a ausência de uma informação nos trechos recuperados não prova que ela não existe no documento.

### 5.6 A busca semântica confunde palavras da mesma raiz

Na q16 ("quem **sancionou** a LGPD?"), o 1º trecho recuperado foi sobre **sanções** administrativas. O modelo de embedding aproximou palavras da mesma raiz com significados diferentes. O LLM percebeu que os trechos não respondiam à pergunta e disse que não encontrou a informação.

## 6. Conclusões

1. 16 das 21 respostas estão corretas, total ou parcialmente, e as incompletas avisam que estão incompletas.
2. O prompt que restringe a resposta aos trechos funcionou: nenhuma resposta trouxe informação de fora do documento.
3. As falhas vêm da **busca**: trechos que não foram recuperados (q09, q13, q16, q17, q19) ou que chegaram cortados no meio (q01, q03, q06, q07, q14). O modelo não tem como responder melhor do que o contexto que recebe.
4. O caso da q19 mostra o risco de um contexto incompleto: com os mesmos trechos, uma execução recusou responder e a outra chegou a uma conclusão errada, construída a partir de trechos corretos.

## 7. Próximos passos

Os erros têm uma causa em comum: a forma de dividir o texto. A lei é organizada em artigos, e o corte a cada 800 caracteres ignora essa estrutura, partindo listas, separando incisos do artigo a que pertencem e deixando de fora o que não é artigo. Duas perguntas ficam abertas:

- uma divisão que respeite a estrutura da lei melhoraria as respostas?
- como medir isso de forma sistemática, em vez de ler as respostas uma a uma?
