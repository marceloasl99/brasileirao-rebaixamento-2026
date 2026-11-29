# Simulador de Rebaixamento — Brasileirão 2026

![Brasileirão 2026](https://img.shields.io/badge/Brasileir%C3%A3o-2026-green?style=for-the-badge)
![Atualizado](https://img.shields.io/badge/Atualizado-29%2F11%2F2026-blue?style=for-the-badge)
![Monte Carlo](https://img.shields.io/badge/Monte%20Carlo-20.000x-orange?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-brightgreen?style=for-the-badge&logo=github)

> **Aplicação:** [marceloasl99.github.io/brasileirao-rebaixamento-2026](https://marceloasl99.github.io/brasileirao-rebaixamento-2026/)

Simulador interativo, autocontido em `index.html`, para acompanhar a reta final do Campeonato Brasileiro Série A de 2026. A página combina tabela de classificação, placares, palpites de resultados e projeções estatísticas calculadas no navegador.

## Situação e resultados

Resultados atualizados até **28/11/2026**. A 36ª rodada está completa; quatro jogos da 37ª rodada foram disputados. Restam **16 partidas** para o simulador: seis da 37ª rodada e dez da 38ª.

### 36ª rodada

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

### 37ª rodada — jogos concluídos

| Data | Mandante | Placar | Visitante |
| :---: | :--- | :---: | :--- |
| 24/11 | Chapecoense | 3 x 0 | Palmeiras |
| 26/11 | São Paulo | 3 x 1 | Remo |
| 27/11 | Fluminense | 0 x 1 | Cruzeiro |
| 28/11 | Botafogo | 1 x 2 | Bahia |

### Jogos restantes no simulador

| Rodada | Data | Mandante | Visitante |
| :---: | :---: | :--- | :--- |
| 37ª | 29/11 | Atlético-MG | Vasco |
| 37ª | 29/11 | Corinthians | Grêmio |
| 37ª | 29/11 | Coritiba | Flamengo |
| 37ª | 29/11 | Internacional | Bragantino |
| 37ª | 29/11 | Mirassol | Athletico-PR |
| 37ª | 29/11 | Vitória | Santos |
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

Os placares exibidos na página incluem **35 jogos selecionados** das rodadas finais e anteriores, organizados por filtros de luta contra o Z4, G4 e jogos marcantes. Os resultados alimentam a visualização; os cálculos da classificação projetada e das probabilidades continuam sendo executados pelo simulador.

## Recursos

- Simulação Monte Carlo com 20.000 cenários e modelo de gols baseado em Poisson.
- Palpites de mandante, empate ou visitante para as partidas ainda não disputadas.
- Tabela projetada recalculada conforme os palpites escolhidos.
- Abas de probabilidade para rebaixamento, Libertadores e Sul-Americana.
- Cenários rápidos e placares encerrados com autores de gols e filtros.
- Temas claro e escuro, navegação por teclado e layout responsivo para celular, tablet e desktop.
- Implementação em HTML, CSS e JavaScript sem frameworks ou dependências externas.

## Executar localmente

Abra `index.html` diretamente no navegador ou execute um servidor HTTP simples:

```bash
python -m http.server 8000
```

Depois, acesse <http://localhost:8000>.

## Estrutura do repositório

- `index.html` — aplicação, estilos, dados dos jogos e simulador.
- `favicon.svg` — ícone da página.
- `og-image.svg` — imagem para compartilhamento social.
- `robots.txt` e `sitemap.xml` — instruções e mapa para mecanismos de busca.
- `llms.txt` — resumo do projeto para ferramentas de IA.
- `google326007ea2e30812d.html` — verificação do Google Search Console.

## Publicação

O site é publicado pelo GitHub Pages em [marceloasl99.github.io/brasileirao-rebaixamento-2026](https://marceloasl99.github.io/brasileirao-rebaixamento-2026/). Atualizações enviadas ao branch `main` são publicadas pelo fluxo configurado no repositório.

## Fontes

- [Tabela e calendário do Campeonato Brasileiro — CBF](https://www.cbf.com.br/futebol-brasileiro/tabelas/campeonato-brasileiro/serie-a/2026)
- [Resultados do Brasileirão — ESPN](https://www.espn.com.br/futebol/resultados/)
