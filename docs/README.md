# Documentação e plano do Vibecoin

Site de cripto e finanças, irmão do Respawnou: mesma stack, mesma hospedagem, mesmo robô. **Leia só este arquivo ao começar:** ele
diz o que falta. O que já foi feito está em [historico.md](historico.md) (só consulta) e o porquê das escolhas em [decisoes.md](decisoes.md).

## Status

**Versão 1: 5 de 8 metas prontas.** Previsão: 17/01/2027 para a parte que depende de nós. A resposta do AdSense depende do Google.

| Meta da versão 1 | Status |
|---|---|
| Site, robô de notícias e painel no ar | ✅ |
| Cotações, com texto próprio nas 20 páginas | ✅ |
| Ferramentas: conversor, calculadora de IR, simulador e comparador | ✅ |
| Visitas, Google Analytics e Search Console | ✅ |
| 12 guias | ✅ |
| Taxas do comparador reconferidas | ⏳ |
| Preparo e pedido do AdSense | ⏳ |
| Menus do painel juntados | ⏳ |

Legenda: ✅ feito · 🔄 em andamento · ⏳ falta

## Próximos passos

1. Reconferir as taxas do comparador nos sites oficiais; a última conferência foi em 14/11 (P)
2. Aplicar aqui o que a recusa do Respawnou ensinou: páginas finas fora do Google e menos notícias reescritas por dia (M)
3. Pedir o AdSense, depois de 2 e da leitura dos guias novos (P)
4. Juntar os menus do painel em 3: Painel, Matérias e Configuração, copiando o módulo do Respawnou (`respawnou/docs/admin-menus.md`) (M)

## Pendências suas

- **Guias novos:** ler os 3 no ar (blockchain, reserva de emergência, Drex). O do Drex manda conferir o status no site do Banco Central: se mudou, avise.
- **AdSense:** fazer o pedido na sua conta quando o Claude avisar que está pronto.

## Depois da versão 1

Congelado: só entra em Próximos passos quando as 8 metas estiverem prontas, ou se o dono trocar por algo da lista acima.

- Newsletter "Resumo diário", só com o AdSense ativo.
- Mídia kit em `/anuncie`, copiando o do CriaSite.
- Mais guias: como ler um gráfico de preço, renda fixa x cripto.
- Ferramentas para a pessoa voltar com frequência. NovaDAX no comparador.
- Matérias patrocinadas, Instagram e vídeos, copiando os módulos do Respawnou.

## Documentos

**Uso no dia a dia:** [arquitetura](arquitetura.md) · [banco de dados](banco-de-dados.md) · [ferramentas](ferramentas.md) · [cotações](cotacoes.md) ·
[robô](automacao.md) · [painel](admin.md) · [deploy na VPS](deploy-vps.md)

**Já executados (consulta):** [migração para a VPS](migracao-vps.md) · [deploy antigo](deploy-hostinger.md)

## Como atualizar este arquivo

- **Terminou uma tarefa:** apague a linha de Próximos passos, marque a meta no Status e escreva 1 ou 2 linhas no topo de
  [historico.md](historico.md). Não deixe tarefa pronta, nem relato do que foi feito, em Próximos passos.
- **Ideia nova:** vai para "Depois da versão 1", em uma linha. Não vira próximo passo nem plano enquanto a versão 1 não fechar.
- **Erro no ar ou pedido urgente do dono:** pode passar na frente.
- **Pendências suas:** só o que depende do dono e ainda vale. Pergunta com resposta recomendada segue a recomendada e não vira pendência.
- **Limites:** até 8 próximos passos, até 6 pendências, uma ou duas linhas cada. Detalhe vai no documento da área.
