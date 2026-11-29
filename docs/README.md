# Documentação e plano do Vibecoin

Esta pasta (`docs/`) é a memória do projeto. Tudo o que for decidido ou construído entra aqui,
para que qualquer pessoa (ou o Claude, depois de perder o contexto) saiba onde estamos
e o que vem a seguir.

**Regra:** toda tarefa concluída atualiza o status abaixo e o documento da área.

O Vibecoin é o site irmão do [Respawnou](https://github.com/evssousa/respawnou): mesma stack,
mesma hospedagem e o mesmo modelo de robô de postagem. Quando houver dúvida de "como fazer",
a resposta quase sempre já está nos docs do Respawnou.

## Documentos

| Arquivo | Conteúdo |
|---|---|
| [decisoes.md](decisoes.md) | Registro de decisões (o quê, quando e por quê) |
| [arquitetura.md](arquitetura.md) | Stack, pastas, camada de dados, tema, variáveis de ambiente |
| [ferramentas.md](ferramentas.md) | Conversor, calculadora de IR, simulador e comparador: regras e fontes de dados |
| [banco-de-dados.md](banco-de-dados.md) | Tabelas, migrations, formato dos JSON e testes feitos |
| [cotacoes.md](cotacoes.md) | Fontes de dados de mercado, jobs do cron, limites da CoinGecko, moedas acompanhadas |
| [deploy-vps.md](deploy-vps.md) | Site na VPS (Coolify): app, banco, variáveis, tarefas agendadas, SSL, rótulos do proxy |
| [migracao-vps.md](migracao-vps.md) | Plano e andamento da migração da Hostinger para a VPS (2026-11-26) |
| [deploy-hostinger.md](deploy-hostinger.md) | Histórico: como era na Hostinger gerenciada (até 2026-11-26) |
| [automacao.md](automacao.md) | Robô de postagem: fontes, coleta, publicação, checagem de qualidade |
| [admin.md](admin.md) | Painel /admin: acesso, telas, contador de visitas |

Próximo documento (quando a fase começar): `adsense.md`.

## Status

Legenda: ✅ feito · 🔄 em andamento · ⏳ próximo · 💤 depois · ❓ esperando decisão do dono

| Fase | Item | Status |
|---|---|---|
| 0 | Nome, domínio (vibecoin.com.br), stack e repositório público de portfólio | ✅ |
| 0 | Layout "Dia e Noite" (escolhido entre 16 protótipos) | ✅ |
| 0 | Editorias: Notícias, Bitcoin, Altcoins, Mercado, Grana, Regulação, Guias | ✅ |
| 0 | Frontend completo com dados de exemplo: home, editorias, matéria, cotações, página da moeda, busca | ✅ |
| 0 | Ferramentas funcionando: conversor, calculadora de IR, simulador de aporte, comparador de corretoras | ✅ |
| 0 | Páginas institucionais e legais (11), incluindo o aviso de risco | ✅ |
| 0 | SEO base: title/description/canonical/OG, JSON-LD, sitemap, RSS, robots, imagem OG padrão | ✅ |
| 0 | AdSense preparado (desligado até existir `ADSENSE_CLIENT`), banner de cookies, `ads.txt` | ✅ |
| 0 | README de apresentação + LICENSE (todos os direitos reservados) | ✅ |
| 0 | Auditoria de UX/UI em 375 / 768 / 1024 / 1440 (estouro, toque, contraste) + clique em todos os links do menu e rodapé + teste das ferramentas | ✅ |
| 1 | Schema MySQL + migration 001 (matérias, moedas, histórico, corretoras, robô, cron, configurações) | ✅ |
| 1 | Camada MySQL com a mesma interface do mock (`repo/mysql.server.ts`), testada contra o mock | ✅ |
| 1 | Coleta de cotações (`/api/cron/cotacoes`): CoinGecko + medo e ganância + dólar, histórico mensal; testada com dados reais | ✅ |
| 2 | Site Node.js na Hostinger + auto-deploy pelo GitHub + SSL + www→apex (no ar em 2026-11-13) | ✅ |
| 2 | Banco MySQL na Hostinger (migration 001 aplicada), variáveis `DB_*` e `CRON_TOKEN`, Cron Job de 15 min, primeira coleta de cotações | ✅ |
| 2 | Migração para a VPS (Coolify, MariaDB compartilhado, tarefas agendadas), virada em 2026-11-26 ([deploy-vps.md](deploy-vps.md)) | ✅ |
| 2 | Chave Demo gratuita da CoinGecko cadastrada no hPanel (`COINGECKO_API_KEY`) pelo dono; testada (sem 429) | ✅ |
| 2 | E-mail contato@vibecoin.com.br (criado pelo dono no hPanel, 2026-11-13) | ✅ |
| 2 | Histórico mensal completo das 18 moedas (12 meses cada) | ✅ |
| 3 | Robô de postagem: 9 fontes, filtros de cripto, Gemini, checagem com regra anti-recomendação (migration 002) — ver automacao.md | ✅ |
| 3 | Painel /admin: matérias (editor, prévia, envio de imagens), fila, fontes, robô, configurações — ver admin.md | ✅ |
| 3 | Contador de visitas e "Mais lidas" reais | ✅ |
| 3 | Marca própria: moeda violeta no lugar do quadrado lima; rótulos com bolinha no lugar do ">" (diferente do Respawnou) | ✅ |
| 3 | Cron Jobs de coletar (:15 e :45) e publicar (:25) | ✅ |
| 3 | `ADMIN_EMAIL`, `ADMIN_PASSWORD_HASH` e `SESSION_SECRET` no hPanel (login do painel funcionando, 2026-11-13) | ✅ |
| 3 | `GEMINI_API_KEY` de conta própria do Google (contato@vibecoin.com.br) cadastrada; diagnóstico ok | ✅ |
| 3 | Teste `dry=1` em produção aprovado (ver automacao.md); checagem ganhou decimal com vírgula e citação com autor | ✅ |
| 3 | Primeira matéria automática no ar (o robô publica das 8h às 22h de Brasília) | ✅ |
| 3 | Robô publicava pouco (1 matéria em 2026-11-13: resumos de RSS curtos). Correção em 2026-11-14: fila prioriza pauta com texto, 3 fontes com texto completo no RSS (migration 003), leitor de página corrigido para Cointelegraph e Decrypt, diagnóstico `/api/cron/paginas` | ✅ |
| 3 | 4 guias "Aprenda do zero" no ar (migration 004): bitcoin, primeira compra, carteiras, stablecoins. Dono revisa o texto no painel | ✅ |
| 3 | Robô não repete assunto já publicado (filtro rígido por títulos das pautas usadas nos últimos dias; antes saiu o caso Binance/DOJ duas vezes) | ✅ |
| 3 | Observação de 24 h do robô (2026-11-14 a 15): 6 posts, ritmo ok; achado: 3º post do caso Binance/DOJ passou pelo filtro; corrigido com 2ª barreira (título final em português) | ✅ |
| 3 | Guia "DeFi sem susto" (nível avançado, migration 006) no ar; agora são 5 guias | ✅ |
| 3 | Barreira contra matéria repetida conferida em 2026-11-16 (5 posts em ~18 h, nenhum repetido; a barreira de título final não precisou agir; a de pauta barrou 3 itens em 7 dias). Gemini deu 503 por ~1 h em 16/11 nos 3 modelos; o robô tenta de novo sozinho | ✅ |
| 3 | Fontes novas para Regulação/Mercado: Protos, Crypto Briefing, Cryptonews, CryptoPotato (migration 007); CVM, Receita, Câmara, Senado e outras testadas e descartadas (ver decisoes.md) | ✅ |
| 3 | Destaque da home corrigido (2026-11-17): a marcação manual vale 72 h e guia nunca é destaque automático (antes `featured DESC` prendia o guia "O que é bitcoin" por dias); siglas em maiúsculas nos textos do robô (migration 008) | ✅ |
| 3 | Fontes da migration 007 conferidas em 2026-11-19: Crypto Briefing (apoio em 5 de 16 matérias) e Protos ficam; Cryptonews e CryptoPotato desativadas (migration 009, só previsão de preço e pauta expirada) | ✅ |
| 3 | Filtro de tema para a Agência Brasil (só dinheiro, impostos, câmbio, bancos e cripto); motivo "fora do tema" (2026-11-19) | ✅ |
| 3 | **Texto próprio nas 20 páginas de cotação** (migration 013, 2026-11-25): para que serve, como funciona a oferta, fatos, riscos e guia relacionado, mais perguntas frequentes com os números do dia e links para conversor, comparador, guias de IR e de golpes. Antes as páginas tinham o mesmo modelo e uma frase própria (candidatas a "Rastreada, mas não indexada") | ✅ |
| 3 | **3 guias evergreen** (migration 012, 2026-11-25): golpes com cripto (iniciante), o que é ethereum (iniciante), halving do bitcoin (intermediário), com links entre os guias, cotações e comparador; agora são 9 guias | ✅ |
| 3 | **Painel de visitas** em `/admin/visitas` (módulo `app/visitas` copiado do animeprofile; migration 011; contagem sem cookie no site inteiro, `/api/v`): hoje/ontem/7/30 dias/total, gráfico de 30 dias, páginas mais vistas, origem, aparelho/navegador/sistema. Alimenta `posts.views` ("Mais lidas"). Textos de privacidade e cookies atualizados | ✅ no ar, falta conferir com dados reais |
| 3 | Guia "Cripto no Imposto de Renda, passo a passo" (nível intermediário, migration 010); o link da calculadora de IR para ele dava 404 e foi corrigido; agora são 6 guias | ✅ |
| 3 | Página /guias organizada por nível: "Todos" agrupa em Nível 1/2/3, botões de filtro com contagem (`?nivel=1|2|3`, página filtrada em noindex, valor inválido vira "Todos") | ✅ |
| 3 | Comparador de corretoras com dados reais dos sites oficiais (Binance, Bitso, Foxbit, Mercado Bitcoin; migration 005, 2026-11-14) | ✅ |
| 4 | Newsletter "Resumo diário": só depois que o AdSense estiver ativo (decisão do dono, 2026-11-14) | 💤 |
| 4 | Google Search Console: propriedade de Domínio na conta contato@, TXT de verificação no DNS da Hostinger (2026-11-13) | ✅ |
| 4 | Search Console verificado, sitemap enviado e inspeção de URL sem erros (dono, 2026-11-13) | ✅ |
| 4 | Google Analytics 4 + banner de cookies em 2 camadas (Estatística e Anúncios separados, Modo de Consentimento v2): módulo `app/analytics/` copiado do animeprofile (plano em `animeprofile/docs/plano-google-analytics.md`). Sem AdSense, o banner mostra só Estatística | 🔄 (código pronto em 2026-11-29, teste e build ok; liga quando o dono criar a propriedade GA4 e o `GA_MEASUREMENT_ID` for cadastrado no Coolify) |
| 4 | Pedido do AdSense | 💤 |
| — | Regra de IR da calculadora conferida em 2026-11-13 (MP 1.303 caducou; isenção de R$ 35 mil vale) + texto sobre os 17,5% e a DeCripto | ✅ |

## Próximos passos

1. **VPS, Parte D** (`docs/migracao-vps.md`): 24 h (backup diário com o banco `vibecoin`, visitas contando, robô publicando) e 7 dias (TTL 3600, tirar o domínio temporário, apagar os dumps em `/root/migracao`). 24 h conferidas em 2026-11-27 (backup das 06:30 UTC com o banco, visitas contando, 7 publicações em 24 h); a awesomeapi saiu e o dólar vem só da CoinGecko.
2. **Google Analytics:** quando o dono mandar o ID `G-...`, cadastrar `GA_MEASUREMENT_ID` no Coolify (app do vibecoin → Environment Variables), reiniciar e conferir em produção pelo roteiro "Como verificar" de `animeprofile/docs/plano-google-analytics.md` (trocar o domínio).
3. Reconferir as taxas do comparador daqui a 1–2 meses; tentar incluir a NovaDAX quando a página oficial de taxas abrir.
4. Mais guias (o que for pedido pela busca; hoje há 9: 5 iniciante, 3 intermediário, 1 avançado). Ideias da próxima leva: blockchain sem jargão, como ler um gráfico de preço (sem previsão), reserva de emergência e renda fixa x cripto (Grana), o que é Drex.
5. Pedido do AdSense quando houver mais matérias; a newsletter vem depois dele.
6. **Mídia kit** dentro de "Anuncie" (`app/routes/advertise.tsx`): público e números reais, formatos e pacotes, regras de
   conteúdo patrocinado (atenção às regras de publicidade de cripto/finanças), versão para baixar/imprimir e contato.
   Outra fonte de renda, vale para todos os sites. Falta planejar (`planejador`, tem parte visual); o piloto é o criasite.

## Pendências suas

- **Google Analytics (2026-11-29):** criar a propriedade GA4 do vibecoin (analytics.google.com, de preferência na conta contato@vibecoin.com.br; fluxo Web com `https://vibecoin.com.br`) e me mandar o ID `G-...`.
  No fluxo Web: em **Medição otimizada**, desligar "Mudanças de página com base em eventos do histórico do navegador" (senão cada página conta 2 vezes); em Configuração dos dados → Retenção, **14 meses**; Sinais do Google desligados.
  Depois que ligar, abra `https://vibecoin.com.br/?nao-medir=1` uma vez no seu navegador e no celular para não contar as suas visitas, e leia os textos novos de `/cookies` e `/privacidade`.

- **VPS:** depois de 2026-12-03 (7 dias), apagar `projetos\_migracaoibecoin-*.sql` (o Claude apaga as cópias na VPS).
- Search Console: mandar a lista de "Por que as páginas não são indexadas" (Indexação → Páginas), com motivo e exemplos. A parte técnica foi conferida em 2026-11-25 (121 páginas do sitemap: 200, canonical certo, sem noindex) e as cotações ganharam texto próprio; o resto depende do relatório.
- Depois do deploy: abrir o site num celular e num computador (fora do admin, ou em janela anônima: o dono logado não conta), esperar ~10 s e conferir em `/admin/visitas`.
