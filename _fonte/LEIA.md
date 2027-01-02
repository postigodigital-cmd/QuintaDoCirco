# Site final da Quinta do Circo

- Fonte: `base.html` (esboço aprovado, PT) + `traducoes.py` (EN, FR, ES e políticas de privacidade).
- Gerar: `python3 _fonte/gerar.py` → `index.html`, `en/`, `fr/`, `es/`, `img/`, `sitemap.xml`, `robots.txt`.
- Para mudar um texto: muda em `base.html` e a linha correspondente em `traducoes.py`; o gerador falha se algum texto PT deixar de existir.
- Domínio: quintadocirco.com (`CNAME` (repositório próprio postigodigital-cmd/QuintaDoCirco, GitHub Pages, desde 29/12)).
- Pré-visualização: https://demo.postigodigital.pt/quinta-do-circo-site/ (os links de partilha e o canonical já apontam para quintadocirco.com).

## Melhorias de 29/12 (vindas dos modelos, `_modelo/DESIGN.md` §8)
- Ouvir a página (voz do próprio aparelho) e Parar o movimento, em cima da fotografia, à esquerda.
- Botão de contacto (WhatsApp, Ligar, Email, Como chegar); no telemóvel só aparece depois dos botões da capa.
- Estimativa no pedido de reserva (noites × preço por hóspedes + limpeza + animal), com a estadia mínima; segue no email/WhatsApp.
- Velocidade: fotografia do topo pedida primeiro e recortada para telemóvel, JPEG progressivo, logótipo pequeno, 2.ª foto do topo e fundo da Bouça carregados depois. Lighthouse telemóvel 92 (antes 77), computador 99; acessibilidade 100.
- Fora, de propósito: instalar no telemóvel e notificações (não é sítio a que se volte muitas vezes), avisos e calendário de eventos.

## Contador de visitas (janeiro de 2027)
- Cloudflare Web Analytics em todas as páginas, sem cookies. O código está em `VISITAS`, no `gerar.py`; o texto está na política de privacidade das 4 línguas.
- Os números veem-se no painel da Cloudflare. Não entram no ficheiro semanal do Demos, que é público.
