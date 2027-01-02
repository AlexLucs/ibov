# Projeto Ibovespa histórico

Página com o fechamento diário do Ibovespa desde 1968 e a reação do índice a cada escolha presidencial. Responda em português do Brasil.

O `contexto.md`, na raiz deste repositório, é a memória operacional do projeto: arquivos em produção e suas assinaturas, contratos entre os arquivos, convenções, metodologia e pendências. O `README.md` explica o uso. Este repositório é a única fonte: não mantenha cópias desses arquivos no conhecimento do Projeto do Claude.

## Antes de corrigir ou otimizar qualquer arquivo

1. Leia o `contexto.md` inteiro antes de propor qualquer mudança.
2. Confira se os arquivos batem com a versão e a assinatura registradas na seção 2. Se divergirem, aponte a divergência antes de seguir.
3. Respeite o contrato entre os arquivos (seção 4) e as convenções de código (seção 5). Mudança que quebre algum deles, como o formato de `IBOV_HISTORICO`, `IBOV_RECENTE` ou `IBOV_EVENTOS`, a ordem de carga dos scripts ou a regra de continuidade entre histórico e recente, precisa ser apresentada e justificada antes.
4. Mudança de metodologia (seção 6) altera números exibidos: mostre o efeito nos valores de referência antes de aplicar.
5. Veja na seção 7 se a pendência já tem decisão. Não decida no lugar do usuário o que está marcado como [A definir].
6. Apresente os pontos de mudança e as decisões em aberto antes de codificar, e só implemente depois da confirmação.

## Entrega

- Trabalhe num branch a partir do `main` atualizado (o robô faz commits de dados quase todo dia útil) e abra um pull request. Não faça push direto no `main`. O merge é do usuário.
- Cada entrega é uma nova versão do projeto (1.1 → 1.2), e a mensagem do commit é o número da versão. Confira no `main` e nos PRs abertos qual é a próxima: duas threads em paralelo não podem usar o mesmo número.
- Os nomes dos arquivos são fixos; a versão não vai no nome. Todo arquivo de código alterado tem a linha `Versão` do cabeçalho atualizada (ou criada).
- Não edite à mão `dados_historicos.js` nem `ibov_recente.js`: são gerados pelo script.

## Testes antes de entregar

- **Página:** abra o `index.html` num navegador via `file://` (Playwright, por exemplo). Não pode haver erro no console, e a tabela de eventos deve bater com os valores de referência da seção 6. A página abre em Real · IPCA; as três primeiras colunas de referência são do modo Nominal.
- **Script:** quando a mudança o afetar, simule a validação e a virada de ano. `--simular` não grava nada e `--hoje dd/mm/aaaa` muda a data de referência.
- **Rede:** o ambiente em nuvem do Claude pode bloquear a B3, o Banco Central e o Yahoo. Nesse caso, `ProxyError` é do ambiente, não do script: diga isso e teste com respostas simuladas ou com "Run workflow" no branch (que faz commit no branch se houver dados novos).

## Ao concluir

Ofereça atualizar o `contexto.md`. Se o usuário aceitar, inclua a mudança no mesmo pull request:

- incremente a versão do arquivo (v2.0 → v2.1; mudança estrutural → v3.0) e atualize a data;
- atualize a versão do projeto e a tabela de arquivos (versão e assinatura), os contratos, as decisões e as pendências (resolvidas saem, novas entram);
- atualize o `README.md` quando a mudança afetar o uso, os arquivos ou a metodologia;
- registre só o estado atual e estável, sem histórico de mudanças;
- marque como [A definir] o que não foi decidido, em vez de supor.
