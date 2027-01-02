# Contexto do projeto: Ibovespa histórico

Versão 2.0 · 02/01/2027

Memória operacional do projeto: o que está em produção, como os arquivos se encaixam, contratos entre eles, convenções e pendências. Registra só o estado atual.

---

## 1. Visão geral

Página interativa com o fechamento diário do Ibovespa desde 02/01/1968, nominal ou corrigido pela inflação (IPCA ou IGP-DI), com a reação do índice a cada escolha presidencial: eleições diretas, escolhas indiretas e posses de vices que assumiram.

- **Repositório:** `AlexLucs/ibov` (GitHub, público), branch `main`. Guarda todo o conteúdo do projeto, inclusive este arquivo e as instruções para o Claude (`CLAUDE.md`).
- **Publicação:** GitHub Pages, servindo `index.html` da raiz: `https://alexlucs.github.io/ibov/`.
- **Uso offline:** a página abre direto do disco (file://), sem servidor e sem internet.
- **Atualização:** GitHub Actions roda `atualizar_ibov.py` todo dia útil e faz commit dos arquivos de dados quando mudam.
- **Ambiente do usuário:** Windows, Python via `py`. O runner do GitHub é Ubuntu, Python 3.12.

---

## 2. Arquivos em produção

Os nomes são fixos: o HTML, o workflow e o script se referem a eles pelo nome. A versão de cada arquivo é a do último commit que o alterou (ver seção 5, "Versões"). A coluna "Assinatura" serve para conferir um arquivo sem cabeçalho de versão.

Versão atual do projeto: **1.1** (instruções e contexto do Claude no repositório).

| Arquivo | Versão | Papel | Assinatura (para conferência) |
|---|---|---|---|
| `index.html` | 0.8 | Estrutura e CSS da página; carrega os scripts na ordem da seção 3 | cabeçalho `/* Versão 0.8 */` no início do `<style>`; 7 quadros de estatística (`repeat(7,…)`); tabela com 6 colunas (Ano, Escolhido, Véspera, Dia seguinte, Semana, 1 mês); `td:nth-child(2)` com `white-space:normal`; nota da tabela abaixo dela com classe `nota-tabela`; barra `.controles` com grupos `flex:1 1 auto` |
| `app.js` | 0.8 | Toda a lógica da página (IIFE, `'use strict'`) | cabeçalho `Versão 0.8`; padrão `modo: 'ipca'`, `escala: 'value'`; `reacao()` devolve `dia`, `semana` e `mes` (`apos + 20`); linhas de evento em `DATAS[indiceAntes(ev.t)]`; tabela com `.reverse()`; sem quadro "Ao ano" |
| `eventos.js` | 0.7 | Escolhas presidenciais, posses e governos (`window.IBOV_EVENTOS`) | cabeçalho `Versão 0.7`; 17 escolhas (1969 a 2026), 14 governos; Junta Militar desde 01/09/1969 |
| `atualizar_ibov.py` | 1.0 | Baixa dados, valida, grava recente e faz a virada de ano | `Versão 1.0` na docstring; `get()` não repete HTTP 403 nem espera depois da última tentativa; sem `ANO_INICIAL`; `VARIACAO_DIARIA_MAX = 0.25`; `YFINANCE_VERSAO = "1.7.0"`; opções `--simular` e `--hoje` (oculta, só testes) |
| `requirements.txt` | 0.3 | Dependências do script | só `requests==2.34.2` |
| `.github/workflows/atualizar.yml` | 0.9 | Execução agendada | cabeçalho `# Versão 0.9`; 2 linhas de cron (`30 22,23 * * 1-5` e `30 0-2 * * 2-6`, UTC); passo "Já atualizado?" com `-19 hours` e recuo do fim de semana para sexta; `checkout` v7.0.1 e `setup-python` v7.1.0 fixados por SHA |
| `.github/dependabot.yml` | 0.1 | Propostas mensais de atualização (actions e pip) | dois ecossistemas, intervalo `monthly` |
| `vendor/echarts.min.js` | 0.3 | Apache ECharts 5.4.3 (Apache 2.0) | arquivo oficial, sem alteração |
| `README.md` | 1.1 | Uso, arquivos, atualização, virada de ano, eventos, metodologia, versões | seções: Como usar · Arquivos · Atualizar os dados · Virada de ano (automática) · Eventos políticos · Fontes e metodologia · Versões · Licenças; a tabela "Arquivos" inclui os dois CSVs de referência, o `CLAUDE.md` e o `contexto.md`; a metodologia define "1 mês" = 21º pregão; "Tentativas" lista cinco horários, das 19:30 às 23:30 |
| `CLAUDE.md` | 1.1 | Instruções que o Claude lê ao abrir o repositório | seções: Antes de corrigir ou otimizar · Entrega · Testes antes de entregar · Ao concluir |
| `contexto.md` | 1.1 | Este arquivo. Tem também numeração própria, no topo | 7 seções |
| `dados_historicos.js` | gerado (robô) | Fechamentos e inflação consolidados (`window.IBOV_HISTORICO`) | `completoAte` = 31/12/2026; 14.549 pregões, o último em 30/12/2026; inflação até 11/2026. Muda sozinho quando entra inflação nova ou na virada de ano |
| `ibov_recente.js` | gerado (robô) | Fechamentos depois de `completoAte` e inflação dos últimos 3 anos (`window.IBOV_RECENTE`) | um registro por linha; campos `gerado`, `fonte`, `d`, `infl`; `d` fica vazio entre a virada e o primeiro pregão do ano |
| `ibovespa_diario_1968_2026.csv` | 0.1 | Referência mantida: série diária consolidada usada para montar o histórico. Não é lida pela página nem pelo script e não é atualizada | `data;fechamento;fonte`, até 26/10/2026 |
| `inflacao_mensal.csv` | 0.1 | Referência mantida: inflação mensal usada para montar o histórico. Não é lida pela página nem pelo script e não é atualizada | `mes;igpdi_pct;ipca_pct;encadeado_pct;fonte_encadeado`, 1968–09/2026 |

Qualquer arquivo fora desta tabela não faz parte do projeto. O Projeto do Claude não guarda cópia de nenhum deles: as instruções de lá só apontam para o `CLAUDE.md` e este arquivo.

SHAs das actions: `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1` (v7.0.1) e `actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0` (v7.1.0).

---

## 3. Arquitetura e fluxo de dados

**Ordem de carga no `index.html`:**
1. `vendor/echarts.min.js`
2. `dados_historicos.js`
3. `eventos.js`
4. `ibov_recente.js` (opcional)
5. `app.js`

Tudo por `<script src>`, porque a página aberta do disco não pode ler JSON ou CSV com `fetch`.

**Junção dos dados no navegador:** `app.js` lê o histórico e aplica o recente por cima, a partir da primeira data que o recente traz. A inflação do recente sobrescreve ou estende os arrays mensais. Se o recente estiver malformado, a página usa só o histórico e registra o erro no console.

**Execução do script (`atualizar_ibov.py`):**
1. Lê `completoAte` do histórico. Baixa da B3 os anos a partir do dia seguinte a essa data: normalmente só o ano corrente; em janeiro, até a virada ser feita, também o ano que terminou.
2. Se a B3 falhar num ano, só aquele ano vem do Yahoo Finance. O yfinance é instalado na hora, na versão fixada. HTTP 403 da B3 é tratado como recusa e vai direto para o Yahoo; as outras falhas são repetidas até 4 vezes.
3. Valida a série (seção 6).
4. Faz a virada de ano: anos encerrados vão para o histórico; meses de inflação com IPCA e IGP-DI publicados até o mês de `completoAte` também.
5. Grava de forma atômica (`.tmp` + `os.replace`), histórico antes do recente. Sem mudança, não grava nada.

**Workflow:**
- Cinco tentativas por dia útil, de hora em hora: 19:30, 20:30, 21:30, 22:30 e 23:30 de Brasília.
- Em execução agendada, o passo "Já atualizado?" encerra o job em segundos se o último pregão esperado já está no `ibov_recente.js`. Se não está, a tentativa roda completa.
- Último pregão esperado = data de Brasília de 19 horas atrás (antes das 19h, ainda é o da véspera), recuando para sexta se cair no fim de semana. Feriados não são tratados: nesses dias, todas as tentativas rodam completas e terminam com "Sem dados novos".
- Inflação divulgada depois da última gravação entra junto com o pregão seguinte, porque as tentativas repetidas não baixam nada.
- O GitHub cria as execuções agendadas com atraso de horas e nem todas acontecem (ver seção 7). Uma tentativa atrasada procura o último pregão que já deveria estar publicado.
- Execução manual (`workflow_dispatch`) sempre roda completa e serve para atualizar na hora.
- Commit só quando há diff. Mensagem `dados: AAAA-MM-DD`, com o sufixo "(histórico consolidado)" quando o histórico muda.
- Antes do push faz `git pull --rebase --autostash`.
- `concurrency` impede duas execuções simultâneas.

---

## 4. Contrato comum entre os arquivos

**`window.IBOV_HISTORICO`** (`dados_historicos.js`, gerado pelo script, não editar à mão):
- `inicio`: `"01/01/1968"`. Os deslocamentos de `dias` são contados a partir dessa data.
- `completoAte`: `"dd/mm/aaaa"`, até onde os fechamentos estão consolidados.
- `dias[]`: deslocamento em dias corridos em relação ao pregão anterior (o 1º, em relação a `inicio`).
- `fechamentos[]`: pontos na escala atual da B3, mesmo tamanho de `dias`.
- `inflacao`: `{ inicio: "01/1968", ipcaEncadeado: [...], igpdi: [...] }`, com variação % mensal. `ipcaEncadeado` é IPCA a partir de 01/1980 e IGP-DI antes.

**`window.IBOV_RECENTE`** (`ibov_recente.js`, gerado pelo script):
- `gerado`: `"dd/mm/aaaa HH:MM"`, horário de Brasília da última gravação com dados novos.
- `fonte`: `"B3"`, ou `"B3 + Yahoo Finance (ano, ...)"`.
- `d`: `[["dd/mm/aaaa", fechamento], ...]` em ordem crescente, só datas depois de `completoAte`. Pode ser `[]`.
- `infl`: `[["mm/aaaa", ipca|null, igpdi|null], ...]`, com os últimos 3 anos; `null` = não divulgado.
- Formato de texto: prefixo `window.IBOV_RECENTE = `, um registro por linha, para diffs legíveis.

**`window.IBOV_EVENTOS`** (`eventos.js`, editável à mão):
- `escolhas[]`: `{ data, nome, tipo: "direta"|"indireta"|"vice", posse?, obs? }`. `nome` no formato `"Titular → Vice"` indica vice que assumiu no mandato.
- `governos[]`: `{ desde, nome }`, quem governava a partir de cada data.

**Regra de continuidade:** o recente começa no dia seguinte a `completoAte`. O script garante isso; um arquivo montado à mão precisa respeitar a regra para não abrir buraco no gráfico.

**Datas:** sempre `dd/mm/aaaa` nos arquivos de dados. Em `app.js`, datas são milissegundos UTC à meia-noite.

---

## 5. Convenções de código

**Gerais:**
- Nomes de variáveis, funções, comentários, mensagens e documentação em português do Brasil.
- Texto da interface em PT-BR, voz ativa, sem jargão técnico.
- Formatação numérica `pt-BR`: vírgula decimal, ponto de milhar.

**Python (`atualizar_ibov.py`):**
- Type hints e docstring de módulo com uso e comportamento.
- Constantes em maiúsculas no topo.
- Saída de erro com código 1 e mensagem iniciando por `ERRO:`; avisos com `Aviso:`.
- Nenhum arquivo é tocado se a validação falhar.
- Fuso de Brasília fixo em UTC−3 (`FUSO_BRASILIA`), sem depender de `tzdata`.
- Dependências fixadas em `requirements.txt`; o yfinance fica de fora e é instalado só no fallback.

**JavaScript (`app.js`):**
- Uma IIFE com `'use strict'`, sem dependências além do ECharts.
- Nomes descritivos (`DATAS`, `NOMINAL`, `exibida`, `picos`, `estado`), comentários por bloco.
- Todo texto vindo de `eventos.js` passa por `esc()` antes de entrar no HTML.
- Leitura do zoom só no evento `datazoom`, agrupada por `requestAnimationFrame`. O tooltip não chama `getOption()`.
- Zoom disparado pelo código usa a flag `zoomProgramatico`, para não desmarcar os botões de período.
- `window.IBOV_DEBUG` exposto só para depuração.

**HTML/CSS (`index.html`):**
- Sem recursos externos: fontes do sistema e biblioteca em `vendor/`.
- Cores como tokens em `:root`, com tema escuro por `prefers-color-scheme` e por `data-theme`.
- Layout sem espaço vazio: os quadros e a barra de controles preenchem a largura em todas as larguras de tela.
- A tabela de eventos cabe sem rolagem horizontal no desktop: só a coluna "Escolhido" quebra linha. Em tela estreita, a tabela rola dentro do próprio quadro (`.tabela`), nunca a página.

**Versões:**
- Cada commit de mudança leva como mensagem o número da versão do projeto (`1.0`, `1.1`, ...); os commits do robô levam `dados: AAAA-MM-DD`. Commits de merge e do Dependabot mantêm a mensagem do GitHub.
- A versão de um arquivo é a do último commit que o alterou.
- Arquivos de código e `eventos.js` levam uma linha `Versão x.y` no cabeçalho, atualizada sempre que o arquivo muda. A linha é criada na primeira alteração de cada arquivo depois da 0.7 (já existe em `eventos.js`, `app.js`, `index.html`, `atualizar.yml` e `atualizar_ibov.py`). Arquivos de dados gerados e os CSVs de referência não levam cabeçalho de versão.
- Os nomes dos arquivos nunca mudam com a versão.

**Workflow:**
- Actions fixadas por SHA, com a versão em comentário.
- Permissão `contents: write` só no job.
- Horários no minuto 30, de hora em hora, a partir das 19:30 de Brasília. Em dezembro de 2026, a B3 ainda não tinha o fechamento do dia às 18:28 e já tinha às 19:08; não agendar antes das 19h.
- Se o horário da 1ª tentativa mudar, conferir o `-19 hours` do passo "Já atualizado?": ele precisa cair no próprio dia na 1ª tentativa.

---

## 6. Decisões e metodologia (estado atual)

**Fontes:**
- Eventos políticos: datas conferidas na Wikipédia em português (páginas de cada eleição, posse e governo).
- Ibovespa 1968–1997: planilha IBOVDIA.XLS da B3. A partir de 1998: CSVs "Evolução Diária" da B3.
- Valores na escala atual de pontos, com as divisões já aplicadas pela B3. Por isso os anos 60 têm valores minúsculos, mostrados em notação científica.
- A série 7 do SGS do Banco Central termina em 30/09/2019 e não é usada.
- Inflação: IPCA (SGS 433) e IGP-DI (SGS 190), mensais.
- Os dois CSVs de referência ficam no repositório como registro da montagem do histórico e não são atualizados.

**Correção pela inflação:**
- A inflação do mês é distribuída geometricamente pelos dias.
- Depois do último mês divulgado, o índice de preços fica constante.
- Os valores reais ficam em pontos da **última data visível** no gráfico (a âncora muda com o zoom).

**Reação a eventos:**
- Base = último pregão antes da data do evento.
- "Dia seguinte" = primeiro pregão depois da data.
- "Semana" = 5º pregão depois da data.
- "1 mês" = 21º pregão depois da data (critério em pregões, coerente com a "Semana").
- As três colunas seguem o modo da página (nominal, Real · IPCA, Real · IGP-DI).
- Enquanto o pregão de referência não existe: "aguardando" (nenhum pregão depois do evento) ou "em andamento".
- Se o evento caiu em dia de pregão, a variação inclui esse dia (marcado com *).
- Posse de vice: conta a data em que ele começou a exercer, mesmo que interinamente.

**Página:**
- Padrão ao abrir: escala Linear, correção Real · IPCA, período Tudo.
- Linha vertical de cada evento fica no último pregão antes dele: todo o movimento do dia do evento aparece à direita.
  - Diretas: laranja tracejado.
  - Indiretas: pontilhado.
  - Vices: cinza com o nome.
- Tabela de eventos com o mais recente no topo e as colunas Ano, Escolhido, Véspera, Dia seguinte (com barra proporcional), Semana e 1 mês. A barra fica só em "Dia seguinte". Clicar numa linha leva o gráfico para os 45 dias antes e depois do evento.
- Os avisos ficam abaixo da tabela, com o tamanho de texto do rodapé.
- Quadros de estatística, nesta ordem: Período, Variação (ou Variação real), Máxima, Mínima, Maior queda do topo, Melhor dia, Pior dia. Títulos em uma linha; valores que não cabem encolhem a fonte.
- Crosshair com `snap: false`. O tooltip mostra:
  - data e dia da semana;
  - fechamento (e o nominal, no modo real);
  - variação no dia;
  - variação desde o início do período visível;
  - distância até o topo anterior;
  - governo vigente;
  - eleito a empossar, entre a eleição e a posse.
- Escala log usa a faixa real dos dados (`min·0,97` a `max·1,03`), não potências de 10.
- Eixo Y sem rótulos; os valores aparecem no tooltip.

**Validação no script:**
- Recusa datas duplicadas ou fora de ordem e fechamento ≤ 0.
- Recusa variação diária acima de 25% (o circuit breaker da B3 é ±20%).
- Recusa salto acima de 25% entre o fim do histórico e o primeiro dado novo.
- Recusa série que termina antes da versão já publicada.
- Só consolida um ano no histórico se o último pregão dele for de 20/12 em diante.

**Valores de referência** (para conferir regressões):

| Evento | Dia seguinte | Semana | 1 mês | 1 mês · IPCA |
|---|---|---|---|---|
| 1969 Médici | 0,00% | −0,54% | −9,30% | −10,68% |
| 1974 Geisel | −2,53% | −5,45% | −3,32% | −6,17% |
| 1978 Figueiredo | −0,02% | −0,95% | −2,45% | −5,24% |
| 1985 Tancredo | −6,37% | −5,35% | −13,10% | −22,34% |
| 15/03/1985 Sarney | +3,02% | +0,54% | −10,60% | −18,96% |
| 1989 Collor | +6,57% | +18,70% | +109,13% | +25,48% |
| 02/10/1992 Itamar | −12,67% | −14,74% | −4,29% | −25,12% |
| 1994 FHC | −2,72% | −8,24% | −17,80% | −20,08% |
| 1998 FHC | −4,47% | +1,84% | +19,45% | +19,44% |
| 2002 Lula | −4,40% | +1,25% | +1,17% | −1,60% |
| 2006 Lula | −1,09% | +4,88% | +6,62% | +6,24% |
| 2010 Dilma | +1,26% | +2,81% | −1,88% | −2,76% |
| 2014 Dilma | −2,77% | +5,17% | +6,97% | +6,42% |
| 12/05/2016 Temer | −1,82% | −4,99% | −5,88% | −6,51% |
| 2018 Bolsonaro | −2,24% | +4,52% | +4,65% | +4,77% |
| 2022 Lula | +1,31% | +0,70% | −1,79% | −2,25% |
| 2026 Lula | −13,88% | −18,12% | −18,72% | −18,99% |

As três primeiras colunas de valores são nominais. A coluna "1 mês · IPCA" usa os dados de inflação até 11/2026; anos antigos não mudam com novos meses de inflação, porque a variação é uma razão entre duas datas.

Para 2026: véspera 23/10 = 205.082,56; 26/10 = 176.608,23; 5º pregão 30/10 = 167.921,80; 21º pregão 25/11 = 166.684,61 (02/11 e 20/11 não tiveram pregão).

---

## 7. Pendências

| # | Pendência | Situação |
|---|---|---|
| 1 | Primeiro pregão de 2027: a B3 respondeu HTTP 403 em 1º e 2/1/2027, antes de haver pregão no ano. Conferir se ela volta a responder e se a `fonte` do `ibov_recente.js` é "B3", não "Yahoo Finance (2027)" | Aguardando os primeiros pregões de janeiro |
| 2 | Inflação de dezembro de 2026: conferir a entrada no histórico (log "Virada de ano: inflação de 12/2026" e commit "(histórico consolidado)"). Os pregões de 2026 já foram consolidados, sem diferença em relação aos publicados antes | Aguardando a divulgação, por volta de 10/01 |
| 3 | Atraso do agendador do GitHub: entre 17/12/2026 e 02/01/2027, só duas das cinco tentativas aconteceram por dia útil, a primeira entre 22:28 e 01:18 de Brasília, sem nenhuma falha de execução. Causa externa; mudar o cron não resolve. Solução conhecida: disparar o `workflow_dispatch` de fora (cron-job.org ou Agendador de Tarefas do Windows, com token restrito ao repositório e permissão de escrita só em Actions) | Disparador externo adiado por decisão do usuário; até lá, "Run workflow" quando houver pressa |
| 4 | Cache antigo do pip no GitHub (~51 MB, da época do yfinance no requirements) | Opcional: apagar em Actions → Caches |
| 5 | Eleição de 2030: acrescentar em `eventos.js` (pode ser antes da data; a tabela mostra "aguardando") e, após a posse, o novo governo | Aguardando a data |
| 6 | PRs mensais do Dependabot: aceitar versões menores após conferir o diff; ler o changelog das versões maiores | Rotina |
