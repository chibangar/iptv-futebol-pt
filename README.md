# FutebolTV — IPTV gratuita de canais de futebol em Portugal

App web autónoma (um único `index.html`) com canais de futebol gratuitos em Portugal: Sport TV+, Sport TV 1/2/5, DAZN 1, FIFA+, Eurosport 1/2, RTP 1, SIC, TVI, Porto Canal, Benfica TV, Sporting TV e A Bola TV.

## Como usar
- Abre `index.html` com duplo clique (ou usa o site publicado).
- Pesquisa, favoritos e modo escuro/claro incluídos.
- Canais marcados «pode exigir região/VPN» podem necessitar de VPN (geo-bloqueio).
- Podes importar playlists M3U externas (botão da pasta) — filtro «apenas futebol» ativo por omissão.

## Fonte
Streams de [iptv-org](https://github.com/iptv-org/iptv) (playlist de Portugal) e streams oficiais dos canais. Sem servidor, sem custos.

## Testes
`node _test.mjs` (suite de regressão com Chrome headless).