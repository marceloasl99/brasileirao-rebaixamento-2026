# Simulador de Rebaixamento — Brasileirão 2026

![Brasileirão 2026](https://img.shields.io/badge/Brasileir%C3%A3o-2026-green?style=for-the-badge)
![Dados até 29/11/2026](https://img.shields.io/badge/Dados-29%2F11%2F2026-blue?style=for-the-badge)
![Simulação Monte Carlo](https://img.shields.io/badge/Monte%20Carlo-20.000%20cen%C3%A1rios-orange?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/Publica%C3%A7%C3%A3o-GitHub%20Pages-brightgreen?style=for-the-badge&logo=github)

> **Aplicação publicada:** [marceloasl99.github.io/brasileirao-rebaixamento-2026](https://marceloasl99.github.io/brasileirao-rebaixamento-2026/)

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Situação dos jogos](#situação-dos-jogos)
- [O que a aplicação oferece](#o-que-a-aplicação-oferece)
- [Como usar](#como-usar)
- [Como o simulador calcula os cenários](#como-o-simulador-calcula-os-cenários)
- [Premissas e limitações](#premissas-e-limitações)
- [Dados e manutenção](#dados-e-manutenção)
- [Como executar localmente](#como-executar-localmente)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Tecnologias e publicação](#tecnologias-e-publicação)
- [Acessibilidade, responsividade e metadados](#acessibilidade-responsividade-e-metadados)
- [Fontes](#fontes)

## Sobre o projeto

Este repositório contém um simulador interativo para acompanhar a reta final do Campeonato Brasileiro Série A de 2026, com foco na disputa contra o rebaixamento. A aplicação também permite explorar cenários de classificação para Libertadores e Sul-Americana.

O site é uma página única e autocontida: a interface, os estilos, os dados usados pelo modelo e o código de simulação estão em [`index.html`](index.html). Não há servidor de aplicação, banco de dados, API de resultados ou dependências de JavaScript carregadas de terceiros. A tabela, os filtros e os resultados são renderizados no próprio navegador.

**Importante:** trata-se de uma ferramenta de exploração de cenários, não de uma fonte oficial de probabilidades ou de uma previsão garantida. Resultados, parâmetros e calendário são dados estáticos mantidos no repositório e precisam ser atualizados manualmente.

## Situação dos jogos

O conjunto de resultados registrado nesta versão vai até **29/11/2026**. As rodadas 36 e 37 estão completas. O simulador apresenta **10 partidas ainda abertas para palpites**, todas da 38ª rodada.

### Resultados da 36ª rodada

| Data | Mandante | Placar | Visitante |
| :---: | :--- | :---: | :--- |
| 21/11 | Chapecoense | 1 x 2 | Cruzeiro |
| 21/11 | Bahia | 0 x 1 | Coritiba |
| 21/11 | Palmeiras | 1 x 1 | Flamengo |
| 22/11 | Bragantino | 1 x 0 | Vasco |
| 22/11 | Fluminense | 1 x 0 | Mirassol |
| 22/11 | Athletico-PR | 4 x 2 | Remo |
| 23/11 | Internacional | 2 x 5 | Vitória |
| 23/11 | Botafogo | 1 x 1 | São Paulo |
| 23/11 | Santos | 0 x 2 | Grêmio |
| 25/11 | Atlético-MG | 1 x 1 | Corinthians |

### Resultados da 37ª rodada

| Data | Mandante | Placar | Visitante |
| :---: | :--- | :---: | :--- |
| 24/11 | Chapecoense | 3 x 0 | Palmeiras |
| 26/11 | São Paulo | 3 x 1 | Remo |
| 27/11 | Fluminense | 0 x 1 | Cruzeiro |
| 28/11 | Botafogo | 1 x 2 | Bahia |
| 29/11 | Atlético-MG | 0 x 2 | Vasco |
| 29/11 | Corinthians | 3 x 1 | Grêmio |
| 29/11 | Coritiba | 2 x 2 | Flamengo |
| 29/11 | Internacional | 1 x 0 | Bragantino |
| 29/11 | Mirassol | 3 x 0 | Athletico-PR |
| 29/11 | Vitória | 2 x 3 | Santos |

### Jogos abertos na aplicação

| Rodada | Data | Mandante | Visitante |
| :---: | :---: | :--- | :--- |
| 38ª | 02/12 | Athletico-PR | São Paulo |
| 38ª | 02/12 | Cruzeiro | Internacional |
| 38ª | 02/12 | Flamengo | Chapecoense |
| 38ª | 02/12 | Grêmio | Mirassol |
| 38ª | 02/12 | Palmeiras | Coritiba |
| 38ª | 02/12 | Bragantino | Fluminense |
| 38ª | 02/12 | Remo | Corinthians |
| 38ª | 02/12 | Santos | Botafogo |
| 38ª | 02/12 | Vasco | Vitória |
| 38ª | 02/12 | Bahia | Atlético-MG |

O painel de placares encerrados exibe **41 jogos selecionados** das rodadas finais e de rodadas anteriores. Esse painel é um arquivo visual com filtros e detalhes dos gols; não é uma lista completa de todas as partidas da temporada.

## O que a aplicação oferece

- **Tabela de classificação:** mostra os clubes ordenados pela pontuação atual ou pelo cenário simples produzido pelos palpites selecionados.
- **Palpites por partida:** permite marcar vitória do mandante (`1`), empate (`X`) ou vitória do visitante (`2`) nos jogos abertos.
- **Probabilidades por zona:** exibe estimativas de terminar no Z4 (17º–20º), no G6 usado pela aplicação para Libertadores (1º–6º) ou na faixa da Sul-Americana (7º–12º).
- **Simulação Monte Carlo:** gera 20.000 temporadas virtuais ao abrir a página ou ao acionar o botão de simulação. Os botões de cenários rápidos executam 15.000 iterações.
- **Cenários rápidos:** fixa resultados para Corinthians, Internacional ou Grêmio, define vitória de todos os mandantes, ou sorteia um resultado por partida ponderado pelas probabilidades 1/X/2 calculadas pelo modelo.
- **Arquivo de placares:** apresenta jogos encerrados, estádio, placar, autores e minutos dos gols quando esses detalhes foram cadastrados. Filtros organizam os jogos por todos, luta contra o Z4, G4/título e partidas marcantes.
- **Tema claro/escuro:** a preferência é salva no `localStorage` do navegador.
- **Interface adaptável:** inclui layout para celular, tablet e desktop; os controles de palpites têm áreas de toque maiores em telas estreitas.

## Como usar

1. Abra a aplicação publicada ou execute-a localmente.
2. Consulte os cartões de risco ou escolha uma das abas de competição.
3. Na lista de jogos restantes, selecione `1`, `X` ou `2` para fixar o desfecho desejado. A tabela de cenário é atualizada com incrementos simplificados.
4. Pressione **Simular Monte Carlo (20.000x)** para gerar novas temporadas virtuais considerando os palpites fixados. A simulação também roda automaticamente ao carregar a página.
5. Use **Zerar Palpites** para apagar as escolhas e retornar aos valores de referência configurados no código.
6. Se preferir, use um dos cenários rápidos para preencher vários palpites de uma vez.

Os cenários rápidos são atalhos de seleção; depois de usá-los, ainda é possível alterar os palpites individualmente. A ação de zerar apaga todas as escolhas existentes.

## Como o simulador calcula os cenários

O modelo e seus dados são implementados no JavaScript de `index.html`. O fluxo geral é:

### 1. Parâmetros de cada time

O vetor `RAW_TEAMS` contém, para os 20 clubes, pontos, partidas, vitórias, empates, derrotas, gols pró, gols contra, uma estimativa-base de risco e coeficientes internos de ataque (`att`) e defesa (`def`). Esses valores são inseridos manualmente no código; a página não consulta uma API para buscá-los.

### 2. Probabilidades 1/X/2

Para cada jogo aberto, o programa calcula uma média de gols esperados para mandante (`lh`) e visitante (`la`):

```text
lh = LEAGUE_AVG × exp(ataque_mandante + defesa_visitante + HOME_ADV / 2)
la = LEAGUE_AVG × exp(ataque_visitante + defesa_mandante - HOME_ADV / 2)
```

Na implementação atual, `LEAGUE_AVG = 1.33` e `HOME_ADV = 0.18`. Com essas médias, calcula as probabilidades de cada placar de 0 a 8 gols por equipe usando a distribuição de Poisson. Multiplica as probabilidades dos gols das duas equipes, soma os placares que representam vitória do mandante, empate e vitória do visitante e normaliza os três resultados. Os percentuais apresentados nos botões são arredondados.

Os dois números de gols são amostrados como distribuições de Poisson independentes. Apesar de algumas descrições antigas da interface usarem o termo “Poisson bivariada”, o código não implementa uma distribuição bivariada com correlação entre os gols.

### 3. Temporadas virtuais

Em cada iteração da simulação, o programa percorre todos os jogos restantes:

- Se o jogo não tem palpite fixado, sorteia os gols de cada clube por um algoritmo de Poisson (método de Knuth), usando `lh` e `la`.
- Se há um palpite fixado, o simulador representa o resultado por um placar padrão: `1` vira 1–0, `X` vira 1–1 e `2` vira 0–1. O palpite fixa o vencedor/empate, não um placar exato escolhido pelo usuário.
- Atualiza pontos, vitórias, gols pró e gols contra de cada equipe.

Ao fim da temporada simulada, os clubes são ordenados por pontos, vitórias, saldo de gols e gols pró. A aplicação conta quantas vezes cada equipe termina em cada zona e divide a contagem pelo número de iterações para exibir uma porcentagem.

### 4. Posições contabilizadas

- **Z4 / rebaixamento:** quatro últimas posições, 17º ao 20º.
- **Libertadores:** seis primeiras posições, 1º ao 6º.
- **Sul-Americana:** posições 7º ao 12º.

Essas faixas são as regras configuradas pelo simulador para suas visualizações. Elas não são uma confirmação de vagas oficiais da competição.

### 5. Tabela de cenário dos palpites

A tabela ao lado é atualizada imediatamente conforme os palpites são selecionados. Como o palpite contém apenas o resultado 1/X/2, essa prévia usa um gol representativo (1–0, 1–1 ou 0–1); não tenta adivinhar o placar final. A simulação Monte Carlo, por sua vez, sorteia placares inteiros para os jogos não fixados.

## Premissas e limitações

Leia estas ressalvas antes de interpretar os percentuais:

- **Não é uma previsão oficial.** O risco-base, os coeficientes ofensivos/defensivos e a média de gols são parâmetros estáticos calibrados para a aplicação. Os números não são fornecidos ou validados pela CBF.
- **Não atualiza resultados automaticamente.** A lista de partidas concluídas, os números dos times e o calendário precisam ser mantidos manualmente em `index.html`.
- **Resultados anteriores entram como totais agregados.** A simulação parte dos pontos, vitórias e gols já cadastrados para cada time; ela não reprocessa cada partida anterior individualmente.
- **Os palpites fixam apenas o sinal do resultado.** Para os cálculos de uma partida fixada, todo triunfo vira 1–0, todo empate 1–1 e toda derrota 0–1. Isso simplifica gols pró, gols contra e saldo.
- **O desempate é parcial.** A ordenação implementada considera pontos, vitórias, saldo de gols e gols pró. Não aplica confronto direto, cartões ou sorteio em empates persistentes.
- **A estimativa muda entre simulações.** Os gols são sorteados com `Math.random()`; execuções diferentes podem produzir percentuais um pouco diferentes. Mais iterações podem reduzir variação amostral, mas não corrigem limitações dos dados ou das premissas.
- **As estatísticas iniciais exibidas são valores cadastrados.** Ao abrir a página, os cartões começam pelos valores `baselineRisk`; a simulação automática os substitui após sua execução. O botão de zerar retorna aos valores-base, não calcula uma nova temporada.

O modelo serve para comparar cenários sob as premissas acima, não para aconselhamento de apostas nem para prever com certeza os resultados reais.

## Dados e manutenção

Os principais dados ficam em `index.html`:

- `RAW_TEAMS`: estatísticas e parâmetros dos clubes.
- `COMPLETED_MATCHES_34R`: jogos encerrados usados no painel de placares, com data, estádio, resultado, classificações para filtros e, quando cadastrados, autores/minutos dos gols.
- `FIXTURES_LIST`: partidas abertas que recebem palpites e entram nas simulações.
- `LEAGUE_AVG` e `HOME_ADV`: parâmetros usados no cálculo das médias de gols.
- `baselineRisk`: valores-base exibidos antes da primeira simulação e depois de zerar os palpites.

Ao atualizar uma rodada, confira conjuntamente os resultados, os jogos a remover de `FIXTURES_LIST`, o calendário futuro e as contagens fixas dos filtros da interface. Atualize também a data e os resultados deste README. Os parâmetros dos clubes e as regras do modelo não são recalculados automaticamente a partir dos placares novos.

## Como executar localmente

Não há processo de build nem instalação de pacotes. É possível abrir `index.html` diretamente em um navegador. Para executar por HTTP, com Python instalado:

```bash
python -m http.server 8000
```

Abra <http://localhost:8000>. Para parar o servidor, use `Ctrl+C` no terminal em que ele foi iniciado.

## Estrutura do repositório

| Arquivo | Finalidade |
| :--- | :--- |
| `index.html` | Aplicação completa: conteúdo, metadados, CSS, dados e JavaScript do simulador. |
| `README.md` | Documentação do projeto, modelo, estado dos jogos e instruções de execução. |
| `favicon.svg` | Ícone da página. |
| `og-image.svg` | Imagem vetorial para pré-visualização de compartilhamentos. |
| `robots.txt` | Regras de rastreamento para mecanismos de busca. |
| `sitemap.xml` | Endereço canônico publicado para indexação. |
| `llms.txt` | Resumo do projeto destinado a ferramentas e mecanismos de IA. |
| `google326007ea2e30812d.html` | Arquivo de verificação do Google Search Console. |

## Tecnologias e publicação

A aplicação usa HTML5, CSS3 e JavaScript sem framework. As simulações usam `TypedArray` para os vetores numéricos de pontos, vitórias, gols e contagens, e são executadas no navegador. Não existe backend, armazenamento de contas ou serviço de resultados ao vivo.

O endereço publicado é [marceloasl99.github.io/brasileirao-rebaixamento-2026](https://marceloasl99.github.io/brasileirao-rebaixamento-2026/). O repositório está configurado para GitHub Pages; quando a origem de publicação está definida para o branch `main`, as alterações enviadas a esse branch atualizam o site.

## Acessibilidade, responsividade e metadados

- Link para pular diretamente ao conteúdo principal.
- Elementos semânticos, rótulos ARIA e estados acessíveis para abas, filtros e controles de palpite.
- Contornos `:focus-visible` para navegação por teclado.
- Tema claro/escuro com preferência salva localmente no navegador.
- Layout adaptado a celular, tablet e desktop; em telas estreitas, controles de palpite e botões recebem áreas de toque maiores e a tabela evita expansão horizontal.
- Respeito à preferência `prefers-reduced-motion` em animações relevantes.
- Metadados de título, descrição, canonical URL, Open Graph, Twitter Cards e dados estruturados JSON-LD.

## Fontes

- [Tabela e calendário do Campeonato Brasileiro Série A 2026 — CBF](https://www.cbf.com.br/futebol-brasileiro/tabelas/campeonato-brasileiro/serie-a/2026)
- [Resultados do Brasileirão — ESPN](https://www.espn.com.br/futebol/resultados/)
- [Resultados do Brasileirão em 29/11/2026 — ESPN](https://www.espn.com.br/futebol/resultados/_/data/20261129)
- [Resultados do Brasileirão Série A 2026 — VAVEL](https://www.vavel.com/br/data/brasileirao-serie-a/resultados/)
- [Resultados da 37ª rodada — ge](https://ge.globo.com/sp/futebol/brasileirao-serie-a/)
