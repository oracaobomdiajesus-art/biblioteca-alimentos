# Biblioteca de Alimentos

Painel de atalhos para a Biblioteca de Alimentos. As fichas completas ficam no Notion e os arquivos no Google Drive. O site só guarda links e uma síntese curta de cada alimento, sem dados de pessoas.

- `public/index.html`: o painel (links e busca).
- `public/alimentos.js`: síntese das fichas (família, luz, onde plantar, colheita, nutrientes). Para mudar algo, mude primeiro no Notion e depois copie para cá.
- `public/estilo.css`: aparência, no mesmo estilo do Diretório Saúde Familiar.

Hospedagem: Cloudflare Workers (static assets), configurado em `wrangler.jsonc`. Sem comando de build: cada mudança enviada ao GitHub publica o site sozinho, depois de ligar o repositório no Cloudflare.
