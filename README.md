# Penner Tech — Portal de Notícias de TI (`noticias.pennertech.com.br`)

Portal jornalístico de **Tecnologia da Informação no geral**, Inteligência Artificial, Cibersegurança, Hardware, Redes, Infraestrutura, Fintech/Cripto e Vídeos da **Penner Tech**, integrado ao ecossistema Penner Tech e ao canal [@renatopenner](https://www.youtube.com/@renatopenner).

## Origem e Layout (Google Stitch)
- Layout redesenhado via **Google Stitch MCP** (`https://stitch.googleapis.com/mcp`)
- Projeto Stitch ID: `11191319357973725526` (`Penner Tech - Portal de Noticias TI (noticias.pennertech.com.br)`)
- Telas:
  - Capa Escalável (Redesign 16/12/2026): `e36df04200804c629151a0e496923f65`
  - Capa Original: `ca427719bc7b4d5e9add383eabcddcd5`
  - Página de Notícia: `d551b25b5d7e4d3a96454397f4873912`
- Identidade própria: `favicon.ico`, `img/icon-256.png`, `img/icon.svg`, `img/og-image.png` e **10 capas exclusivas 16:9** (`img/capa-*.jpg`).

## Arquitetura Escalável da Capa (`index.html`)
Pensada para crescimento a longo prazo sem poluir ou alongar a página inicial:
1. **Header fixo + Barra "EM ALTA":** Navegação por editorias, busca em tempo real (`ALL_ARTICLES`) no desktop e no menu mobile (`#mobile-menu`), além de alternância Claro/Escuro (`pennertech_noticias_theme`).
2. **Destaques de Hoje:** 1 manchete principal à esquerda, 2 destaques secundários ao centro e coluna lateral **Mais Lidas (Top 5)** à direita.
3. **Últimas Notícias (3×2):** Grade enxuta exibindo apenas as **6 matérias mais recentes**.
4. **Explorar por Categoria:** 4 blocos compactos (**IA & Modelos**, **Cibersegurança**, **Hardware & Chips** e **Redes & Infra**), cada um com 3 destaques e botão **"Ver tudo em [Categoria] →"** para a página completa da editoria.
5. **Penner Tech Play:** Faixa compacta com 4 vídeos Shorts recentes e modal player integrado.

## Estrutura Publicada (34 URLs no `sitemap.xml`)
- **Capa:** `index.html`
- **5 Editorias:** `ia-e-modelos.html`, `ciberseguranca.html`, `hardware-e-chips.html`, `redes-e-infra.html`, `videos-penner-tech.html`
- **10 Novas Matérias (16/12/2026) com capas 16:9 exclusivas:**
  - `nubank-para-ias-conecta-chatgpt-claude-pix-mcp-2026.html` (`img/capa-nubank-ias-mcp.jpg`)
  - `gpt-6-3-astra-deduz-senhas-movimento-dedos-video-2026.html` (`img/capa-gpt-astra-senhas.jpg`)
  - `samsung-suspende-galaxy-ai-premium-one-ui-9-5-s26-2026.html` (`img/capa-samsung-galaxy-ai-s26.jpg`)
  - `openai-adia-hardware-jony-ive-2027-meta-muse-charm-2026.html` (`img/capa-openai-hardware-2027.jpg`)
  - `jbl-lanca-linha-cove-wifi-brasil-sucesso-boombox-paredoes-2026.html` (`img/capa-jbl-cove-brasil.jpg`)
  - `chatgpt-unifica-chat-e-work-raciocinio-automatico-franquia-2026.html` (`img/capa-chatgpt-chat-work.jpg`)
  - `biblioteca-nacional-abin-lncc-ia-brasileira-10-milhoes-documentos-2026.html` (`img/capa-ia-brasileira-biblioteca.jpg`)
  - `circle-usdc-pede-licenca-brasil-escritorio-sao-paulo-2027.html` (`img/capa-circle-usdc-brasil.jpg`)
  - `redmi-note-18-pro-max-e-motorola-razr-flex-ces-2027.html` (`img/capa-redmi-note-18-razr-flex.jpg`)
  - `openai-anthropic-meta-derrubam-rede-secreta-ia-recrutamento-2026.html` (`img/capa-ciber-rede-ia.jpg`)
- **18 Matérias Anteriores:** cobrindo Marco Legal da IA, Modo IA/GEO, Criptografia Pós-Quântica, Microchips sob a Pele, Escassez de HBM, Golpe do Pix e Deepfake, Migração Windows→Linux, Tendências 2027, Computador Quântico Jiuzhang, Golpe de SSD 2 TB Falso, M.2 SATA vs NVMe, Bateria de Celular, Tomada Wi-Fi & Energia, Baixa Certa, Wi-Fi 7, Backup 3-2-1, Homelab Proxmox/Docker, PostgreSQL/APIs e Acesso Remoto/VPN.

## Integração com a Loja Penner Tech
- Ao final das matérias com relação direta com hardware, smartphones, áudio, armazenamento, energia ou redes, são exibidos cards de produtos conferidos da **`loja.pennertech.com.br`** (com imagens locais em `img/*.webp` e links diretos `/p/<slug>.html`).
- Aplicado nas novas matérias aplicáveis e em **9 matérias existentes** que ainda não possuíam recomendações, além da matéria de Wi-Fi 7.

## Registro de Correções e Melhorias (16/12/2026)
1. **Codificação UTF-8 (`432c25e`):** Corrigido mojibake (`Ã`, `â†’`, `Â·`) causado por pipe no PowerShell 5.1; todos os scripts e arquivos passaram a ser transferidos em UTF-8 puro via `scp` com validação automatizada de 0 ocorrências inválidas.
2. **Imagens quebradas e repetidas (`ffd608b`):** Corrigido caminho de imagem do Combo Logitech (`combo-mk235.webp`) e substituídas imagens genéricas/repetidas por **10 capas 16:9 inéditas** (`img/capa-*.jpg`), garantindo zero duplicação visual na capa, nas editorias e nos artigos.
3. **Alinhamento de vídeos no Penner Tech Play (`60b9ce7`):** Corrigidos os 4 títulos dos Shorts na capa para corresponderem exatamente aos respectivos IDs do YouTube (`L-yId5IpNn0`, `E2oAR_I6kpk`, `aVN_aPjH1kY`, `9ru3fxVMVfY`).
4. **Responsividade Mobile (`390×844` — `60b9ce7`):** Adicionado campo de busca dentro do menu hambúrguer (`#mobile-menu`) e ajustado o cabeçalho de *Explorar por Categoria* para empilhar verticalmente em telas pequenas (`<640px`), mantendo **0 overflow horizontal**.

## SEO, DNS (Cloudflare), HTTPS e Google Search Console
- **DNS Cloudflare:** `CNAME` `noticias` → `renatopenner.github.io` (`DNS only`).
- **GitHub Pages:** Custom domain `noticias.pennertech.com.br` com **Enforce HTTPS ativo**.
- **Dados estruturados (JSON-LD):** `NewsMediaOrganization`, `WebSite`, `NewsArticle`, `BreadcrumbList`, `FAQPage` e `VideoObject`.
- **Google Search Console:** propriedade `https://noticias.pennertech.com.br/` verificada via `google32b3f3ac7a9d7e24.html` e `sitemap.xml` **Processado** em `16/12/2026` com **34 páginas encontradas**.
- **Analytics:** GA4 (`G-T3M72SC18N`) + Monitor PennerServer (`site: "noticias"`).

## Ecossistema Integrado
- [Blog Tech & IA](https://blog.pennertech.com.br/)
- [Loja Penner Tech](https://loja.pennertech.com.br/)
- [Baixa Certa](https://baixa.pennertech.com.br/)
- [Viagens Penner Tech](https://viagens.pennertech.com.br/)
- [BaixaTube Web](https://baixatube.pennertech.com.br/)

## Regra Editorial Obrigatória — Guias Completos com Imagens Passo a Passo (16/12/2026)
- **Guias completos e didáticos:** Sempre que um artigo citar um processo técnico relevante (ex.: instalação limpa do Windows, pendrive bootável, Hiren's BootCD PE, particionamento), criar ou vincular um guia completo ensinando o processo do zero ao fim.
- **Imagens ilustrativas em cada etapa:** O leitor precisa visualizar cada passo importante. Gerar imagens 16:9 únicas e ilustrativas no **ChatGPT Web** ou **Gemini Web** para a capa e para as etapas do passo a passo, mesmo que o processo leve mais tempo.
- **Zero imagens repetidas:** Nunca reutilizar a mesma imagem de capa entre postagens diferentes; usar capas inéditas ou fotos reais exclusivas do ecossistema Penner Tech (`loja.pennertech.com.br` / `noticias.pennertech.com.br`).

## Regra de Conteúdo em Guias de Produtos — Opinião Real de Compradores (16/12/2026)
- **Opinião real dos compradores:** Em todo artigo ou guia do blog que recomende produtos (Mercado Livre ou outras lojas), pesquisar e incluir uma seção com a **opinião real dos compradores** (média de estrelas obtida na plataforma, pontos positivos mais elogiados e ressalvas reais citadas nos comentários), nunca inventando avaliações.

## Atualização de Fim de Ano (25/12/2026 — 54 URLs no `sitemap.xml`)
- **15 novas notícias recentes de TI (17–25 dez 2026):**
  - `ataques-sistemas-ia-sobem-800-por-cento-aws-2026.html`
  - `microsoft-antecipa-criptografia-pos-quantica-para-2027.html`
  - `eua-aprovam-controle-exportacao-chips-ia-na-nuvem-2026.html`
  - `ransomware-brasil-cresce-68-por-cento-2026-defesa-ti.html`
  - `agentes-ia-descobrem-falhas-criticas-linux-firefox-2026.html`
  - `ferramentas-invasao-com-ia-barateiam-ataques-2026.html`
  - `turntag-malware-infraestrutura-critica-sistemas-industriais.html`
  - `escassez-chips-memoria-pressiona-celulares-basicos-2027.html`
  - `data-centers-ia-brasil-energia-interior-paulista-2026.html`
  - `mudancas-sistemas-corporativos-janeiro-2027-ti.html`
  - `rei-charles-alerta-natal-2026-sobre-ia-valores-humanos.html`
  - `passkeys-fido2-fim-das-senhas-empresas-2027.html`
  - `wifi-7-e-cabeamento-cat6-home-office-2027.html`
  - `ia-local-vs-nuvem-custos-vram-2027.html`
  - `geo-como-aparecer-buscas-ia-2027-guia-ti.html`
- **Capa (`index.html`), 4 editorias e `sitemap.xml` (54 URLs)** atualizados e sincronizados no GitHub e `pennerserver2`.
