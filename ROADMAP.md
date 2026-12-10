# Roadmap · Rooster Fighter Brasil · roosterfighterbrasil.com.br

Guia de fã em português de Rooster Fighter: onde assistir, onde continuar no mangá e a 2ª temporada. O index.html vem da conversa que monta o site e chega ao GitHub por upload. Padrões dos sites: PADRAO.md no repositório Bolaoloteca.

Atualizado em 09/12/2026.

## Feito
- [x] Notificações (10/12): sino no topo; novidade da série é mandada à mão pelo aviso.json
- [x] Site no ar com domínio próprio e HTTPS (09/12, 22h16)
- [x] Arquivos do padrão (09/12): favicon.ico, favicon.svg, favicon-32, ícone da Tela de Início, ícones 192/512 e maskable, manifest, robots.txt, sitemap.xml, verificação do Search Console, página de Privacidade e 404 no visual do site (axe sem violação)
- [x] Search Console verificado pelo arquivo HTML e sitemap enviado (09/12)
- [x] Identidade visual (09/12): logo próprio de site de fã (marcas de garra, a do meio em gema), sem logo nem personagem oficial; ícones novos nos arquivos da raiz; imagem de compartilhamento pronta em /og.png (1200×630); guia em PDF e arquivos no Drive › DESENVOLVEDOR › SITES › Rooster Fighter Brasil
- [x] **Versão 1.0 (10/12/2026): lançamento público.** O número da versão fica no rodapé; mudança grande daqui pra frente vira 1.1, 1.2…

## Próximos (em ordem): na próxima versão do index.html
- [ ] Cabeçalho: trocar os ícones embutidos pelos arquivos (`/favicon.ico`, `/favicon.svg`, `/favicon-32.png`, `/apple-touch-icon.png`) e incluir `<link rel="manifest" href="/manifest.webmanifest">`
- [ ] Meta tags da imagem de compartilhamento apontando para `/og.png` (a imagem já está no repositório), twitter:card e JSON-LD (WebSite)
- [ ] Logo no cabeçalho: o símbolo novo está em `/favicon.svg` (ver o guia no Drive)
- [ ] Link "Ir para o conteúdo" no começo do body e `id="conteudo"` no `<main>`
- [ ] Link "Privacidade" no rodapé, apontando para `/privacidade/`
- [ ] Seções que abrem e fecham (secoes.js, ver PADRAO.md)
- [ ] Modo escuro por botão, com o claro como padrão (como todos os sites)

## Depois
- [ ] Hospedar as fontes no próprio site (hoje vêm do jsDelivr)
- [ ] Links de afiliado na conta única dos sites, quando o Vila decidir

## Checklist de toda mudança
- O rodapé do próximo index.html precisa manter "Versão 1.0 · 10/12/2026" (ou a versão nova).
- Upload novo do index.html: conferir antes se ele já traz os itens de "Próximos"; não apagar os outros arquivos do repositório.
- Conferir em tela de celular e sem erro no console.
- Se o site passar a guardar algo no navegador ou a usar outro serviço, atualizar a Privacidade (fonte/sites/paginas_apoio.py no repositório Bolaoloteca).
- Marcar aqui o que foi feito.
