# Personal OS 2027 — Documento de Transição (handoff)

> Cole este resumo ao iniciar um novo chat para dar contexto. Última atualização: v3.60.0 (02/12/2026).

## 0. Como continuar em outro chat
- **App em produção (desde v3.26):** GitHub Pages — `https://gabrielamachado2602-a11y.github.io/personal-os/` (repo `github.com/gabrielamachado2602-a11y/personal-os`). Arquivos publicados: `index.html` + `sw.js`. O artefato do claude.ai não carrega o login do Google (CSP), por isso o GitHub Pages.
- **Deploy (desde v3.28.6):** o Claude publica direto — `add_repo` (push) para `gabrielamachado2602-a11y/personal-os`, clone em `/home/claude/personal-os`, commit de `index.html` + `sw.js` na `main` (GitHub Pages publica a `main`). Conferir a versão em `raw.githubusercontent.com/.../main/index.html`. Upload manual pelo site só como alternativa: **substituir** os arquivos (enviar sem apagar cria `index (1).html`, que o site ignora).
- **Artefato antigo (legado):** `https://claude.ai/artifact/SRT6sqs87ySCmQ5EYxyQTt` (slug `cdde6709-96e1-4e7a-9e73-3aa6e0599823`).
- **Arquivos de trabalho locais:** `/home/claude/personal-os/index.html` (HTML único) + `/home/claude/personal-os/sw.js`. Cópia local deste documento em `/home/claude/personal-os/.handoff/handoff-personal-os.md` (fora do git via `.git/info/exclude`) — editar ali e subir com `project_write` + `local_path`. **Não colar aspas escapadas (`\"`) ao gravar pelo `content`** — já corrompeu o documento uma vez (v3.58.3).
- **Versão atual:** `3.60.0` (constante `APP_VERSION`; o `CACHE_NAME` do `sw.js` acompanha a versão). Sempre **subir a versão minor/patch** a cada mudança e **manter o major em 3.x** (mudança de major dispara uma tela de aviso bloqueante).
- **Regra de ouro antes de qualquer troca de versão:** exportar o backup JSON.
- **Não editar em dois chats ao mesmo tempo** — já gerou conflito de versões.
- **Pedido permanente da usuária (27/11/2026):** registrar **toda** mudança no app neste documento, sem perguntar antes.
- **Regra (28/11/2026):** antes de mudar comportamento padrão do app (como planeja, calcula ou mostra algo), perguntar à usuária com as opções e só então publicar. Não remover elementos que ela usa sem perguntar.

## 1. Restrições permanentes (SEMPRE em vigor)
- Orçamento total: **no máximo R$ 100**.
- **Não** contratar serviços, planos pagos ou incluir métodos de pagamento sem aprovação expressa.
- **Não** contratar a API da Anthropic.
- **Nenhum** dado pessoal/financeiro/saúde/diário enviado a serviços externos automaticamente.
- **Não** criar dependência de assinatura paga do Claude.
- **Nunca** armazenar chaves de API, senhas ou credenciais no frontend.
- E-mail e dados pessoais são privados.
- **Regra:** nunca colocar dados pessoais no código (o repositório é público); módulos começam vazios.

## 2. Visão do produto
Sistema integrado de gestão de vida pessoal e profissional, em 3 dimensões conceituais: **Strategic OS** (metas/planejamento), **Operational OS** (tarefas, agenda, finanças, hábitos) e **Intelligence OS** (sinais e recomendações). Pensar como sistema integrado, não dashboards soltos. App de arquivo único, offline-first, dados locais com sincronização opcional no Google Drive da própria usuária.

## 3. Arquitetura técnica
- **HTML único**, CSS/JS inline, sem dependências em runtime (exceto Google Fonts e GIS `https://accounts.google.com/gsi/client`).
- **Armazenamento (decisão validada, v3.23):** gravação dupla.
  - **IndexedDB** (`personalOS2027DB` / store `kv` / chave `state`) = primário, guarda tudo inclusive anexos.
  - **localStorage** (chave `personalOS2027`) = espelho leve (sem os blobs de anexo), + `personalOS2027_savedAt_ms`.
  - No load, usa a fonte **mais recente**.
  - `saveLocal()` grava localmente; `save()` = `saveLocal()` + envio automático ao Drive.
- **As dimensões/subáreas ficam salvas no STATE da usuária.** Mudar o padrão `STATE.dimensions` no código só vale para instalação nova — para mudar dados existentes é preciso **migração** no `load()` (e, se puder voltar pelo Drive, também depois do `mergeStateFrom`).
- **Sincronização de configurações:** `STATE.settings` NÃO é fundido campo a campo pelo Drive (o local vence). Dado que precisa sincronizar entre aparelhos deve ficar numa **lista com `id`** no STATE (ex.: `STATE.finPlan = [{id:'main', …}]`).
- **Google OAuth Client ID:** `331242199714-4oep0l3lv7repif92s643kbhn2aleero.apps.googleusercontent.com` (app em modo teste; e-mail da usuária cadastrado como test user; origem autorizada: `https://gabrielamachado2602-a11y.github.io`).
- **Estética "Cream Editorial" (v3.24.0):** bg `#F0ECE5`, texto `#1A1710`, accent `#A07040`, surface `rgba(255,255,255,0.75)` + blur, borda `#D6CCB8`. Dark: bg `#1A1710`, surface `rgba(38,34,28,0.90)`, accent `#C89050`. Dimensões: profissional `#5A7080`, proposito `#806050`, bemEstar `#6A7860`, repertorio `#907880`. Fontes: Cormorant Garamond (títulos itálicos, stat-values), DM Sans (UI).
- **Validação obrigatória:** Playwright headless (`require('/home/claude/.npm-global/lib/node_modules/playwright')`) + checagem de sintaxe dos scripts inline antes de entregar. Nunca afirmar que testou sem ter testado. Erros `ERR_TUNNEL_CONNECTION_FAILED` (fontes/Google) são do ambiente de teste, não do app. No DOM existem **dois** grupos de abas do Financeiro (`#fin-tabs` na página e `#fin-tabs-sub` na subárea) — nos testes usar `#fin-tabs-sub`.
- **Cuidado com handlers inline:** não usar `JSON.stringify(x)` dentro de `onclick="..."` — as aspas duplas fecham o atributo e o botão para de funcionar (bug da v3.40.0). Usar `'${valor}'` com aspas simples (só para valores seguros: datas/ids) ou `data-*`.
- **Cadeia de wrappers:** o app altera funções envolvendo-as (`const _orig = fn; fn = function(){…}`). Um wrapper novo que **injeta** itens depois de um filtro antigo precisa reaplicar esse filtro (bug da v3.58.2 → v3.58.3). Filtros que valem para qualquer lista de gastos do mês: `!t.fromGoalId`, `!t.transfer`, `!isBenefitTxn(t)` quando for saldo.
- **4 dimensões** com subáreas/facetas: Profissional & Futuro (Financeiro, LinkedIn, Caderneta de Performance), Propósito & Impacto (Instagram), Bem-estar & Energia (Musculação, **Saúde** — com ciclo, plano alimentar e composição corporal —, Autoestima, Habitação, Taekwondo), Repertório & Lazer. **Não existe mais a subárea Alimentação (v3.40.1).**

## 4. Funcionalidades implementadas

### v3.60.0 — Analisar edital automático no Pipeline (02/12/2026)
- **Problema:** Gabi perdia oportunidades (trainee, programas internacionais) porque só descobria os requisitos do processo seletivo em cima da hora — ex.: precisava de carta de recomendação que não dá para obter no mesmo dia.
- **Solução:** campo "Analisar edital" dentro do modal de candidatura do Pipeline. Cole o texto do edital → botão analisa e extrai: deadline, lista de materiais com aviso de antecedência recomendada, avisos de urgência e critérios de elegibilidade.
- **Funções novas:**
  - `_parseEdital(text)` → `{deadline, items[], warnings[], eligibility[]}`. Detecta datas em `dd/mm/yyyy` e "15 de janeiro de 2027"; identifica 11 tipos de requisito com dias de antecedência: carta de recomendação (10d), vídeo (3d), currículo (2d), redação/motivação (3d), teste online (1d), idioma (2d), histórico escolar (5d), formulário (1d), portfólio (5d), dinâmica de grupo (2d), entrevista em inglês (3d). Detecta elegibilidade: formatura prevista, sem experiência, inglês fluente, relocação. Warnings: prazo encerrado, ≤3 dias (vermelho), ≤7 dias (amarelo), carta com ≤12 dias (urgente).
  - `analyzeEdital()`: lê `#app-edital-text`, chama `_parseEdital`, renderiza checklist com checkboxes em `#app-edital-result`, auto-preenche `#app-deadline` se vazio, salva JSON parsed em `dataset.parsed`.
  - `editalCheckChange(idx, checked)`: atualiza `item.done` no dataset ao marcar checkbox.
- **Modal `openApplicationModal`:** nova seção "📋 Analisar edital" com `<textarea id="app-edital-text">`, botão "🔍 Analisar edital" e `<div id="app-edital-result">`. Re-renderiza briefing existente ao abrir.
- **`saveApplication`:** captura `editalText` e `briefing` (com warnings recalculados na data atual) e persiste em `STATE.applications[]`.
- **Card do kanban:** exibe warnings do briefing em vermelho e progresso de itens (ex.: "📋 Preparação: 1/5").
- Commit `a74fddc` na `main`.

### v3.59.0 — Plano alimentar por item com kcal real (02/12/2026)
- **Problema:** o sistema anterior (Segui / Adaptei / Pulei por refeição) era inutilizável: muitos itens para marcar no final do dia, dados não fidedignos, não capturava adaptações reais.
- **Solução:** checklist por item individual dentro de cada refeição; calorias calculadas com base nos itens efetivamente marcados.
- **MEAL_PLAN** reescrito com 7 refeições, cada uma com `items[]`. Itens simples têm `{id, name, portion, kcal}`; itens com múltiplas opções (proteína, carboidrato, legume, folha refogada do almoço; principal do lanche; proteína do lanche) têm `options[]` — radio-like (só um marcado por vez).
- **Calorias pesquisadas individualmente** no TACO / FatSecret BR pela porção prescrita pela nutricionista Elaine de Souza (19/09/2026). Nenhuma regra de 3 ou divisão proporcional.
  - Itens compostos (torta de frango 91g → 179 kcal, pão de queijo fit 81g → 249 kcal, pão de batata doce 58g → 122 kcal, crepioca → 187 kcal): valor direto do PDF da nutricionista.
  - Todos os outros itens: pesquisa individual documentada no histórico do chat.
- **Campo "Extras do dia":** adicionar qualquer alimento fora do plano com kcal informada (pesquisar na hora). Botão ✕ para remover.
- **Novas funções:** `mealToggleItem(date, itemId, groupId)`, `mealAddExtra(date)`, `mealRemoveExtra(date, extraId)`, `mealRefreshCard(date)`, `mealKcalConsumed(date)`.
- **mealSaveLog** agora grava `{date, items:{[id]:true}, extras:[{id,name,kcal}], _mt}` em vez de `{date, meals:{[id]:'segui'/'adaptei'/'pulei'}, _mt}`.
- **Compatibilidade:** `mealToggle` e `mealSetNote` mantidos como stubs vazios (logs antigos não quebram, mas também não são migrados — sem perda de dados críticos pois o sistema anterior não era usado).
- **Notificação** de refeições atualizada para nova estrutura de dados (`log.items`).
- Sintaxe JS validada com `node --check`. Commit `63a7475` na `main`.


### v3.58.4 — Editar e excluir registros do ciclo (02/12/2026)
- A usuária perguntou como ajustar o histórico menstrual: `openCycleModal(id)` e `deleteCycleEntry(id)` existiam, mas o histórico do card só listava os 4 últimos, sem botões.
- Cada linha do histórico (card do ciclo em Saúde) ganhou ✎ (abre o formulário com os dados; título "Editar ciclo") e ✕ (exclui com confirmação); tocar na data também abre. Acima de 4 registros, o resto fica em "Ver todos (N)".
- Formulário com botão **Excluir** quando está editando um registro existente.
- Sem mudança de cálculo (fase, média e próximo ciclo continuam iguais, só recalculados com os dados corrigidos).
- Teste Playwright: 6 registros → editar data/duração do mais recente, excluir um, novo registro sem botão Excluir; sem erros JS.

### v3.58.3 — Gasto pago com o guardado fora das despesas do mês (02/12/2026)
- **Bug relatado pela usuária:** marcou um lançamento como "pago com dinheiro já guardado" (`fromGoalId`) e ele continuou contando como despesa do mês, inflando os gastos.
- **Causa:** o wrapper de `finTxFiltered` da v3.58.2 junta à lista os previstos de recorrência (`projected`) e fazia o `concat` **depois** dos filtros normais, sem reaplicar a exclusão de `fromGoalId` (v3.48.0) e de transferência (v3.45.0).
- **Correção:** os previstos injetados passam por `ok(t) && !t.fromGoalId && !t.transfer` antes do `concat`.
- `APP_VERSION` e `CACHE_NAME` → `3.58.3`. Commit `069ac0f` na `main`.
- **Pendente:** a usuária confirmar no app (após "Procurar atualização") que o lançamento saiu das despesas do mês. Se continuar aparecendo, conferir os outros pontos que somam despesas do mês (Visão geral, Command Center, totais do filtro em Lançamentos) e se o lançamento está mesmo com `fromGoalId` gravado.

### v3.58.2 — Previstos dos fixos também em Lançamentos (02/12/2026)
- A usuária: o previsto do fixo aparecia na Visão geral mas não em Lançamentos (`finTxFiltered` só lia `STATE.transactions`).
- Wrapper de `finTxFiltered`: soma os previstos de recorrência (`projected`) do mês atual e dos próximos 12 meses, com os mesmos filtros (tipo, natureza — "previsto" inclui eles —, forma, conta, categoria, período/busca). Período padrão (3 meses) mostra os do mês atual; "Futuros" mostra os próximos. Mesmos botões ✓/✕ da v3.58.1; ✕ redesenha a aba Lançamentos. Correção em lote continua ignorando os virtuais.

### v3.58.1 — Tirar um fixo só deste mês / lançar o fixo (02/12/2026)
- Pedido da usuária: apagar um previsto de fixo de um mês (imprevisto, não vai acontecer). Antes, previstos de recorrência (virtuais) não tinham botões.
- Em cada previsto de recorrência (`txnRow` wrapper): **✕ "Não vai acontecer neste mês"** (`projSkip`: grava a chave no lançamento de origem, `orig.skipped[]` = `'YYYY-MM'` para mensal/anual ou a data `'YYYY-MM-DD'` para semanal; wrapper `_origGetMonthTxnsV3581` filtra) e **✓ "Aconteceu"** (`projRealize`: cria lançamento realizado igual, sem recorrência, e abre o formulário para ajustar valor/data; o previsto some porque já há lançamento com o mesmo nome no mês).
- Vale para o mês atual e meses futuros (inclusive a base da Projeção, que usa o mês seguinte). Os outros meses continuam com o fixo. Desfazer o pulo: ainda sem botão (tirar a chave de `skipped` do lançamento de origem).
- Teste: tirar Academia de dezembro → some de dezembro, continua em janeiro; semanal tira só a data; ✓ no Aluguel cria o realizado e abre o formulário; sem erros JS.

### v3.58.0 — Fixos aparecem nos previstos do mês atual (02/12/2026)
- Reclamação da usuária: os gastos fixos não apareciam nos previstos do mês. Causa: `getMonthTxns` só projetava recorrências em meses **futuros**; no mês atual, fixo ainda não lançado sumia da Visão geral (e do saldo do mês do Command Center).
- Wrapper `_origGetMonthTxnsV358` (antes dos filtros de transferência/guardado): no mês atual, projeta como previsto (`projected:true`) recorrências mensais, anuais (no mês do aniversário) e semanais (cada ocorrência do dia da semana no mês) cuja origem é de mês anterior e que **ainda não foram lançadas no mês** — conferência por nome normalizado (`_ftNorm`) e tipo, **qualquer valor** (conta que veio com valor diferente não duplica); semanal confere pela data.
- Meses futuros e a Projeção não mudaram. Saldo por conta continua sem previstos.
- Teste: aluguel e salário de novembro aparecem como previstos em dezembro; internet já lançada com valor diferente não duplica; moto semanal nas 5 quartas; sem erros JS.

### v3.57.3 — Lista de compras escondida, para depois (30/11/2026)
- A usuária achou a lista complexa (gramas, embalagens, sobra, uso mensal) e disse que não usaria. Opções apresentadas: lista simples de checar / tirar do app / deixar para depois → **escolheu "Deixar para depois"**.
- O card só aparece com `settings.shopListOn = true` (hoje não aparece). Código (`SHOP_ITEMS`, `shopCompute` etc.) e dados (`STATE.shopPlan`) mantidos.
- **Lição:** o problema real dela é simples (não comprar demais e não estourar o VR); ao retomar, começar pela opção mais leve (lista de checar com quantidades de sempre tiradas das notas + total × VR) e validar o formato antes de construir.

### v3.57.2 — "Tenho em casa" em todos os itens da lista (30/11/2026)
- A usuária perguntou onde informar o que já tem em casa: na v3.57.1 itens sem uso por mês só apareciam numa frase, sem campo. Agora aparecem na seção "Ainda sem uso por mês", cada um com **tenho** (`months[ym].pantry`) e **uso por mês** (`items[k].base`) direto na lista.

### v3.57.1 — Lista de compras pelo consumo real (30/11/2026)
- A v3.57.0 calculava pela porção do plano × refeições do mês (ex.: 93 ovos em dezembro). A usuária: números irreais — no mês ela nem terminou uma cartela de 30. **Lição: o plano prescrito não é o consumo real; não usar prescrição como quantidade de compra.**
- Opções apresentadas; **escolha dela: "Notas fiscais + sobra"**.
- Novo cálculo (`shopCompute`): **uso/mês** = média dos últimos até 3 meses com histórico (`shopHistory`: consumo do mês = tinha no início + comprei − sobrou, sendo "sobrou" o "tenho" do mês seguinte); sem histórico → "uso por mês" inicial (`items[k].base`, das notas fiscais ou digitado); sem nenhum dos dois → o item fica numa linha "Falta saber quanto você usa por mês de…" (não chuta). Comprar = uso − tenho em casa → embalagens.
- Marcar ✓ comprado grava `months[ym].boughtQty[k]` (padrão = embalagens sugeridas × tamanho; editável no campo "comprei").
- "O plano prevê X" aparece só como referência em ⚙. Campos de "vezes por refeição" saíram da tela (`shopAutoCounts` só alimenta essa referência).
- Teste: base 30 ovos, tinha 8 → 1 cartela (R$ 27,90); comprou 30, sobraram 10 → uso de dezembro 28 → janeiro usa média 28; sem erros JS.
- **Próximo passo:** com as notas fiscais, preencher `base` (média mensal comprada), preço e tamanho da embalagem de cada item; incluir itens que ela compra e não estão no plano.

### v3.57.0 — Lista de compras do mês (Saúde) (30/11/2026)
- Prioridade 2 da fila. Fonte: PDF do plano da nutricionista (prescrito 19/09/2026) + o que a usuária disse que come de fato (30/11): café da manhã **só café com leite**; lanche = **crepioca + uva-passa + castanha de caju** (sem frango e sem chá); pós-treino de iogurte com mel **sempre que treina musculação**; ceia **quase sempre** = Rap10 + **2 ovos cozidos** + creme de ricota (+ alface e tomate do plano); almoço do plano nos **dias úteis em casa** (fora o presencial); **fim de semana sem almoço** (demais refeições normais); taekwondo 4×/semana (mel intratreino; whey + uva-passa pós-treino). Pão de queijo raro → fora.
- Card **🛒 Lista de compras do mês** em Saúde, abaixo do checklist alimentar (`#shop-card-host`, wrapper de `renderSubAreaPage`). Mês padrão = próximo (‹ › muda).
- Cálculo (`shopCompute`): porção do plano × vezes da refeição no mês − "tenho em casa" → nº de embalagens (arredonda para cima). Vezes no mês (`shopAutoCounts`): café/lanche/ceia = dias do mês; almoço = dias úteis − presenciais (≈ dias úteis/5); musculação e taekwondo = 4/semana. Editáveis (`shopPlan().counts`, vazio = automático). Cada item mostra de onde vem a conta.
- Itens em `SHOP_ITEMS` (porções do plano; embalagens padrão são **estimativas**: café 10 g/xícara, alface 150 g/pé etc.). Frango desfiado e chá verde do lanche do plano existem mas vêm **desligados**. Por item: ligar/desligar, embalagem, loja (Atacadista, Granel, Hipermercado, Fora do mercado — nomes genéricos no código), preço por embalagem; por mês: tenho em casa e ✓ comprado. "Copiar lista" gera texto por loja com [ ].
- Total estimado e % do crédito médio do VR/VA (`finBenefitStats`), sem os itens "fora do mercado" (whey), e quanto sobra do VR para almoço presencial, café e delivery.
- Dados: `STATE.shopPlan = [{id:'main', counts, items:{k:{on,pkg,price,store}}, months:{'YYYY-MM':{pantry, bought}}}]` (sincroniza pelo Drive). Preços começam vazios.
- **Pendente:** a usuária vai mandar as notas fiscais → preencher preços e corrigir tamanhos de embalagem. Ideias: usar a aderência do checklist (`mealLog`) para ajustar quantidades; lista quinzenal para folhas/tomate (estragam em 1 mês).

### v3.56.0 — Data da última atualização no Command Center (30/11/2026)
- Pedido da usuária: ver a data da última atualização que ela fez, para ter certeza do que já inseriu.
- Linha abaixo do cabeçalho do Command Center (`#cc-lastupd`, wrapper de `renderCommandCenter`, ancorada em `.cc-head`): "📝 Sua última atualização: hoje às HH:MM — <tipo>: <nome> · ver as últimas".
- Clique abre "Suas últimas atualizações" (`openLastChanges`, `#modal-lastchanges`): as 30 últimas criações/edições (`_lastUserChanges`: varre todas as listas do STATE, maior entre `created`/`createdAt`/`updatedAt`; marca "(editado)" quando `updatedAt` > criação + 1 min), mais o último salvamento neste aparelho (`personalOS2027_savedAt_ms`).
- Ficam de fora o que o app faz sozinho: reservas automáticas (`autoReserved`), encaixes (`workFill`) e previstos de custo de compromisso não editados. Vale para tudo que sincronizou pelo Drive (mostra o horário do aparelho onde foi feito).
- Limitação: alguns registros antigos não têm data de criação/edição e não aparecem; ajustes automáticos que mexem em `updatedAt` de tarefa (ex.: replanejamento de urgente) podem aparecer como edição.

### v3.55.1 — Previsto do compromisso respeita exclusão e edição (28/11/2026)
- Reclamação da usuária: não conseguia excluir/editar o previsto criado pelo custo do compromisso (v3.53.0) — ex.: "Trança" custou 130 no total, mas ela já tinha lançado 100 pagos + 30 previsto; o app recriava/sobrescrevia o previsto de 130.
- **Excluir** o lançamento ligado (por qualquer caminho) → o compromisso ganha `costManual = true` (detectado por `e.costTxId` sem lançamento) e o app **não recria** mais, mesmo se o custo mudar; a meta também não soma o custo desse compromisso (o dinheiro fica pelos lançamentos dela).
- **Editar** valor, data ou nome do previsto ligado → `tx.eventManual = true` (comparação com `tx._evSync`, o último valor que o app pôs): para de acompanhar o compromisso e não é apagado se o custo for zerado ou o compromisso apagado.
- Teste Playwright: criar 130 → editar para 30 fica 30 → excluir não volta → mudar custo não recria; outro compromisso continua acompanhando; sem erros JS.

### v3.55.0 — "Meu dia": Meu expediente + Planejar semana numa página só (28/11/2026)
- Pedido da usuária: gostou da dinâmica do Meu expediente (linha do tempo: o que vem antes/depois), não gostava da grade em colunas do "Organizar/Planejar semana"; quer uma página só, também nos fins de semana. Escolhas dela: nome **"Meu dia"**; visão da semana **"ambos, igual na agenda — é só clicar para ver"**.
- Menu: um item só, **☀ Meu dia** (o item "Planejar semana" foi escondido; todo `navigate('planner')` — Command Center, "O que faço agora", sinais — abre o Meu dia).
- Topo: ‹ Hoje › + **faixa da semana** (Seg–Dom) clicável — cada dia mostra 💼 se há expediente e as horas ocupadas por compromissos (o bloco do expediente não conta) ou "livre"/"dia todo"; setas mudam de semana.
- Dia com expediente: igual ao antigo Meu expediente (blocos, almoço, reuniões, tarefas do trabalho).
- Dia sem expediente (fins de semana, folgas): mesma linha do tempo com compromissos, eventos de dia inteiro (chips 📌), hábitos com horário (✓), tarefas reservadas (▶ ✎ ✓ ✕), sugestões do Planejador (▶ ✎ 📅 ✓), linha "agora", e as horas livres do dia. Em dia útil sem expediente, lembra de marcar o bloco de expediente.
- Embaixo: **Planejamento das tarefas** (semana atual) = as listas do antigo Planejador sem a grade de colunas: resumo + opções (reservar automaticamente, atenção concentrada, ritmo real, margem, horário do dia), tarefas com prazo sem horário, horários reservados, tempo real.
- Técnica: wrapper de `renderWorkday` (flag `_mdRendering` evita recursão); `renderPlanner()` roda na `#page-planner` oculta e os cards são copiados (menos header, tabs e `.plan-week`); wrapper de `renderPlanner` redesenha o Meu dia quando ele está aberto; wrapper de `navigate`.
- Não mudou: cálculo do planejador, reservas automáticas, Agenda.

### v3.54.3 — Tarefa urgente/atrasada recebe o tempo todo, primeiro (28/11/2026)
- Causa mais provável do caso dela (40 min de 3h30, sem cronômetro e sem outro bloco): um bloco da tarefa tinha sido **tirado da agenda** (provavelmente o que a v3.54.0 pôs no fim do dia) → `task.reserveOff = true` → o app parou de reservar o restante; e reservas antigas de outras tarefas ocupavam os primeiros horários. Reproduzido em teste: com `reserveOff`, a urgente ficava sem reserva nova.
- **Correção (implementa a regra que ela escolheu, "urgente primeiro"):** passo 1e do `autoReserve` — quando o conjunto de tarefas atrasadas/urgentes muda (assinatura `settings._urgReplanSig`: id, esforço, tempo exato, prazo, prioridade, dia): desfaz `reserveOff` dessas tarefas, apaga as reservas automáticas futuras não mexidas (de todas as tarefas) e deixa o passo 2 refazer. Em `planWeek`, atrasadas/urgentes vêm **primeiro** na ordem (dentro de trabalho e de pessoal; trabalho continua antes de pessoal).
- Teste Playwright: urgente/atrasada de 3h30 com `reserveOff` → antes 0 min novos; agora 3h30 a partir de 08:00 (respeitando reunião e almoço), outras tarefas depois; demais testes sem erros.

### v3.54.2 — Tarefa mostra de onde vem o tempo reservado (28/11/2026)
- Print da usuária: tarefa urgente/atrasada de 3h30 (com "tempo exato") reservada só 08:10–08:50 (40 min), com outra tarefa logo depois.
- No teste com dados limpos, o planejamento da v3.54.1 reserva os 3h30 inteiros para a urgente. Hipóteses para o caso dela (sem acesso aos dados): (1) **tempo já cronometrado** na tarefa é descontado (3h30 − 2h50 = 40 min); (2) **outro bloco dessa tarefa já existe** mais tarde (ex.: o criado pela v3.54.0 no fim do dia) e foi mexido por ela, então não foi refeito e conta como reservado.
- **Sem mudar regra de planejamento** (regra: perguntar antes), só transparência: no formulário da tarefa (`editTask` wrapper → `#task-res-info`, `_taskResInfoHTML`): tempo da tarefa (estimativa e se há ajuste pelo ritmo), já cronometrado e quanto falta, e todos os blocos futuros com data/hora (marcando "posto por você").
- A usuária confirmou: nenhum tempo cronometrado e nenhum outro bloco → resolvido na v3.54.3.

### v3.54.1 — Atrasadas e urgentes primeiro (28/11/2026)
- A v3.54.0 foi ligada por padrão **sem perguntar** e jogou uma tarefa urgente e atrasada para o fim do dia (único horário em que cabia inteira). A usuária reclamou com razão: mudanças no jeito de planejar precisam ser **perguntadas antes**.
- Opções apresentadas e **escolha dela: "Urgente primeiro, resto inteiro"**: tarefa **atrasada** (prazo < hoje) ou de **prioridade urgente** ignora o bloco inteiro e vai para o primeiro horário livre, dividindo se precisar (pedaços ≥ 30 min, como antes); as demais seguem em bloco inteiro.
- Reservas automáticas que ela não mexeu são refeitas mais uma vez (`settings._focusMigrated = 2`).
- Teste Playwright: atrasada 08:00–10:00 + 11:00–12:30, urgente 12:30–13:00 + 14:00–17:00, normal inteira 17:00–20:30; sem erros JS.
- **Regra reforçada para próximas sessões: qualquer mudança de comportamento padrão (planejamento, cálculo, layout) → perguntar à usuária com as opções ANTES de publicar.**

### v3.54.0 — Atenção concentrada e tempo exato (28/11/2026)
- A usuária prefere foco contínuo: uma tarefa de 3h30 deve ficar num bloco só, sem ser picada entre outras. Também observou que algumas tarefas levam exatamente o tempo estimado (o ritmo real não deve se aplicar a todas). Não existe regra por palavra (ex.: "análise") — o tempo vem da estimativa × ritmo.
- **Critérios do Planejador (explicados a ela):** duração = estimativa × ritmo real (`estimateCalibration`: mediana real/estimado das últimas 20 concluídas com ≥5 min cronometrados; só vale com 3+) − tempo já cronometrado; sem estimativa = 30 min; ordem = trabalho primeiro, depois pessoal; prazo interno = prazo − margem; encaixe no primeiro horário livre.
- **Atenção concentrada** (`settings.planner.focus`, padrão **ligado**; `_focusMode()`): em `planWeek`, a tarefa primeiro procura **um bloco livre que caiba inteira** (do mais cedo ao prazo interno, depois margem, etc.); só divide se não couber inteira em lugar nenhum, e então em pedaços de no mínimo 1h30 (ou o que falta). Caixa no Planejador.
- **Tempo exato:** caixa no formulário da tarefa "Vai levar exatamente esse tempo" (`task.exactEffort`) → `_taskDurH` não aplica o ritmo. Opção geral no Planejador "Ajustar minhas estimativas pelo meu ritmo real (hoje: X×)" (`settings.planner.useRhythm`, padrão ligado).
- Mudar essas opções (ou marcar tempo exato) refaz as reservas automáticas que ela não mexeu (`_replanAutoReserves`); na primeira abertura após a atualização, reservas já picadas são refeitas uma vez (`settings._focusMigrated`).
- Teste Playwright (ritmo 2×, tarefa 3,5 h, dias com reunião 10–11 e aula 13–14): sem foco → 4 pedaços; com foco → um bloco por semana planejada; com tempo exato → bloco de 3h30; sem erros JS.

### v3.53.1 — Menu Dados & Exportar enxuto (28/11/2026)
- A pedido da usuária, saíram do menu lateral "Dados & Exportar": **Sincronizar celular ↔ PC** (`openSyncModal`), **Exportar agenda (.ics)** (`exportICS`) e **Importar agenda (.ics)** (`importICS`). As funções continuam no código (só os botões saíram); ficaram Armazenamento e backup (.json) exportar/restaurar. Google Drive mantido.

### v3.53.0 — Custo do compromisso vira previsto no Financeiro (28/11/2026)
- A usuária criou compromisso com custo estimado e ele não apareceu como previsto no Financeiro.
- **`finEventCostSync()`** (roda antes de todo `saveLocal` e 3 s após abrir o app): compromisso com `estimatedCost > 0` e data de hoje em diante ganha uma **despesa prevista ligada** (`t.eventId`; desc = título, valor = custo, data = dia do compromisso, categoria por `guessCategory`, `goalId` do compromisso). Enquanto `previsto`, acompanha mudanças do compromisso; custo zerado ou compromisso apagado → o previsto sai; confirmado (realizado) → fica. Recorrente: só a data de início (limitação).
- `goalFinancials` (wrapper): custo de compromisso que já virou lançamento não é somado de novo em `eventsCost`.
- Toast "💸 Custo do compromisso lançado como previsto no Financeiro".
- A usuária cogitou **tirar a conexão com o Google Drive** para simplificar o código; após saber das consequências (sincronização celular↔PC e anexos novos guardados no Drive), **decidiu manter o Drive como está** (28/11/2026).
- Teste Playwright: criar (300, 15/12, meta) → previsto; editar (350, 16/12) → previsto acompanha; meta soma 1×; zerar custo → sai; apagar compromisso → sai; testes anteriores sem erros.

### v3.52.1 — Aviso "Liberei N encaixe(s)" repetido (28/11/2026)
- A usuária recebia o toast "💼 Liberei 1 encaixe(s) pessoal(is) do expediente para as tarefas do trabalho" o tempo todo.
- Causa provável (passo 1c do `autoReserve`, roda a cada 60 s): havendo tarefa do trabalho sem espaço ou atrasada, os encaixes pessoais (`workFill`) eram apagados; logo depois o passo 2 recriava o encaixe no mesmo horário e, na rodada seguinte, apagava de novo. Não consegui reproduzir com dados de teste — correção feita pelo mecanismo.
- **Correções:** (1) só libera se, simulando sem os encaixes, o número de tarefas do trabalho sem espaço/atrasadas diminuir (`workIssue`); senão restaura e não avisa; (2) depois de liberar, não cria encaixe pessoal no expediente por 24 h (`settings._fillFreedAt`); (3) o aviso aparece no máximo 1× a cada 6 h (`settings._fillToastAt`).
- Testes de Inbox, dia inteiro, Projeção e páginas da Agenda/Planejador/expediente sem erros.

### v3.52.0 — Inbox abre o formulário completo direto (28/11/2026)
- A usuária testou a v3.50 e ainda caía no formulário da Inbox (tipo/dimensão/subárea) antes do formulário de verdade; pediu que classificar como tarefa/compromisso/despesa/receita já mostrasse o formulário completo de cada um.
- **Botões em cada item da Inbox** (wrapper de `renderInbox`): ☐ Tarefa · 📅 Compromisso · − Despesa · + Receita · ◎ Meta · ⋯ Outros (abre o formulário antigo da Inbox, para nota/ideia/contato/conteúdo/compra).
- **`inboxOpenAs(id, type)`**: marca o tipo, chama `inboxConvert` (formulário completo + conversão pendente) e preenche com o leitor de capturas (`parseCapture`, limpo por `tidy`): compromisso → data, hora (+1h de fim), local; com data e sem hora → **dia inteiro**; tarefa → prazo; despesa/receita → valor (inclusive número solto, ex. "Uber 23,50"), descrição sem o valor e categoria (`guessCategory`).
- **Formulário da Inbox:** trocar o tipo para Tarefa/Compromisso/Despesa/Receita/Meta (listener de `change` em `#inbox-process-type`) fecha esse formulário e abre o completo, levando texto, prazo e dimensão já editados.
- Item sai da Inbox ao salvar (`_inboxPendingConv`); cancelar deixa o item lá (classificado).
- Teste Playwright: "Dentista sexta às 15h na Clínica Sorriso" → compromisso 04/12 15:00; "Exame de faixa dia 15/12" (pela troca de tipo) → dia inteiro 15/12; "Uber 23,50" → despesa 23,50 Transporte; "Comprar kimono até sexta" → tarefa com prazo 04/12; sem erros JS.

### v3.51.0 — Compromisso de dia inteiro (28/11/2026)
- Pedido da usuária: marcar compromisso como "dia inteiro" quando sabe o dia mas não o horário.
- **Dado:** `event.allDay = true` com `start`/`end` **só a data** (`YYYY-MM-DD`, sem "T"); `formatTime` devolve vazio e o código antigo trata "sem horário" como dia todo.
- **Formulário:** caixa "Dia inteiro" (`#event-allday`, `_evAllDaySync` esconde hora/minuto e deslocamento); wrappers em `openEventModal`/`quickAddEventDay` (desmarca), `editEvent` (marca se `allDay`), `saveEvent` (converte o evento salvo para só-data e zera deslocamento/expediente; desmarcar volta a ter horário).
- **Criação rápida da Agenda:** "dia inteiro" no popover (`#gc-qc-allday`), também levado para "Mais opções".
- **Onde aparece:** `gcIsMultiDay` (wrapper) inclui `allDay`/só-data → faixa "dia todo" na semana/dia, barra no mês, "Dia todo" na lista; popover mostra "<data> · dia inteiro"; Command Center mostra "dia todo" (corrigido o filtro que escondia evento de hoje sem horário); listas antigas mostram "Dia inteiro". Recorrência de evento de dia inteiro continua sem horário (`getEventsForDate`).
- **Não ocupa tempo:** `busyIntervals` (wrapper) ignora `allDay` → Planejador, reserva automática, expediente e "O que faço agora" não bloqueiam o dia; "Próximo compromisso" ignora `allDay`; marcação automática de expediente já ignorava só-data.
- Observação para testes: a página do Command Center é `navigate('dashboard')`.
- Teste Playwright: formulário e popover criam só-data; faixa "dia todo" sim, grade de horas não; busyIntervals vazio; editar mantém a caixa marcada; recorrência semanal mantém só-data; Command Center "dia todo · Viagem"; páginas dashboard/planner/workday/agenda (semana e mês) sem erros.

### v3.50.0 — Inbox com formulário completo + meta na criação rápida (28/11/2026)
- Pedidos da usuária: (1) ligar compromisso a uma meta ao criar; (2) ela quase não usa a Inbox porque ela não dá todas as opções de tarefa, despesa ou compromisso.
- O formulário completo de compromisso **já tinha** "Meta relacionada" (`#event-goal`); faltava na **criação rápida da Agenda** (popover `gcOpenQuickCreate`). Agora o popover tem 🎯 meta (metas + metas financeiras via `populateGoalRefSelect`), gravada em `goalId` da tarefa ou do compromisso (`gcQuickSave`) e levada para "Mais opções" (`gcQuickMore`).
- **Inbox/captura rápida:** novos tipos **Despesa** e **Receita** (`#inbox-process-type` e `#qa-type`; rótulos/badges em `typeLabels`, `typeBadgeClass`, `_TYPE_LABEL`). `inboxConvert` (wrapper): **Tarefa** agora abre o formulário completo (`openTaskModal` com título/prazo/dimensão) em vez de criar direto — exceto em "Mover todos" (quiet) e quando já existe tarefa parecida; **Despesa/Receita** abrem `openTransactionModal` com descrição, data e valor lido do texto (`_inboxParseMoney`: "R$ 45,90", "45 reais"). Conversão pendente (`_inboxPendingConv` kinds `task`/`txn` + `_wrapConvSave` em `saveTask`/`saveTransaction`) tira o item da Inbox ao salvar; abrir esses formulários por outro caminho cancela.
- **Captura rápida (+ Novo):** com tipo Tarefa/Compromisso/Despesa/Receita/Meta, salva na Inbox e já abre o formulário completo (`saveQuickAdd` wrapper); cancelar deixa o item na Inbox.
- Teste Playwright: captura "Farmácia R$ 45,90" como Despesa → formulário com desc "Farmácia" e 45,9 → salva e sai da Inbox; item da Inbox → Tarefa abre formulário, salva com meta e sai; popover da Agenda grava meta no compromisso; testes anteriores sem erros.

### v3.49.0 — Rendimento da meta calculado pelas caixinhas (27/11/2026)
- Pergunta da usuária: a meta Reserva de emergência usava 11,26% a.a. digitado, mas o dinheiro está em duas caixinhas (100% e 115% do CDI, e a de 115% só rende assim até R$ 5.000 — o excedente rende 100%).
- **Reserva ganha "até R$" (`capAmount`)** no perfil: `_fReserveEffPct(r)` = % efetivo da reserva (% especial até o teto, 100% no excedente). A Projeção passa a usar esse % efetivo (`_fNetMonthlyRate(_fReserveEffPct(r))`).
- **Meta ligada a reservas** (`reserveIds`): `finGoalsSyncFromReserves` (wrapper) calcula `annualRate` = CDI × % efetivo ponderado pelos saldos × (1 − IR) — mesma régua do 11,26% (`_fReservesNetAnnual`) — e marca `rateAuto`/`rateEffPct`. Campo de rendimento fica travado no formulário dessa meta; card da aba Metas mostra "Rendimento calculado pelas caixinhas ligadas: X% do CDI → Y% a.a. líquido". Desligar as reservas libera o campo.
- Com os números de 27/11 (caixinha 100% + Turbo 115% até 5.000): 102,39% do CDI → **11,53% a.a. líquido** (sem o teto seriam 11,59%). O % efetivo cai devagar conforme o saldo cresce acima do teto.
- Teste Playwright: valores acima, campo travado, salvar a meta mantém o cálculo; testes anteriores sem erros.

### v3.48.0 — Gasto pago com dinheiro já guardado (27/11/2026)
- Contexto: a usuária já tem dinheiro separado na conta do dia a dia para gastos específicos (exame de faixa, Ano Novo). A Projeção descontava esses previstos do salário do mês. Decisão dela (opção B): cada dinheiro separado vira uma **meta financeira "envelope"** (guardado = valor separado, aporte 0) e o gasto é marcado como pago com esse dinheiro.
- **Campo no lançamento:** "Pago com dinheiro já guardado?" (`#txn-fromgoal` → `t.fromGoalId` = id da meta financeira; só despesas). Preenchido nos wrappers de `openTransactionModal`/`editTransaction`.
- **Não é gasto do mês:** wrapper de `getMonthTxns` filtra `fromGoalId` (fora de Receitas/Despesas da Visão geral e da Projeção); fora também de `finVariableAvg`, dos alertas do mês e da lista de previstos avulsos. Continua no Saldo por conta (o dinheiro sai da conta de verdade) e na lista de Lançamentos com chip "💰 do guardado: <meta>". (A v3.58.2 reintroduziu esses lançamentos pelos previstos injetados em Lançamentos — corrigido na v3.58.3.)
- **Baixa automática no guardado:** `finGoalReconcileSpends()` roda antes de todo `saveLocal` (wrapper). Lançamento realizado com `fromGoalId` → subtrai o valor de `finGoal.current` uma vez; registro em `finPlan.goalSpends {txnId: {goalId, amount}}`. Se o lançamento for apagado, voltar a previsto, mudar de valor ou de meta → desfaz/reaplica a diferença.
- Riscos: dois aparelhos aplicando a baixa antes de sincronizar podem descontar duas vezes (registro e meta sincronizam separados); meta acompanhada por reservas (`reserveIds`) tem o `current` sobrescrito pelo saldo da reserva — para envelope, não ligar a reservas.
- Teste Playwright: previsto de 3.000 some dos fixos de dez/26 ao ligar; guardado 3.052 → 52 ao realizar; salvar de novo não desconta 2×; valor corrigido para 2.900 → 152; lançamento apagado → volta a 3.052; sem erros JS.

### v3.47.1 — Prazo das metas volta a contar o aporte do mês atual (27/11/2026)
- Regressão da v3.47.0: ao trocar `ceil(dias/30)` por meses de calendário, a conta passou a ignorar o aporte do mês atual (1 aporte a menos) — metas que a usuária não mexeu passaram de "suficiente" para "não atinge no prazo". Ela percebeu e reclamou.
- Regra final: **nº de aportes = do mês atual até o mês do prazo, inclusive** (`finGoalProjection.n`); "chega em" = mês atual + (aporte nº − 1) (`_fHitText`). Volta aos mesmos valores de antes e segue igual em todas as telas.
- **Lição: mudança em regra de cálculo que altera números que a usuária já viu precisa ser avisada antes, com o antes/depois.**

### v3.47.0 — Livre para gastar = sobra − aportes das metas (27/11/2026)
- Pedido da usuária: o que ela separa todo mês para as metas não pode aparecer como sobra; o quanto pode gastar é a sobra menos os aportes.
- **Topo da Projeção:** Entra · Sai · **Guardar nas metas** (`finGoalAportes()`: soma de `monthlyContribution` das metas financeiras ainda não atingidas) · **Livre para gastar** (= sobra do mês típico − aportes; vermelho se negativo). Frase da reserva passa a considerar só os aportes ("o que sobrar do livre e você não gastar entra a mais"); aviso quando aportes > sobra.
- **"De onde vêm esses números"** termina em SOBRA → GUARDAR NAS METAS (cada aporte com ✎) → LIVRE PARA GASTAR. **Mês a mês**: colunas Entra, Sai, Metas, Livre.
- **Quando cada meta chega** (`_fGoalEta`): pelo aporte mensal e rendimento da própria meta (antes: sobra inteira distribuída por prazo). Sem aporte → "sem aporte mensal definido, não chega". Mesmo texto na Projeção, na aba Metas financeiras e no card da meta (página Metas).
- **Prazo em meses de calendário** em `finGoalProjection` (ajustado na v3.47.1 para incluir o mês atual) e no "Poupar/mês" da aba Metas — antes `ceil(dias/30)` dava 1 mês a mais e valores diferentes entre telas.
- Aviso de "meta de poupança" do perfil só aparece se não houver aportes definidos nas metas (os aportes passam a ser a referência).
- Teste Playwright: 3 metas (2 com aporte, 1 sem) → Guardar 1.100, Livre = sobra − 1.100; R$/mês necessário idêntico na Projeção e na aba Metas (714,29 / 813,07 / 344,74); sem erros JS.

### v3.46.0 — Meta financeira como parte de uma meta (27/11/2026)
- Pedido da usuária: criou uma meta financeira que pertence a uma meta já existente e não quer duas metas separadas — quer a parte financeira dentro da meta.
- **`finGoal.goalId`**: campo "Faz parte de qual meta?" no formulário da meta financeira (`#fgoal-goal`, preenchido por `_fgoalFillGoalSelect` nos wrappers de `openFinGoalModal`/`editFinGoal`; gravado em `saveFinGoal`).
- **Página Metas (`renderGoals`)**: meta financeira ligada a uma meta existente não aparece mais como card próprio "Financeira"; o card da meta ganha **"💰 Dinheiro desta meta"** (`_goalMoneyBlock`, via wrapper de `goalFinancialsHTML`): guardado/alvo com barra, R$/mês para o prazo (`finGoalProjection`), "Pela sua Projeção: chega em…" (`finGoalsStatus`) e "Editar valores". O bloco antigo "Investimento na meta" (custo estimado × gastos com `goalId`) só aparece junto se houver gastos, tarefas ou compromissos com custo de verdade (evita dois blocos de dinheiro).
- Meta com "tem custo" e sem parte financeira: botão **"💰 Guardar dinheiro para esta meta"** → `openFinGoalModal(goalId)` abre já com nome, valor (custo estimado), dimensão e a ligação.
- **Aba Metas financeiras**: "🔗 Parte da meta X" abaixo do nome.
- **`refreshCurrentView` (wrapper)**: salvar algo com o Financeiro aberto na subárea mantém a aba atual (antes voltava para a Visão geral e às vezes não redesenhava).
- Excluir a meta principal desfaz a ligação sozinho (a meta financeira volta a aparecer como card próprio).
- Teste Playwright: ligar pelo formulário → 1 card só em Metas com o bloco de dinheiro; aba Metas financeiras mostra a ligação; botão em meta com custo sem parte financeira; sem erros JS.

### v3.45.2 — Perfil financeiro mais limpo (27/11/2026)
- A usuária perguntou para que serviam "Meta de poupança mensal" (vazio) e "Corte no cenário cortes".
- Campo **"Corte no cenário cortes" removido** do perfil: era sobra da tela da v3.41 (o cenário saiu da tela na v3.44.0); `cutPct` continua no dado, sem uso visível.
- "Meta de poupança mensal" renomeado para **"Quanto quero guardar por mês (opcional)"**. Uso: cor da Sobra (verde se ≥ meta, âmbar se abaixo) e aviso "faltam R$ X". Vazio = nada disso aparece.

### v3.45.1 — Busca, previsto avulso e Saldo por conta de volta (27/11/2026)
- A usuária viu R$ 3.000 de "exame de faixa" nos fixos da Projeção e não achou na busca de Lançamentos. Causa: era um **previsto avulso futuro**; a busca respeitava o período padrão (últimos 3 meses) e não mostrava futuros; e o mês típico contava previsto avulso como "fixo".
- **Busca** (`finTxFiltered`): com texto digitado, ignora o período e procura em tudo (aviso na tela).
- **Mês típico** (`finProjection`/calc base): previsto avulso (status previsto, sem recorrência, não parcela) não entra; ele só entra no mês dele (tabela Mês a mês). Nova seção "PREVISTOS AVULSOS" em "De onde vêm esses números" (próximos 12 meses, com ✎). Fixos mostram tipo e data de origem.
- **"Saldo por conta / banco" restaurado a pedido da usuária** (título, bloco "Sem conta" e texto como antes) — a remoção da v3.45.0 foi desfeita. Única mudança mantida: soma só lançamentos **realizados** (sem previstos e sem transferências); era o previsto de R$ 3.000 que puxava o "Sem conta" para muito negativo. **Lição: não remover elementos da interface que a usuária usa sem perguntar.**

### v3.45.0 — Visão geral conferível e detector de contagem dupla (27/11/2026)
- A usuária mandou print da Visão geral de nov/26 (despesas realizadas altas e "Sem conta" com saldo muito negativo) dizendo que não batia.
- Diagnóstico: "Saldo por conta" somava entradas − saídas de todo o histórico por conta, sem saldo inicial — "Sem conta" virava um número sem significado; despesas podem estar infladas por pagamento de fatura lançado junto com as compras do cartão (contagem dupla) e por aplicações na caixinha lançadas como despesa; o "VR negativo" do mês acontece enquanto o crédito do Swile do mês não é lançado.
- **Receitas/Despesas clicáveis** na Visão geral → `finTxGoto({period: mês, type})` abre Lançamentos filtrado ("· ver lista ›").
- ~~"Movimento por conta"~~ (desfeito na v3.45.1 — o card voltou a ser "Saldo por conta / banco" com "Sem conta").
- **Transferência** (`t.transfer`): não entra em receitas, despesas, média de variáveis nem Projeção (wrapper de `getMonthTxns` filtra; `finVariableAvg` exclui). Botão ⇄ em cada lançamento e chip "⇄ transferência".
- **Card "🔎 Pode estar sendo contado errado"** no topo de Lançamentos (`finTxIssues`): duplicados (mesmo dia, tipo, nome normalizado e valor → "Excluir a cópia"); pagamento de fatura como despesa fora do crédito (`FIN_RE_FATURA`); dinheiro guardado/movido entre contas (`FIN_RE_TRANSF`: caixinha, aplicação, resgate, transferência, poupança, RDB/CDB, tesouro… ou categoria Investimento) → "É transferência" individual ou em lote.
- Teste Playwright: despesas do mês caem de 2.300 para 350 após excluir duplicado e marcar fatura e aplicação como transferência; clique em Despesas abre a lista filtrada; sem erros JS.

### v3.44.0 — Projeção simplificada, números de uma fonte só (27/11/2026)
- Reclamação da usuária (perdeu a confiança): (1) Projeção pedia R$ 1.059/mês para a meta e a aba Metas dizia R$ 964,41; (2) "fixos" de R$ 3.932,50 em dezembro sem nada lançado na Visão geral; (3) sobra mudando de negativa para positiva e aviso "R$ 813 abaixo da meta" parecendo invertido; (4) tela com informação demais; (5) pediu para tirar a aba Recorrências.
- Causas: (1) dois cálculos diferentes — a Projeção usava CDI líquido de IR e somava todas as metas; a aba Metas usa o rendimento cadastrado na própria meta; (2) a Projeção calculava fixos por conta própria (semanais ×52/12, anuais, todo modelo mensal), diferente da Visão geral (`getMonthTxns`, só mensais); (3) o botão "Usar R$ X como meta de poupança" trocava a meta silenciosamente, e a Visão geral (mês realizado) e a Projeção (mês típico) medem coisas diferentes.
- **Regra nova — uma fonte só:** fixos e receitas fixas do mês típico = exatamente os lançamentos que `getMonthTxns` mostra para o **mês seguinte** (`finMonthItems`). `getMonthTxns` ganhou wrapper que projeta também **semanais** (cada ocorrência do dia da semana) e **anuais** (no mês do aniversário) em meses futuros — Visão geral e Projeção mostram o mesmo. `finProjection` reescrita em cima disso (`base` = mês típico, sem eventos avulsos; 12 meses com eventos).
- **Metas — um cálculo só:** `finGoalsStatus` usa `finGoalProjection(g)` (o mesmo da aba Metas: `pmtNeeded`, `n`, `annualRate` da meta); a simulação de quando chega (`_fSimGoalsOwnRate`) usa o rendimento de cada meta e a sobra do mês típico. Botão de trocar a meta de poupança removido (meta de poupança só no perfil). Texto antigo da aba Metas "No ritmo atual…" virou "Com o aporte cadastrado nesta meta (R$ X/mês)…" para não contradizer a Projeção. Aviso de meta de poupança reescrito: "Sua meta de poupança é R$ X/mês, mas no mês típico sobram R$ Y — faltam R$ Z".
- **Tela enxuta (renderFinProjection reescrita):** 3 números (Entra, Sai, Sobra) + frase "sua reserva vai de X hoje para Y em <mês>"; no máximo 3 avisos; "🎯 Suas metas" (falta, R$/mês para o prazo, quando chega com a sobra). Recolhidos (`<details>`, mantêm aberto/fechado ao redesenhar): "🧾 De onde vêm esses números" (Entra: salário do perfil + receitas fixas + renda extra; Fixos item a item agrupados por origem com tipo, ✎ e ✕ = deixar de ser fixo; Variáveis por categoria com campo de estimativa; Sobra), "📈 Mês a mês" (Entra/Sai/Sobra/Reserva), "💳 Cartões" (com total das faturas abertas no título), "🍽 VR/VA", "⚙ Perfil e reservas" (os três últimos reaproveitam os blocos da v3.41 renderizados num rascunho). Cenários "meta" e "cortes" saíram da tela (cálculo mantido em `rows`).
- **Aba Metas financeiras:** sem o resumo duplicado; cada meta ganhou uma linha "📈 Pela sua Projeção (sobra de R$ X/mês): chega em …" e as caixas "Valor guardado acompanha o saldo de: [reservas]".
- **Aba Recorrências removida** (as duas barras de abas); filtro "↻ Só fixos" em Lançamentos substitui. Atalho "Ver todas" das metas na Visão geral → índice [3].
- Teste Playwright: Visão geral de dez/26 = fixos da Projeção (mensal + semanal ×5); valor da meta igual nas duas abas; seções recolhidas com conteúdo; editar campo mantém a seção aberta; sem erros JS.

### v3.43.0 — Metas financeiras ligadas à Projeção (27/11/2026)
- Pedido da usuária: a Projeção não conversava com as Metas financeiras.
- **Projeção → "🎯 Metas financeiras na projeção"** (`finGoalsPlanHTML`, inserido antes da tabela de 12 meses): para cada `finGoal` com alvo, ordenadas por prazo — aporte mensal necessário para cumprir o prazo com rendimento (`_fNeedPerMonth`, fórmula de PMT com a taxa líquida da projeção); mês em que é atingida **no ritmo atual** (sobra do mês típico) e **poupando a meta de poupança** (`_fSimGoals`: 36 meses, a sobra vai primeiro para a meta de prazo mais próximo e passa para a seguinte quando atingida), marcando "dentro do prazo" ou "N meses depois do prazo"; soma do necessário × sobra, com botão "Usar R$ X como meta de poupança" (atualiza `finPlan.savingsTarget`).
- **Meta acompanhada pelas reservas:** `finGoal.reserveIds[]` (caixas de seleção com as reservas do perfil). `finGoalsSyncFromReserves()` mantém `goal.current` = soma dos saldos ligados (roda ao abrir Projeção e Metas financeiras); com reserva ligada, o valor guardado não precisa mais ser digitado.
- **Aba Metas financeiras:** card "📈 Pela sua projeção" no topo com o mesmo resumo (versão compacta).
- `_finRerender` agora redesenha a aba atual quando não é a Projeção (botão de meta de poupança funciona também na aba Metas).
- Teste Playwright: 2 metas (uma ligada às 2 reservas), aporte necessário, meses de chegada nos dois cenários, valor da meta seguindo a mudança de saldo da reserva, resumo na aba Metas; sem erros JS.

### v3.42.0 — Conferência de lançamentos e de fatura (27/11/2026)
- Pedido da usuária: difícil validar fixos × variáveis olhando lançamento por lançamento, sem filtro; e o valor da fatura no app não batia com o do cartão.
- **Lançamentos (override de `renderFinTransactions`):** filtros em `finTxF` — busca (texto normalizado, ignora "1/3"), período (últimos 3 meses [padrão], este mês, mês passado, futuros, tudo, mês específico), tipo, natureza (`_ftKind`: fixo/avulso/parcelado/previsto), forma de pagamento (inclui "sem forma"), conta/cartão (inclui "(sem conta)"), categoria; total de despesas/receitas do filtro e por mês; "Limpar filtros". `finTxGoto(filtros)` abre a aba já filtrada (usado pelos atalhos).
- **Correção em lote** (`finTxBulk`): aplica conta/cartão, forma de pagamento ou categoria a todos os lançamentos filtrados (com confirmação).
- **Conferência rápida** (`finTxSuggestions`): (1) "parece fixo" = mesma descrição normalizada em 2+ meses, ~1 vez por mês, valores a ±15% → "Sim, é fixo" (`finTxConfirmFixed`: o mais recente vira `recurrence:'monthly'`, os antigos ganham `fixedHist:true` — contam como fixo, saem da média de variáveis e não geram projeção duplicada) ou "Não" (`settings.finIgnoreFixed`, chave `tipo|descrição`); (2) compras no crédito sem cartão no campo Conta; (3) despesas sem forma de pagamento — cada uma com botão "Ver e corrigir".
- **Botão ↻ em cada lançamento** (wrapper de `txnRow`): liga/desliga "fixo" (`finTxToggleFixed`); chip "↻ Fixo (histórico)" para `fixedHist`.
- **Fatura** (`cardStatus` reescrito + `_fCardItems`): agora inclui a ocorrência do ciclo de **recorrências mensais no crédito** ainda não lançadas (marcadas "↻ fixo previsto"); expõe `openItems`/`closedItems`. Na Projeção, cada cartão tem "🔍 Conferir com o app do banco" (`finCardReconHTML`): lista o que compõe a fatura aberta (e a fechada a pagar) com ✎, campo "Valor da fatura aberta no app do banco" (`card.bankOpen`) e a diferença explicada (faltando × sobrando) com atalho para as compras no crédito.
- Possíveis causas de diferença explicadas à usuária: compras não lançadas; crédito sem nome do cartão (cai no principal); lançamento sem forma "Crédito"; corte do dia do fechamento; fixos no crédito que antes não entravam (corrigido).
- Teste Playwright: sugestão de fixo (3 meses de assinatura) → 1 mensal + 2 histórico; filtro crédito sem conta → correção em lote; filtro "só fixos"; fatura com recorrência prevista e diferença para o valor do banco calculada certa; sem erros JS.

### v3.41.1 — Crédito do VR/VA acompanha os lançamentos (27/11/2026)
- Pedido da usuária: o crédito médio do VR/VA parecia fixo (ela tinha digitado o valor médio) e deveria se ajustar com o tempo.
- `finBenefitStats`: a **média dos créditos lançados** nos últimos 3 meses completos (receitas com forma de pagamento Benefícios) **sempre vence**; o valor digitado (`finPlan.benefitMonthly`, rótulo "Valor inicial (só até haver créditos lançados)") só é usado enquanto não há nenhum crédito lançado. Card mostra a origem do número, quantos meses entram na média e o **último crédito** (valor e data).
- Testado: com 928 digitado e sem lançamentos → 928 (valor inicial); após lançar 945/945/855 → 915 (média), sem erros JS.
- As **estimativas manuais de gastos variáveis** continuam com prioridade sobre a média (decisão explícita da usuária por categoria); apagar volta para a média.

### v3.41.0 — Projeção financeira, Fase 1 (27/11/2026)
Nova aba **Projeção** no Financeiro (entre Visão geral e Lançamentos), tudo calculado no aparelho.
- **Dados:** `STATE.finPlan = [{id:'main', netSalary, payDay, benefitMonthly, savingsTarget, cdi (padrão 13,65), irPct (padrão 17,5), cutPct (padrão 15), extraMode ('none'|'avg'), cards[{id,name,limit,closeDay,dueDay,primary}], reserves[{id,name,balance,cdiPct}], events[{id,label,month 'YYYY-MM',amount,type 'income'|'expense'}], varManual{categoria: valor}}]`. Começa vazio (sem dado pessoal no código); sincroniza pelo Drive por ser lista com id. `finPlan()` cria/garante o objeto.
- **Gasto variável** (`finVariableAvg`): média por categoria dos **últimos 3 meses completos** que têm lançamentos, só despesas realizadas, sem VR/VA, sem recorrências, sem parcelas e sem a categoria Investimento. **Decisão:** média mensal em vez de semanal porque a usuária faz mercado uma vez por mês (semana distorceria). Estimativa manual por categoria (`varManual`) substitui a média; apagar volta à média.
- **Fixos de cada mês futuro** (`finFixedForMonth`): recorrências (mensal; semanal ×52/12; anual só no mês), deduplicadas por descrição+tipo de recorrência, + parcelas e previstos já lançados naquele mês. Entradas igual; se `netSalary` > 0, recorrências da categoria Salário são ignoradas (não conta duas vezes).
- **Renda extra** (`finExtraAvg`): categoria "Freelance / Extra", média de 6 meses; só entra se `extraMode = 'avg'` (padrão conservador = não contar).
- **Projeção 12 meses** (`finProjection`): a partir do próximo mês; entradas − fixos − variáveis = sobra; reserva cresce com rendimento líquido ponderado das reservas (CDI^(1/12) × %CDI × (1 − IR)). 3 cenários: **ritmo atual** (aporta a sobra), **meta** (aporta exatamente `savingsTarget` + eventos), **cortes** (variáveis × (1 − cutPct)). Eventos avulsos (13º, férias…) entram no mês marcado (★ na tabela).
- **Indicadores:** entradas/mês, custo de vida/mês (fixos + variáveis do mês típico), sobra e % da renda, reserva hoje e meses cobertos, rendimento líquido mensal.
- **Cartões** (`cardCycle`, `cardStatus`): fatura aberta (de último fechamento até o próximo; compra no dia do fechamento já vai para a próxima), fatura fechada a pagar, vencimentos, % do limite em uso, "compras de hoje entram na fatura que vence em…". Compra com `method === 'credito'` vai para o cartão cujo nome aparece no campo Conta; sem nome → cartão principal.
- **VR/VA** (`finBenefitStats`): fora do saldo e da projeção; mostra crédito médio (ver v3.41.1), gasto médio no benefício e **alimentação paga com dinheiro** (categoria Alimentação fora do VR/VA).
- **Alertas** (`finAlerts`): poucos meses de dados, salário não informado, sobra abaixo da meta, custo maior que entrada, categoria do mês atual >110% da média, cartão ≥70%/≥90% do limite, alimentação saindo do dinheiro, reserva < 6 meses de custo.
- **Edição:** `finPlanField`, `finPlanRowAdd/Del/Set`, `finPlanVarSet/VarAdd`; cada alteração salva e redesenha só a aba (`_finRerender`). `renderFinancial` foi envolvido para tratar `finView === 'projection'`. Atalhos "Ver todas/Ver todos" da Visão geral tiveram o índice das abas ajustado ([4] metas, [2] lançamentos).
- Teste Playwright com dados simulados (3 meses de gastos, VR, renda extra, recorrência, 3 cartões, 2 reservas, 13º): números conferidos à mão, fatura do cartão principal correta, edição mantém a aba, sem erros JS.

### v3.40.1 — Alimentação incorporada a Saúde (27/11/2026)
Pedido da usuária: Alimentação deixa de existir como subárea; o conteúdo vai **para dentro de Saúde** (não é drill-down) e tudo que era ligado a Alimentação passa a ser de Saúde.
- **Correção dos botões do plano alimentar:** `onclick` com `JSON.stringify` quebrava o atributo — Segui/Adaptei/Pulei não respondiam. Trocado por aspas simples; `mealToggle` redesenha o `#meal-card-host` com `innerHTML`.
- **Saúde mostra, nesta ordem:** card do ciclo (`#cycle-card-host`), checklist do plano alimentar (`#meal-card-host`), demais cards da subárea e **Composição corporal** (`bodyCompCardHTML`).
- **Migração `migrateAlimToSaude()`:** acha as subáreas pelo nome (`/^alimenta/i` e `/^saúde/i`), move todo item de qualquer lista do STATE com `sub` = Alimentação para Saúde (medições corporais, hábitos, tarefas, metas, notas, compromissos, histórico…), ajusta `dim` se for o caso e remove a subárea. Se não houver Saúde, renomeia Alimentação para Saúde. Roda no `load()` e depois de cada pull do Drive (outro aparelho podia trazer a subárea de volta).
- `_saudeSubId()` devolve o id da subárea Saúde (padrão `bem-saude`); usado no patch `renderSubAreaPage` e na condição do card de composição corporal.
- A categoria **financeira** "Alimentação" (mercado, restaurante) continua — é categoria de gasto, não subárea.
- Teste Playwright com dados simulados (subárea Alimentação + medição, hábito, tarefa, meta, nota): após recarregar, tudo em Saúde, Alimentação fora do menu, sem erros JS.

### v3.40.0 — Ciclo menstrual, checklist alimentar, Caderneta e Pipeline (27/11/2026)
Quatro correções/módulos entregues juntos:

**A. Caderneta de Performance — critério corrigido**
- Antigo: só sugeria para tarefas das dimensões profissional/propósito com prioridade alta/urgente.
- Novo (em `toggleTask`): sugere quando `esforço ≥ 1h OU prioridade === 'urgent'/'high' OU tarefa tem goalId`.

**B. Pipeline de Candidaturas — detecção automática**
- Novo (em `toggleTask`, 800 ms após Caderneta): regex `/inscri[cç][aã]o|candidatura|processo\s*seletiv|trainee|sele[cç][aã]o|vaga|monitoria|fellowship|estágio|estagio/i` no título da tarefa.
- Função `suggestPipelineEntry(task)`: toast com botão "Adicionar" que abre `openApplicationModal` pré-preenchido (empresa extraída por regex, programa = título, stage = 'inscrita').
- Flag `task._pipelineSuggested` evita toast duplo.

**C. Módulo Ciclo Menstrual**
- `STATE.cycleLog[]` — cada entrada: `{id, date (YYYY-MM-DD), duration, cycleLen, notes, _mt}`.
- Constante `CYCLE_PHASES` — 4 fases com `days[]`, `emoji`, `color`, `tip`, `energy`.
- Funções: `cycleGetPhase(dayOfCycle)`, `cycleGetCurrent()` → `{dayOfCycle, cycleLen, phase, lastStart, logs}`, `cycleCardHTML()`, `openCycleModal()`, `saveCycleEntry()`, `deleteCycleEntry()`.
- **UI:** card em Saúde (via patch `renderSubAreaPage`); barra de fases colorida; dias restantes; dica da fase; histórico de ciclos.
- **Modal:** `#modal-cycle` — data de início, duração do sangramento, duração do ciclo, notas.
- **Command Center:** badge `#cycle-cc-badge` abaixo do `section-header` com emoji + fase + dia + dica (via patch `renderCommandCenter`).
- **O que faço agora:** linha discreta com fase + dica (via patch `whatNowHTML`).
- Nenhum dado de saúde vai para serviços externos.

**D. Checklist do Plano Nutricional (hoje dentro de Saúde)**
- `STATE.mealLog[]` — cada entrada: `{date, meals: {mealId: 'segui'|'adaptei'|'pulei', mealId_note: string}, _mt}`.
- Constante `MEAL_PLAN` — 7 refeições com `{id, label, time, kcal}`:
  - `cafe` ☕ 08:00 290 kcal
  - `almoco` 🍽 11:30 407 kcal
  - `pos1` 🥤 13:30 193 kcal
  - `lanche` 🫓 16:30 420 kcal
  - `intra` ⚡ 20:00 48 kcal
  - `pos2` 💪 21:00 185 kcal
  - `ceia` 🌙 21:30 284 kcal
- Meta: `MEAL_KCAL_TARGET = 1600 kcal/dia`. Aderência: Segui = 100%, Adaptei = 80%, Pulei = 0%.
- Funções: `mealGetLog(date)`, `mealSaveLog(date, meals)`, `mealKcalEstimate(meals)`, `mealChecklistCardHTML(date)`, `mealToggle(date, mealId, val)` (tocar de novo desmarca), `mealSetNote(date, mealId, val)`.
- **UI:** barra de kcal colorida; botões Segui/Adaptei/Pulei por refeição; campo de nota quando "Adaptei".
- **Notificação:** `notifScheduleMeals()` — às 21h (ou `STATE.settings.notifMealsTime`), dispara se refeições do dia incompletas; chave `settings.notifMealsEnabled`.
- Plano prescrito pela nutricionista em 19/09/2026. Código começa vazio (sem dados pessoais).

### Google Drive — Sincronização (núcleo reescrito em v3.28.6)
- Pasta `/Personal OS 2027/personal-os-data.json` + `/Personal OS 2027/anexos/`. Escopo `drive.file` (só arquivos criados pelo app).
- **Regras do núcleo:**
  1. Nunca envia antes de baixar nesta sessão (`_driveHasPulled`) — aparelho vazio não apaga o Drive.
  2. Antes de enviar, compara o `modifiedTime` do arquivo; se outro aparelho salvou depois, funde primeiro.
  3. **Fusão em 3 vias por id** (`mergeStateFrom`) em todas as listas com `id`: edição mais recente vence por `_mt`; exclusões respeitadas via base `personalOS_syncBase` (ids da última sincronização). Proteção: não apaga se a fusão removeria >50% (e >5) itens de uma lista.
  4. `_mt` marcado automaticamente em `saveLocal()` por hash de cada registro (`syncTrackChanges`).
  5. Pull/push serializados (`driveExclusive`).
  6. Envio **resumable** (o JSON passa de 5 MB por causa de PDFs em base64), com plano B multipart.
  7. **Nenhuma janela do Google abre sem toque** (navegadores bloqueiam). Ao recarregar, aparece **"☁ Reconectar Drive"** no topo (1 toque). Token só em memória.
  8. **v3.40.1:** depois do pull roda `migrateAlimToSaude()`.
- **Funções:** `driveSignIn()`, `driveSyncNow()`, `drivePull()`, `drivePush()`, `_drivePullInner/_drivePushInner`, `driveFindDataFile()` (usa a cópia mais recente se houver duplicadas), `mergeStateFrom()`, `renderAll()`, `driveUpdateChip()`, `driveRenderDiag()`, `driveUploadAttachment()`.
- **Configurações → Google Drive:** conta, **Sincronizar agora**, **Desconectar** e diagnóstico (contagem neste aparelho, resultado do último envio, tamanho/horário do arquivo no Drive). Versão do app no rodapé de Configurações.
- **Anexos:** com Drive conectado, novos anexos vão como arquivo para `anexos/` (☁ no chip). Anexos antigos seguem em base64 no JSON.

### Carreira — Pipeline de Candidaturas (v3.29.0)
- Página `pipeline` — **dentro da subárea Profissional** (Profissional & Futuro › Profissional), a pedido da usuária (v3.33.1); atalho também na subárea "Processos Seletivos". `STATE.applications[]`: company, program, stage (interesse → inscrita → testes → dinâmica → entrevista → final), outcome (aprovada/reprovada/desisti), nextStep, nextDate, deadline, link, goalId, notes, history[{stage,date}], prep{stage:{idx:bool}}.
- Quadro com rolagem lateral; "Avancei ▶" registra no histórico e já pede a próxima etapa/data; "🎯 Preparar" abre checklist genérico por etapa + até 4 cases da Caderneta (STAR). Stats: ativas, inscrições no mês, próximos 7 dias, % que passou da inscrição. Envio da próxima etapa para a Agenda.
- Sinais no dashboard: etapa em ≤3 dias (com botão Preparar), etapa vencida, inscrição fechando em ≤5 dias.

### Repertório — Estante de Leitura (v3.29.0)
- **Desde v3.39.0 a Estante vive dentro da subárea "Livros"** (Repertório & Lazer › Livros), a pedido da usuária — sem item próprio no menu. `navigate('books')` redireciona para a subárea (`_booksSub()`: id `rep-livros` ou nome com livro/leitura); `renderBooks()` continua desenhando em `#page-books` e o conteúdo é movido para `#sub-books-host` na página da subárea. `STATE.books[]`: title, author, status (quero/lendo/lido/pausado), started, finished, rating 1–5, notes, goalId, source.
- Meta de leitura detectada (sub `rep-livros` ou unidade "livros"; ou `settings.booksGoalId`): mostra progresso e ritmo até 31/12 do ano da meta. Terminar/desfazer um livro vinculado ajusta `goal.current` por delta (+1/−1) e grava `goalLog`. Avisa quando o número do título difere do alvo.
- Importação opt-in: livros da Inbox (padrão `"Título", de Autor`) → "Quero ler"; bullets da descrição da meta → "Lidos" sem somar de novo. Botão 📚 na Inbox move um item para a Estante. Sinal: livro em leitura há 30+ dias.

### Hábitos na Agenda + Inbox que vira de verdade (v3.38.0)
- Decisões da usuária: hábitos com **horário opcional**; Notas/Ideias/Contatos **só na página da subárea**; **Compras ficam na Inbox**.
- **Hábitos:** campos `habit.agendaTime`, `agendaDur` (padrão 30), `agendaDays` (vazio = conforme a frequência). `habitAgendaOn(d)`: daily = todo dia; specific_days = dias marcados; times_week/weekly = dias futuros enquanto a semana não bateu o alvo (passado só se feito); monthly só se feito. Compromisso com o nome do hábito (texto normalizado) → o hábito é "ligado" a ele: ✓ dentro do bloco, sem duplicar. Com horário → bloco tracejado virtual na grade (`gcHabitVirtual`, id `hab_<id>`, não arrastável; cartão com ✓ Feito / editar) e ocupa tempo em `busyIntervals` (Planejador, expediente, "agora"). Sem horário → chip na faixa "dia todo" com ✓ (e "x/alvo" para times_week). Camada "Hábitos" no painel Mostrar; também na visão Lista. Mês não mostra hábitos.
- **Inbox:** classificar agora converte (`inboxConvert`): Tarefa → cria tarefa (prazo/dimensão/subárea) e sai; Livro (padrão `"Título", de Autor` em ideia/nota/conteúdo) → Estante e sai; Nota/Ideia/Contato → `STATE.areaNotes` (exige subárea) e sai; Conteúdo → formulário de post se a subárea for rede social, senão nota da subárea; Compromisso/Meta → formulário preenchido, sai ao salvar (`_inboxPendingConv`; abrir esses formulários por outro caminho cancela); Compra/sem classificação → ficam.
- Card "N itens já classificados continuam na Inbox" com Mover / Mover todos (tarefa parecida já existente → só sai da Inbox, `_similarTask`).
- **Subárea:** card "📝 Notas e ideias" (criar, editar, excluir; links clicáveis).

### Reserva antecipada com margem de segurança (v3.37.0)
- Pedido: tarefas como "Monitor | Escola Comum" (2h, prazo 30/11) não podiam ficar para o próprio dia. Decisões da usuária: **reserva automática para todas** as tarefas com prazo e estimativa; **margem de 2 dias**.
- `planWeek` (reescrito de novo): horizonte = fim da semana + 14 dias (`RESERVE_HORIZON_DAYS`); prazo interno = prazo − `planner.margin` (padrão 2); ordem de encaixe: até o prazo interno → dentro da margem (marca "⚠ dentro da margem de segurança") → depois do prazo só se vence nesta semana. Não antecipa mais de 7 dias antes do prazo interno. Planeja só o que falta: necessidade = `_taskDurH` (ritmo real − cronometrado) − minutos ⚡ futuros já reservados (`_futureReservedMin`). Tarefas com prazo além da semana que não couberem ficam para a semana seguinte (não viram "não cabe").
- `autoReserve()` (ao abrir +2,5 s e a cada 60 s; também após salvar/concluir tarefa): cria eventos ⚡ `autoReserved:true` (semana atual e próxima) para tarefas com `due` e `effort > 0`, exceto `reserveOff`, itens depois do prazo e encaixes pessoais no expediente. Limpeza: reservas futuras de tarefa fechada/apagada, depois do prazo novo ou duplicadas (mais recentes saem primeiro). Reserva que passou com a tarefa aberta → nova reserva + toast "🔁 Remarquei…".
- Apagar uma reserva automática (futura, tarefa aberta) → `task.reserveOff = true` (não recria; ↺ no Planejador ou 📅 manual reativam; mudar prazo/estimativa também). Rastreio em `settings.autoReserveIds = {eventId: {t, end}}`.
- Sync (v3.39.2, escolha da usuária): **reserva mesmo antes de sincronizar com o Drive** (`_canAutoReserve()` sempre true). Duplicadas entre aparelhos são removidas na limpeza (mais recentes saem primeiro; critério igual nos dois aparelhos). Reserva sumida só vira `reserveOff` se a tarefa ficou sem a reserva necessária (duplicada apagada por outro aparelho não conta).
- **v3.39.1 (tarefas com prazo que não apareciam):** atrasadas (prazo < hoje) agora são reservadas no primeiro horário livre (`overdue`, não contam como "depois do prazo"); sem estimativa reservam 30 min (nota no evento pede para ajustar); mínimo de 15 min por tarefa (`_taskNeedMin`); encaixe pessoal no expediente é reservado se o prazo está a ≤3 dias ou venceu. Card "🔎 Tarefas com prazo ainda sem horário" no Planejador com o motivo de cada uma (`reserveDiagnosis`: aguardando, reserva desligada, esperando Drive, apagada ↺, não coube, só no expediente, prazo distante). `.plan-day` com `min-width:0` (estourava no celular).
- **v3.39.3:** nas colunas do Planejador, blocos ⚡ de tarefa (reservados ou postos na agenda) aparecem como cartões destacados (`.plan-item.reserved`) intercalados por horário com as sugestões (`.plan-item.suggested`, tracejadas); clicar abre a tarefa; ▶ cronômetro, ✓ concluir, ✕ tirar da agenda (`planUnreserve`, com Desfazer; marca `reserveOff`). Prazo vencido aparece como "atrasada". Compromissos comuns seguem em linhas cinza.
- Planejador: opções "📅 Reservar automaticamente" e "🛡 Terminar N dia(s) antes do prazo"; card "Horários reservados" com folga até o prazo. Sinal 🛡 no Command Center quando algo não cabe com folga.

### Expediente — bloco de trabalho como contêiner (v3.36.0)
- Decisões da usuária: separar trabalho por **marca "do trabalho"** (não por subárea); **almoço 12h–13h** dentro do bloco (editável por dia); reuniões **lançadas à mão** (o Outlook da empresa não conecta).
- Dados: `event.workBlock` (bloco de expediente), `event.work` (reunião/compromisso do trabalho), `task.work` (tarefa do trabalho). `settings.workLunch = {start,end}` (padrão 12:00–13:00) e `settings.workLunchByDate[d]` = `{start,end}` ou `null` (sem almoço no dia).
- Marcação automática: eventos de 4h+ no mesmo dia com "trabalho"/"expediente" no título e `workBlock` indefinido viram expediente (roda ao abrir e a cada 10 s; desmarcar grava `false` e não volta).
- `workDay(d)`: blocos, almoço, janelas úteis (`wins`), minutos de expediente/reuniões/foco (⚡ do Planejador)/pessoal/livre, reuniões fora do horário. `workGaps(d, from)`: janelas livres no expediente (com folga do Planejador).
- **Planejador** (`planWeek` reescrito): o bloco continua "ocupado" para o tempo pessoal; dentro dele entram primeiro as tarefas 💼 (prazo → pontuação) e, no que sobra, as pessoais como "encaixe". Tarefa 💼 nunca vai para horário pessoal (fica em "não cabe no expediente").
- **O que faço agora** (`whatNow` reescrito): no expediente, tarefas 💼 +15 e pessoais −10 (se houver 💼 aberta); almoço e fim do expediente contam como limite; fora do expediente 💼 −8.
- **Agenda:** o bloco vira faixa de fundo (`gcWorkBand`) com almoço hachurado e cabeçalho "💼 título · Xh livres" (toque → cartão com a conta do dia e "Abrir o expediente"); reuniões 💼 por cima. Criação rápida já vem com 💼 marcado dentro do expediente.
- Formulários: caixa "💼 Tarefa do trabalho"; no compromisso, "💼 Do trabalho" e "Este é o meu bloco de expediente". Tarefas: filtro "💼 Trabalho" e etiqueta nas linhas.
- **Página `workday` (Meu expediente):** navegação por dia; números (expediente, reuniões, tarefas planejadas, livre, cronometrado no trabalho, concluídas, fora do horário); barra de distribuição; linha do tempo (reuniões, almoço, tarefas do Planejador com ▶/📅/✓, encaixes, "agora"); + Reunião (modal simples, `work:true`) e + Tarefa do trabalho; almoço do dia (sem almoço hoje / voltar ao padrão / usar como padrão); tarefas 💼 em aberto; sessões cronometradas do dia.
- **Inteligência:** card "💼 Expediente" — esta semana (até agora) × semana passada: reuniões, tarefas do trabalho (cronômetro), pessoal, sem registro; concluídas; demandas com prazo ≤1 dia; trabalho fora do horário; estimado × real só nas tarefas 💼.
- **v3.39.5 (substitui a regra da v3.36.1, pedido da usuária):** tarefa "Aguardando" **não ocupa tempo nenhum**: fora do Planejador e do "O que faço agora"; `autoReserve` apaga todos os blocos futuros dela (reservados ou ⚡ manuais) com toast "⏸ horário(s) liberado(s)". Voltando para A fazer/Em andamento, reserva de novo. **v3.39.6:** também apaga o bloco que está acontecendo agora (fim > agora); no expediente, aguardando sai de "Tarefas do trabalho em aberto" e aparece só numa linha "⏸ Aguardando (fora do tempo do dia)"; bloco passado dela fica apagado, sem ações. **v3.39.7:** a liberação virou `_freeWaitingBlocks()` independente da reserva automática (antes só rodava com ela ligada): roda ao abrir o app, a cada 30 s, antes de desenhar Agenda/Planejador/Meu expediente e após salvar tarefa — cobre status vindo de outro aparelho pelo Drive.
- (histórico) **v3.36.1:** tarefas com status "Aguardando" só recebiam horário no Planejador no próprio dia da entrega (sem data ou com data fora da semana/vencida → sem horário, em `waitingSkipped`; nunca "depois do prazo"); "O que faço agora" só as sugere a partir do dia da entrega.
- **v3.39.4:** na linha do tempo do expediente, blocos de tarefa (reservados/⚡) mostram título da tarefa (abre a tarefa), ▶ cronometrar, ✎ editar, ✓ concluir (↺ reabrir) e ✕ tirar da agenda; hábitos com horário mostram ✓/↺; salvar a tarefa re-renderiza o expediente; `planUnreserve` re-renderiza a página atual.
- **v3.39.8 (pedido da usuária):** tarefas pessoais usam o **primeiro horário livre**, fora ou dentro do expediente (`kind 'any'` no `planWeek`; o trabalho continua sendo encaixado antes). Encaixes pessoais no expediente agora são **reservados** (`event.workFill`). Se surgir tarefa do trabalho que não cabe (não encaixada ou depois do prazo), `autoReserve` apaga os `workFill` futuros (toast "💼 Liberei N encaixe(s)…") e replaneja — a pessoal vai para fora do expediente, sem virar `reserveOff`.
- **v3.39.9:** reorganização (passo 1d do `autoReserve`): reservas automáticas futuras (>10 min) que a usuária não mexeu (`start/end === autoStart/autoEnd`; reservas antigas sem marca recebem a marca na primeira passada) são retiradas, replaneja-se, e só se aplica se alguma tarefa adianta ≥30 min e nenhuma piora >30 min ou fica sem lugar (senão restaura). Toast "↻ Adiantei…". Motivo: depois da v3.39.8 as reservas antigas à noite não iam para a sobra do expediente. Configurações ganhou **"Procurar atualização"** (`checkForUpdate`: compara a versão publicada, limpa só o Cache Storage do app e recarrega; dados ficam).

### Cronômetro das tarefas (v3.35.0)
- Dados: `task.timeLogs = [{s, e, manual?}]` (ms) — viaja no sync do Drive com a tarefa. Cronômetro ativo em `settings.activeTimer = {taskId, start}` (um por vez; sobrevive a recarregar).
- ▶/■ em cada tarefa aberta, no formulário da tarefa (bloco "⏱ Tempo": total × estimado, sessões com ✕, "+ lançar tempo" manual) e nas sugestões do Command Center. Chip vermelho no topo em qualquer tela enquanto roda (toca no título → abre a tarefa).
- Regras: começar outra tarefa salva a anterior; concluir salva e desliga; excluir desliga; < 1 min não registra; sessão > 3h pergunta quanto foi de verdade (esqueceu ligado); começar põe a tarefa "Em andamento".
- Inteligência: `estimateCalibration()` = mediana real/estimado das últimas 20 tarefas concluídas com estimativa e ≥5 min cronometrados (pronta com 3; limite 0,3–4x). `_taskDurH(t)` = estimativa × ritmo − tempo já gasto → usada no Planejador da semana e no "O que faço agora" ("você já investiu Xh"). Card "⏱ Tempo real nas tarefas" em Inteligência (ritmo + horas por dimensão na semana).

### Captura por voz (v3.34.0)
- Botão 🎤 na Life Inbox (`#inbox-input`) e na captura rápida (`#qa-text`), via Web Speech API (`SpeechRecognition`, pt-BR, contínuo com resultados parciais). O texto é acrescentado ao que já estava escrito; tocar de novo para; sair da página/fechar a janela também para.
- **Privacidade:** tenta primeiro **no aparelho** (`SpeechRecognition.available({langs:['pt-BR'],processLocally:true})`; se "downloadable", `install()` e usa local). Se só houver transcrição **pela nuvem** do navegador (Chrome → Google, Safari → Apple), pede permissão uma vez (`settings.voiceCloudOk`), mostra "☁ … Desativar" enquanto ouve. O app não grava áudio. Sem suporte (ex.: Firefox): sugere o 🎤 do teclado do celular. No PC do trabalho a nuvem tende a falhar ("rede bloqueada").
- `voiceNormalize()` converte a fala para o leitor de capturas: números por extenso antes de horas/reais/minutos/centavos e depois de "dia/às"; "X horas e Y minutos" → X:Y; "e meia" → :30; "da tarde/noite" → 24h; "ao meio-dia" → "às 12h"; "N reais e M centavos" → "R$ N,MM". Não mexe em "uma reunião".

### Navegação — itens aninhados em subáreas (v3.33.1)
- `SIDEBAR_EXTRAS[dimId][]` aceita `sub` (id) e `subName` (regex) para aninhar o item sob uma subárea; sem subárea encontrada, fica no nível da dimensão. Hoje: **Caderneta de Performance** e **Pipeline de Candidaturas** dentro de **Profissional** (`prof-prof`).

### Strategic ↔ Operational — Hábitos ligados a metas (v3.33.0)
- `habit.goalIds[]` (um hábito pode alimentar várias metas; `goalId` antigo é lido como lista) e `habit.countToGoal` (cada check-in soma/subtrai 1 no `current` de metas **numéricas com alvo > 0**, com `goalLog`).
- **Formulário do hábito:** lista de metas com caixas de seleção (as da mesma dimensão primeiro) e a opção "somar no progresso" só quando há meta numérica marcada.
- **Sugestões automáticas** (`suggestHabitGoalLinks`): pontua palavra do título em comum (3), mesma subárea (2), unidade do hábito no título da meta na mesma subárea (1) e meta única na subárea (1); sugere com ≥ 3.
- **Hábitos:** card de sugestões no topo; cada hábito mostra "Esta semana: x/alvo" e as metas ligadas (ou "+ ligar a uma meta").
- **Metas:** bloco com os hábitos ligados (semana x/alvo, constância = semanas que bateram o alvo nas últimas 4 completas), ✕ para desligar e "+ ligar hábito".
- **Inteligência:** "ação ligada à meta" agora inclui hábito ligado, livro em leitura (meta de leitura) e candidatura ativa com a meta; previsão qualitativa usa o último check-in; a partir de quinta, alerta quando hábito ligado a meta em andamento está atrás do ritmo da semana (botão "Marcar hoje"); sugestão "N hábitos podem ser ligados a metas".

### Operational OS — Agenda com a dinâmica do Google Agenda (v3.32.0)
- `renderAgenda`, `switchAgendaView`, `agendaPrev/Next` reescritos (prefixo `gc*`); modelo de dados igual.
- **Página:** ocupa a tela (rolagem só dentro da grade). Barra: ＋ Criar, Hoje, ‹ ›, título do período, + Nota, visões **Dia · 3 dias · Semana · Mês · Lista**, ⌨ atalhos. Lateral (≥1100 px): minicalendário com pontos nos dias com compromisso + "Mostrar" (camadas por dimensão, Sem dimensão, Tarefas, Anotações → `settings.agendaHidden`).
- **Grade (Dia/3 dias/Semana):** 48 px/hora, encaixe de 15 min; cabeçalho com dia da semana + número (hoje em círculo); faixa **dia todo** (eventos de vários dias, tarefas com prazo — marcar direto —, anotações); linha vermelha da hora atual; arrastar, clicar, criar rápido.
- **Cuidado:** não usar a classe `.empty` em componentes novos (é o estado vazio global, com padding grande).

### Command Center em uma tela (v3.31.0)
- Layout: cabeçalho (saudação + **Frase do dia** + "◈ + Entrega"), 6 indicadores (em atraso, vencem hoje, metas ativas/total + em risco, hábitos hoje, saldo do mês, inbox), e 3 colunas: ⚡ O que faço agora + Hábitos de hoje | Inteligência Operacional + Esta semana | Agenda de 7 dias.
- **v3.40.0:** indicador de fase do ciclo menstrual (badge abaixo do `section-header`) e linha discreta no "O que faço agora".

### Intelligence OS — Camada de inteligência local (v3.30.0)
Tudo calculado no navegador; nenhum dado sai do aparelho; sem API de IA.
- **1. O que faço agora?** (`whatNow`): pontua tarefas abertas, preparo de candidatura, leitura. Mostra os 3 melhores com os motivos.
- **2. Planejar semana** (página `planner`): blocos livres = dia − compromissos − deslocamento − folga. Encaixe guloso. `settings.planner = {dayStart, dayEnd, minBlock, buffer}`.
- **3. Previsão de metas** (`goalForecast`): numéricas → ritmo real pelo `goalLog`; qualitativas → dias desde a última ação.
- **4. Padrões pessoais** (`personalPatterns`): semanas completas, 6+, correlação hábitos × produtividade. Futuro: fase do ciclo × produtividade/energia após histórico acumular.
- **5. Inbox que aprende** (Naive Bayes multinomial): treina com itens classificados da Inbox, tarefas, compromissos, metas, hábitos, subáreas, livros.
- **6. Previsão financeira:** entregue como a aba Projeção (v3.41.0).
- **Página `insights`:** previsão de todas as metas, padrões e estatísticas do aprendizado.

### Service Worker / PWA (v3.27 → v3.28.5)
- `sw.js` **rede primeiro** para o app (cache só offline); APIs do Google nunca cacheadas.

### Notificações (v3.27.0)
- Tarefas (8h), hábitos (horário configurável), compromissos (X min antes + deslocamento), previstos vencidos (9h), **plano alimentar (21h, v3.40.0)**.

### Carreira — Caderneta de Performance (v3.25.x)
- Subitem de "Profissional & Futuro". `STATE.performanceLogs[]` (what, result, context, date, competency, impact, dim, goalId, tags). Página com stats, filtros, timeline, narrativa STAR. Sugestão de registro ao concluir tarefa importante; botão "◈ + Entrega" no dashboard. **v3.40.0:** critério ampliado (esforço ≥1h OU prioridade alta/urgente OU vinculada a meta).

### Financeiro — base existente (antes da Projeção)
- Lançamentos com `status` realizado/previsto, `recurrence` (none/monthly/weekly/annual/installment), `method` (pix/débito/crédito/dinheiro/boleto/benefícios VR/VA), `account` (texto livre), categorias (fixas + personalizadas), saldo por conta/banco. VR/VA (`isBenefitTxn`) já ficava fora do saldo geral.
- Abas: Visão geral, **Projeção (v3.41.0)**, Lançamentos, Metas financeiras (Recorrências removida na v3.44.0) (com `monthlyContribution`, `annualRate`, `horizon`), Importar (CSV de bancos e PDF de fatura). `getMonthTxns` projeta só recorrências mensais em meses futuros.

## 5. Decisões de arquitetura registradas
- **Persistência:** localStorage → IndexedDB → gravação dupla.
- **Hospedagem:** GitHub Pages (gratuito), porque o CSP do artefato bloqueia o login do Google.
- **Sincronização:** Google Drive opcional, `drive.file`, offline-first.
- **Deslocamento:** cálculo 100% local, sem serviço externo.
- **Aba "Energia & Capacidade": removida** (dados preservados).
- **Ciclo menstrual e alimentação (v3.40.0):** dados 100% locais/Drive da usuária. Zero API externa. Plano nutricional embutido como constante `MEAL_PLAN` (sem dados nominais); `STATE.cycleLog` e `STATE.mealLog` começam vazios.
- **Alimentação dentro de Saúde (v3.40.1, decisão da usuária):** uma subárea só (Saúde) para corpo e saúde; mudanças de subárea sempre por migração de dados, localizando subáreas pelo nome (ids podem variar entre instalações).
- **Projeção financeira (v3.41.0):** média mensal (3 meses) para variáveis, e não semanal, porque o mercado é mensal; renda extra fora por padrão (é incerta — depende de convocação); VR/VA fora da projeção; CDI e IR editáveis (valores públicos como padrão, nenhum dado pessoal no código).
- **Números que mudam com o tempo vêm dos lançamentos (v3.41.1):** valor digitado pela usuária só serve de ponto de partida quando ainda não há dados; quando há, a média dos lançamentos manda (exceção: estimativa manual de gasto variável, que é um ajuste deliberado por categoria).
- **Dinheiro já guardado não é gasto do mês (v3.48.0, decisão da usuária; reforçado na v3.58.3):** sai do saldo da conta e do guardado da meta, mas nunca entra em despesas do mês, Projeção ou médias — inclusive por caminhos novos que injetam lançamentos.

## 6. Pendências e próximos passos

### Fila priorizada pela usuária (27/11/2026)
1. **Projeção financeira** — **Fase 1 entregue (v3.41.0–v3.41.1)**.
   - A usuária vai preencher no app: perfil (líquido, meta), reservas, cartões, estimativa de Transporte e o valor inicial do VR; a partir de agora lançar gastos do Swile com forma de pagamento Benefícios e compras no crédito com o nome do cartão no campo Conta.
   - Pendente dela: conferir os gastos fixos lançados (filtro "↻ Só fixos" em Lançamentos); descobrir a 1ª parcela do 13º (extrato de julho) para registrar a 2ª; decidir se mantém ou sobe a meta de poupança após a promoção.
   - Diagnóstico feito no chat (27/11): o VR não acaba por causa do mercado (mercado caiu para ~1/3 do crédito mensal); o que consome o restante é almoço/café do dia presencial e principalmente **delivery** (~R$ 70 cada). Sugestão dada: limitar a um número de deliveries por mês que caiba no VR.
   - **v3.42.0:** ferramentas de conferência (filtros, sugestões de fixos, lote, conferência de fatura) para ela validar os dados.
   - **v3.43.0:** metas financeiras ligadas à projeção (quando cada meta é atingida, aporte necessário, meta acompanhada pelas reservas).
   - **v3.44.0:** simplificação após perda de confiança da usuária — uma fonte só para fixos (Visão geral) e para metas (aba Metas); tela enxuta; aba Recorrências removida. **Princípio daqui para frente: todo número mostrado precisa ter a lista do que o compõe e bater com as outras abas.**
   - **Fase 2:** alertas da Projeção no Command Center e no "O que faço agora". **Fase 3:** simulador "e se eu cortar R$ X de Y?".
   - Ideias futuras: comparar programas de pontos/cashback dos cartões; projeção usar a data da fatura (hoje usa a data da compra); envelope do VR no mês ("quanto ainda dá / quantos deliveries cabem").
2. **Lista de compras do mês** — **adiada pela usuária (30/11/2026)**: versão por gramas/consumo achada complexa demais; card escondido (v3.57.3). Ao retomar: lista simples de checar com quantidades de sempre (das notas fiscais) + total × VR.
   - Pedido: montar as compras do mês com as quantidades de acordo com o que ela realmente come, para não sobrar (ex.: comprou peito de peru demais no início do mês) e não estourar o VR (quando o VR acaba, paga com dinheiro próprio).
   - Contexto levantado: mercado **uma vez por mês**, pago com o **Swile (VR/VA)**, em três lugares com papéis diferentes — atacadista (compra do mês, maior parte do valor), loja de granel (castanhas, uva-passa etc.) e hipermercado (promoções e café); volta do atacadista de Uber. Gasto com mercado caiu nos últimos meses.
   - Ideia inicial (a validar com a usuária): quantidades por refeição do plano da nutricionista × aderência registrada no checklist (`STATE.mealLog`: Segui/Adaptei/Pulei) → consumo estimado por ingrediente → lista do mês dividida por loja; registrar o que sobrou na despensa para ajustar a compra seguinte; custo estimado da lista × crédito do VR menos o que já está comprometido (dias presenciais, deliveries planejados).
   - Precisa: as quantidades por alimento de cada refeição do plano (PDF da nutricionista) e preços de referência que ela paga.

### Demais pendências
- **Confirmar com a usuária a correção da v3.58.3** (lançamento do guardado fora das despesas do mês).
- **Fatura do cartão (02/12):** a usuária perguntou como "limpar a fatura". Hoje não há botão de "paguei": a fatura fechada sai do limite em uso só no vencimento. Oferecido botão "✓ Paguei esta fatura" (tira a fechada do a pagar/limite sem mexer nas compras) — **aguardando resposta dela**.
- **Desfazer "não vai acontecer neste mês"** (v3.58.1): ainda sem botão.
- **Drive:** migrar anexos antigos (base64, ~5 MB de PDFs) para arquivos no Drive → JSON de ~50 KB, sync mais rápido no celular.
- **Caderneta:** exportar narrativas STAR (PDF/Word); vincular cases a candidaturas; evolução de competências.
- **Plano alimentar (futuro):** integração com smartwatch (calorias queimadas); correlação de aderência × energia.
- **Ciclo (futuro):** correlação fase × produtividade em "Padrões pessoais" (após histórico acumular).
- **Backlog de ideias guardadas pela usuária (23/11/2026):**
  - **04. Time Audit:** visualizar a distribuição das 168 horas semanais.
  - **06. Letters to Future Me:** cartas mensais e anuais para si mesma.
- **Ideias de inteligência ainda não feitas:** 7) Radar de dimensão esquecida; 8) Briefing para o Claude.
- **Modo revisão semanal guiada.**
- **Relatório mensal automático.**
- **Gantt leve de metas.**
- **Busca global (Ctrl+K).**
- **Descartadas pela usuária (30/11/2026):** Opportunity Radar e Máquina de conteúdo do LinkedIn.

## 7. Riscos conhecidos
- Dados moram no navegador de cada aparelho; o Drive é a ponte. Limpar dados do site sem Drive/backup = perda. Backup JSON periódico continua sendo a rede de segurança.
- Token do Google expira em ~1h e não é renovado em segundo plano; aparece "Reconectar Drive" e as alterações do meio-tempo sobem na reconexão.
- A fusão por id não resolve conflito de campo a campo: se o mesmo registro for editado em dois aparelhos antes de sincronizar, vence a edição mais recente inteira (vale também para o `finPlan`, que é um registro só).
- `STATE.dimensions` não tem `id` por item de lista na fusão do Drive como as demais listas — mudanças de subárea feitas em um aparelho podem ser desfeitas por outro; por isso migrações estruturais rodam também depois do pull.
- A projeção só é tão boa quanto os lançamentos: sem 3 meses de gastos lançados, a média de variáveis fica fraca (o app avisa) — usar as estimativas manuais até lá.
- **Cadeia de wrappers:** cada versão envolve funções das anteriores; um wrapper novo que acrescenta itens pode pular filtros antigos (caso v3.58.2 → v3.58.3). Ao injetar lançamentos, reaplicar `fromGoalId`/`transfer`.

## v3.61.0 — Extensão Chrome (implementado)
- Extensão em /personal-os-extension (manifest V3, activeTab+scripting). Captura texto da página e envia ao Personal OS via localStorage `personalOS_editalInbox`; o app abre o Pipeline com o texto preenchido. Status: ainda não testada pela Gabi.

## v3.62.0 — Card de fase do ciclo no Command Center (implementado)
- `cycleCCCardHTML()` na 3ª coluna: fase, energia, dias até a menstruação, alerta pré-menstrual (últimos 7 dias do ciclo).

## v3.62.1 — Correção (implementado)
- Botão "Ver ciclo" levava a `navigate('health')` (página inexistente → tela vazia). Agora `cycleGoToHealth()` abre a subárea Saúde, onde fica o card do ciclo.
