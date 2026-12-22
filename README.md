<div align="center">

<img src="public/logo-512.png" width="96" alt="Logo do Vibecoin" />

# Vibecoin

**Cripto e finanças em reais, sem jargão.**

Notícias de criptomoedas, cotações em reais e ferramentas gratuitas — conversor, calculadora de
imposto de renda, simulador de aporte e comparador de corretoras — num site que se escreve sozinho.

[**vibecoin.com.br**](https://vibecoin.com.br)

</div>

> [!IMPORTANT]
> **Todos os direitos reservados.**
> O código está público apenas para leitura. Não é um projeto open source:
> não é permitido copiar, redistribuir, publicar outra versão do site nem reaproveitar o código, o
> visual ou os textos, no todo ou em parte. Veja [LICENSE](LICENSE).

![Página inicial do Vibecoin](docs/screenshots/home.webp)

## O que é

O Vibecoin é um site brasileiro sobre criptomoedas e finanças pessoais. Ele explica o que acontece no
mercado em português claro, mostra os preços em reais e oferece ferramentas que fazem a conta pelo
leitor. As notícias são produzidas por um pipeline editorial automático com IA, que lê as principais
fontes do mercado cripto, escreve em português e confere a qualidade antes de publicar.

## A proposta

Cripto ainda chega ao brasileiro em inglês, em dólar e cheia de promessa de lucro. O Vibecoin faz o
contrário: **português claro, valores em reais e nenhuma recomendação de compra**. As ferramentas
respondem às perguntas práticas (quanto vale, quanto pago de imposto, quanto teria hoje se tivesse
guardado um pouco por mês) e as notícias explicam o que mudou. O site se sustenta com anúncios, e por
isso cada página precisa ser útil por si só.

### Destaques

- **Robô editorial com IA** — coleta as principais fontes do mercado cripto, escolhe as pautas, junta
  veículos que cobrem o mesmo assunto, escreve com o Gemini e passa por uma checagem de qualidade com
  até 3 tentativas de correção: tamanho, intertítulos, links só de uma lista permitida, números que
  precisam existir nas fontes e **nenhuma frase de recomendação ou promessa de lucro**.
- **Painel `/admin`** — editar, pré-visualizar e publicar matérias (inclusive escritas à mão, com envio
  de imagens), controlar a fila de pautas e as fontes, rodar o robô sob demanda e ver o histórico.
- **Ferramentas que fazem a conta** — conversor cripto ↔ reais, calculadora de IR (isenção de
  R$ 35 mil e alíquotas progressivas), simulador de aporte mensal com gráfico e comparador de
  corretoras. Tudo no navegador, sem cadastro.
- **Cotações em reais** — tabela de mercado com variação em 24 h e 7 dias, minigráficos e uma
  página por moeda ligada às notícias que a citam.
- **Design próprio "Dia e Noite"** — topo escuro com cara de terminal (roxo-noite e lima) e corpo
  claro para leitura confortável; escolhido entre 16 protótipos. Responsivo de 375 px a telas largas.
- **Responsável por padrão** — aviso de risco em toda matéria e ferramenta, nenhuma previsão de
  preço, fontes sempre creditadas e alta/queda indicadas por seta, não só por cor.
- **SEO e monetização prontos** — SSR, dados estruturados, sitemap e RSS dinâmicos, páginas vazias
  fora do índice, AdSense com Modo de Consentimento v2 ligado por uma única variável.

## Telas

| Matéria | Celular | Simulador de aporte |
|---|---|---|
| ![Página de matéria](docs/screenshots/materia.webp) | ![Home no celular](docs/screenshots/celular.webp) | ![Simulador de aporte](docs/screenshots/simulador.webp) |

<sub>As telas usam dados de exemplo (preços e notícias fictícios).</sub>

## Stack

| Camada | Tecnologia |
|---|---|
| Frontend | React 19, React Router 8 (modo framework, SSR), Tailwind CSS 4, TypeScript |
| Servidor | Node.js, Express 5 |
| Banco | MariaDB (`mysql2`), migrations SQL versionadas e aplicadas no início do app |
| Dados de mercado | CoinGecko (cotações e histórico), alternative.me (medo e ganância) |
| Mídia | `sharp` (imagens convertidas para WebP e servidas pelo próprio site) |
| IA | Google Gemini |
| Hospedagem | VPS própria com Coolify (Docker), MariaDB e tarefas agendadas, deploy automático a cada push |

## Decisões técnicas

O registro completo está em [`docs/decisoes.md`](docs/decisoes.md). Alguns exemplos:

- **Uma camada de dados, duas fontes.** As páginas não sabem se os dados vêm do MySQL ou dos dados
  de exemplo, o que permite construir o frontend inteiro antes do banco.
- **Ferramenta sem dados não aparece.** Conversor, simulador e comparador só entram no menu, na home e
  no sitemap quando têm cotações, histórico e corretoras de verdade.
- **Regra fiscal com data.** A calculadora de IR mostra quando a regra foi conferida pela última vez —
  lei muda, e o leitor precisa saber até quando a conta vale.
- **Nada de formulário de enfeite.** A newsletter do protótipo só entra quando existir o serviço de
  e-mail; até lá, o rodapé oferece o RSS.
- **Fontes escolhidas com critério.** O robô lê veículos internacionais e a Agência Brasil (licença
  CC BY); não reescreve sites brasileiros concorrentes e, quando um site bloqueia robôs, usa só o texto
  que ele mesmo publica no RSS — nada de se passar por navegador.
- **Jobs em segundo plano por causa da CDN.** Na primeira hospedagem, a CDN cortava requisições acima de ~55 s e
  escrever uma matéria pode levar mais: as rotas respondem na hora e o resultado fica no banco.
- **Cotações sem depender de API na hora da visita.** Um job grava preços, histórico e panorama do
  mercado no banco a cada 15 minutos, dentro do limite gratuito da CoinGecko; se uma fonte cair, o site
  mostra o último valor. O simulador guarda cada fechamento mensal e ganha histórico com o tempo.

## Documentação

A pasta [`docs/`](docs/README.md) tem o status do projeto e os detalhes de cada parte:
[arquitetura](docs/arquitetura.md) · [banco de dados](docs/banco-de-dados.md) ·
[cotações](docs/cotacoes.md) · [ferramentas](docs/ferramentas.md) · [robô](docs/automacao.md) ·
[painel](docs/admin.md) · [deploy](docs/deploy-vps.md) · [decisões](docs/decisoes.md)

## Licença

© 2026 Vibecoin. **Todos os direitos reservados.** Este repositório é público só para leitura.
Nenhuma licença de uso, cópia, modificação ou distribuição é concedida. Marcas e nomes de
criptomoedas, empresas e projetos citados pertencem aos seus donos. Detalhes em [LICENSE](LICENSE).
