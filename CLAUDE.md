# CLAUDE.md — Landing Page Web (Iron Frame)

## Objetivo

Criar um arquivo `index.html` **standalone e autocontido** nesta pasta. É uma landing page de conversão focada nos serviços de **desenvolvimento web** da Iron Frame (sites institucionais, landing pages e sistemas web). O único CTA é o WhatsApp. Não altere nada do site Next.js original.

---

## Entregável

Um único arquivo: `Landing Page web/index.html`

Não é uma rota do Next.js. É HTML puro, abrível diretamente no navegador ou hospedável em qualquer servidor estático.

---

## Stack do arquivo

- **HTML5** semântico
- **Tailwind CDN Play** (`https://cdn.tailwindcss.com`) — JIT, sem build
- **Google Fonts CDN** — Syne (700, 800) + DM Sans (400, 500, 600)
- **Lucide CDN** (`https://unpkg.com/lucide@latest/dist/umd/lucide.min.js`) para ícones via `<i data-lucide="nome"></i>` + `lucide.createIcons()` no final do body
- **SVG inline** para o ícone do WhatsApp (não está no Lucide)
- JavaScript mínimo no final do `<body>` para:
  - Montar os hrefs dos links WhatsApp via `encodeURIComponent`
  - Efeito de scroll no header (adiciona `backdrop-blur` quando rola)

---

## Identidade visual (extraída do site original)

### Cores
| Variável          | Valor        | Uso                        |
|-------------------|--------------|----------------------------|
| bg principal      | `#080f1e`    | Fundo de todas as seções   |
| surface           | `#0d1a2e`    | Cards, panels              |
| surface-2         | `#112240`    | Header do browser-mockup   |
| accent blue       | `#3b82f6`    | Cor primária               |
| accent blue light | `#60a5fa`    | Ícones, texto de destaque  |
| green (WhatsApp)  | `#16a34a`    | Todos os botões de CTA     |
| border sutil      | `rgba(255,255,255,0.05–0.10)` | Bordas de card |

### Gradiente de texto (classe `.text-gradient`)
```css
background: linear-gradient(135deg, #60a5fa, #a5b4fc, #38bdf8);
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
background-clip: text;
```

### Tipografia
- **Headings** (`h1`–`h6`): `font-family: 'Syne', sans-serif; font-weight: 700; line-height: 1.15; letter-spacing: -0.02em`
- **Body**: `font-family: 'DM Sans', system-ui, sans-serif`

### Efeitos reutilizáveis (CSS custom no `<style>`)
```css
.grid-bg {
  background-image:
    linear-gradient(rgba(59,130,246,0.1) 1px, transparent 1px),
    linear-gradient(90deg, rgba(59,130,246,0.1) 1px, transparent 1px);
  background-size: 60px 60px;
}
.card-hover {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.card-hover:hover {
  transform: translateY(-4px);
  box-shadow: 0 20px 40px rgba(0,0,0,0.4), 0 0 40px rgba(59,130,246,0.1);
}
.text-gradient { ... }
```

---

## WhatsApp

- **Número:** `5561999936690`
- **Mensagem genérica:** `Olá! Vim pelo site da Iron Frame e gostaria de saber mais sobre os serviços de desenvolvimento web.`
- Usar `data-msg="..."` nos links e montar o href via JS:
  ```js
  const WA = '5561999936690';
  document.querySelectorAll('.wa-link').forEach(el => {
    el.href = 'https://wa.me/' + WA + '?text=' + encodeURIComponent(el.dataset.msg);
  });
  ```
- Mensagens específicas por serviço (atribuir ao botão de cada bloco):
  - Site Institucional: `Olá! Tenho interesse no serviço de Site Institucional da Iron Frame.`
  - Landing Page: `Olá! Tenho interesse no serviço de Landing Page da Iron Frame.`
  - Sistema Web: `Olá! Tenho interesse no serviço de Sistema Web da Iron Frame.`

### SVG do WhatsApp (inline, usar em todos os botões verdes)
```html
<svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
  <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/>
  <path d="M12 0C5.373 0 0 5.373 0 12c0 2.125.555 4.118 1.524 5.847L0 24l6.302-1.505A11.945 11.945 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.894c-1.86 0-3.601-.507-5.092-1.387l-.363-.216-3.742.893.943-3.648-.237-.374A9.855 9.855 0 012.106 12C2.106 6.561 6.561 2.106 12 2.106S21.894 6.561 21.894 12 17.439 21.894 12 21.894z"/>
</svg>
```

---

## Estrutura de seções (ordem de cima para baixo)

### 1. Floating WhatsApp Button
- `position: fixed; bottom: 24px; right: 24px; z-index: 50`
- Botão verde com ícone WhatsApp + texto "Falar no WhatsApp"
- Mensagem genérica
- Hover: sobe 2px + sombra verde mais intensa

---

### 2. Header (sticky)
- `position: fixed; top: 0; z-index: 40`
- Fundo transparente inicialmente; adiciona `backdrop-blur + bg-[#080f1e]/90 + border-b` via JS ao rolar
- Esquerda: logo texto — `<span>IRON</span><span style="color:#60a5fa">FRAME</span>` em Syne bold
- Centro (desktop): links de ancora para as seções (`#servicos`, `#diferenciais`, `#como-funciona`, `#precos`)
- Direita: botão WhatsApp verde pequeno "Falar agora"

---

### 3. Hero (section `id="inicio"`)
- `min-height: 100vh`, centralizado verticalmente
- **Fundo:** `#080f1e` + glow azul central (`blur-[120px]`, `bg-blue-600/10`) + glow lateral direito + grade `.grid-bg opacity-20` + fade-out em baixo
- **Badge topo:** pílula com ponto verde pulsante + "Desenvolvimento Web Profissional"
- **H1:** `"Seu negócio merece <br> presença digital de verdade"` — `clamp(2.2rem, 3.8vw, 3.4rem)`, `font-weight: 800`; a palavra "presença digital" recebe `.text-gradient`
- **Subtítulo:** `"Criamos sites profissionais, landing pages e sistemas web para pequenas empresas. Com processo de engenharia, suporte contínuo e sem desaparecer depois da entrega."`
- **CTAs:**
  - Botão verde grande: ícone WhatsApp + "Falar no WhatsApp" (mensagem genérica)
  - Botão secundário: "Ver nossos serviços →" (âncora para `#servicos`)
- **Stats (3 itens):**
  - `< 2h` — Resposta em dias úteis
  - `7 dias` — Entrega de landing pages
  - `100%` — Código é seu para sempre
- **Coluna direita (desktop only):** 3 pílulas cards com ícone + título + subtítulo:
  - Checkmark + "Comprometimento total" / "Não desaparecemos"
  - Raio/Zap + "Alta performance" / "PageSpeed 90+"
  - Escudo + "Suporte contínuo" / "Sempre disponível"

---

### 4. Problema / Solução (section `id="problema"`)
- Fundo `#080f1e`
- Label badge: "O problema"
- H2: "Tecnologia não deveria ser um obstáculo para o seu negócio"
- Subtítulo: "Sabemos que gerenciar um site pode ser frustrante, caro e confuso. Por isso existimos."
- **Dois cards lado a lado (md:grid-cols-2):**

**Card esquerdo — vermelho (problemas):**
- Borda `border-red-500/10`, fundo `bg-red-950/5`
- Ícone X + título "A realidade de muitos negócios"
- Lista de 5 itens (cada um com ícone X pequeno):
  1. Contratar uma agência grande é caro demais e impessoal
  2. Freelancers somem depois de entregar o projeto
  3. Você não tem garantia de suporte quando algo dá errado
  4. Não tem tempo para aprender a mexer em sistemas
  5. Seu site parece desatualizado e afasta clientes

**Card direito — azul (soluções) — com glow sutil:**
- Borda `border-blue-500/20`, fundo `bg-blue-950/5`
- Ícone Check + título "Como a Iron Frame resolve isso"
- Lista de 5 itens (cada um com ícone Check azul):
  1. Preços justos com nível de qualidade profissional e processo real
  2. Um responsável fixo: sempre alguém disponível para o seu projeto
  3. Monitoramento, manutenção e suporte inclusos todo mês
  4. Você não precisa saber nada de tecnologia — cuidamos de tudo
  5. Sites modernos, rápidos e pensados para converter visitantes

- **Frase de posicionamento** (abaixo dos cards, centralizada):
  `"Tecnologia séria para negócios sérios."` — a parte "negócios sérios" em `.text-gradient font-bold`

---

### 5. Serviços (section `id="servicos"`)
- Fundo `#050d1a`
- Label badge: "Serviços"
- H2: `"O que entregamos em cada projeto"`
- Subtítulo: `"Não vendemos horas. Entregamos produtos completos — com processo definido, prazo claro e suporte incluso."`
- Três blocos separados por divisor horizontal, cada um com âncora de id.

#### Estrutura de cada bloco de serviço:
**Cabeçalho do serviço:**
- Ícone grande (56×56, fundo colorido, bordas arredondadas) + badge colorido + H3 + tagline colorida

**Grid 2 colunas (lg:grid-cols-2):**
- **Esquerda:** mockup CSS do browser + descrição + box "O que você recebe" (resultado e prazo)
- **Direita:** grade 2 colunas de deliverables (6 cards cada) + seção "Ideal para" (pílulas) + prazo + botão WhatsApp "Solicitar proposta"

---

#### Bloco 1 — Site Institucional (`id="institucional"`)
- Cor accent: azul (`border-blue-500/20`, `text-blue-400`, `bg-blue-600/10`)
- Badge: "Mais popular" (azul)
- Tagline: "A vitrine digital completa da sua empresa"
- Descrição: "Um site institucional bem feito transmite credibilidade antes mesmo de o cliente ligar. Construímos cada página com propósito: apresentar quem você é, o que faz e por que o cliente deve escolher você."
- Resultado: "Ao final, você recebe um site pronto para publicar, com todas as ferramentas integradas e documentação de acesso."
- Prazo: 7 a 14 dias úteis
- Preço: A partir de R$ 1.500 (setup) + R$ 149/mês (manutenção)

**Deliverables (6 cards):**
1. `layout` — Até 6 páginas — "Início, Sobre, Serviços, Portfólio, Contato + 1 personalizada"
2. `search` — SEO on-page — "Títulos, metatags, velocidade e estrutura para o Google indexar"
3. `message-square` — Formulário de contato — "Integrado ao seu e-mail e botão de WhatsApp fixo"
4. `bar-chart-2` — Analytics + Maps — "Google Analytics configurado e mapa do seu endereço"
5. `file-text` — Design responsivo — "Layout perfeito no celular, tablet e desktop"
6. `map-pin` — Auxílio na hospedagem — "Orientação na contratação do domínio e hospedagem — que ficam no seu nome"

**Ideal para:** Clínicas e consultórios · Escritórios de advocacia · Construtoras e imobiliárias · Salões e estúdios · Restaurantes e lojas

**Browser Mockup CSS — Site Institucional:**
```html
<!-- Browser chrome -->
<div style="background:#112240; padding:10px 16px; display:flex; align-items:center; gap:8px; border-bottom:1px solid rgba(255,255,255,0.05)">
  <!-- 3 dots: red/yellow/green -->
  <!-- URL bar com "seusite.com.br" -->
</div>
<!-- Content area -->
<div style="padding:16px">
  <!-- Navbar: logo bar + 4 link bars -->
  <!-- Hero block (bg-blue-600/10): 2 title bars + 2 CTA buttons -->
  <!-- 3-col features: 3 cards com icon + 2 text bars each -->
  <!-- Contact row: icon + 2 text bars + green button -->
</div>
```

---

#### Bloco 2 — Landing Page (`id="landing"`)
- Cor accent: verde (`border-green-500/20`, `text-green-400`, `bg-green-600/10`)
- Badge: "Alta conversão" (verde)
- Tagline: "Uma página com um único objetivo: converter"
- Descrição: "Cada elemento é pensado para conduzir o visitante a uma ação — preencher um formulário, ligar, comprar. Texto persuasivo, velocidade máxima e integração direta com suas campanhas de anúncio."
- Resultado: "Você recebe uma página publicada, conectada ao seu pixel de anúncio e com formulário ativo."
- Prazo: 3 a 7 dias úteis
- Preço: A partir de R$ 900 (setup) + R$ 99/mês (manutenção)

**Deliverables (6 cards):**
1. `mouse-pointer-click` — Copy estratégico — "Texto persuasivo escrito para converter — headline, benefícios e CTA"
2. `trending-up` — Integração com anúncios — "Pixel do Facebook e tag do Google Ads configurados e testados"
3. `gauge` — PageSpeed 90+ — "Carregamento rápido mesmo em conexões móveis lentas"
4. `mail` — Captura de leads — "Formulário integrado a e-mail marketing ou direto no WhatsApp"
5. `bar-chart-2` — Google Analytics — "Configurado e integrado — você acompanha acessos e conversões em tempo real"
6. `file-text` — Página de obrigado — "Confirmação de envio com próximo passo definido para o lead"

**Ideal para:** Campanhas no Google e Instagram · Lançamentos de produto ou serviço · Coaches e consultores · Profissionais autônomos

**Browser Mockup CSS — Landing Page:**
```html
<!-- URL bar com "oferta.seusite.com.br" -->
<!-- Hero grande centralizado (bg gradient green-900/30): title + subtitle + big CTA green -->
<!-- 3 social proof pills (border, rounded-full) -->
<!-- 3 bullet benefit rows (green dot + text bar) -->
<!-- Lead form box: 2 inputs + CTA button green -->
```

---

#### Bloco 3 — Sistema Web (`id="sistemas"`)
- Cor accent: roxo (`border-purple-500/20`, `text-purple-400`, `bg-purple-600/10`)
- Badge: "Sob medida" (roxo)
- Tagline: "Digitaliza processos que hoje vivem em planilha"
- Descrição: "Quando agendas de papel, planilhas e grupos de WhatsApp deixam de dar conta, é hora de um sistema. Desenvolvemos sob medida: do levantamento de requisitos até o treinamento da equipe."
- Resultado: "Você recebe um sistema funcional, com documentação, acesso administrativo e treinamento para toda a equipe."
- Prazo: 21 a 45 dias úteis
- Preço: Sob consulta (setup) + A partir de R$ 249/mês (manutenção)

**Deliverables (6 cards):**
1. `lock` — Login e permissões — "Cada usuário acessa apenas o que precisa — equipe, admin, clientes"
2. `users` — Cadastro de clientes — "Histórico completo de cada cliente, fornecedor ou parceiro"
3. `calendar-days` — Agendamentos ou pedidos — "Módulo de agenda, orçamentos ou fluxo de pedidos conforme o negócio"
4. `pie-chart` — Relatórios e dashboards — "Visão gerencial em tempo real: ocupação, receita, demanda"
5. `download` — Exportação de dados — "Gere PDFs e planilhas Excel com um clique para qualquer período"
6. `plug` — Integrações — "WhatsApp API, gateway de pagamento, Google Calendar e mais"

**Ideal para:** Pet shops e clínicas veterinárias · Clínicas de saúde e estética · Academias e estúdios · Oficinas e prestadores de serviço

**Browser Mockup CSS — Sistema Web:**
```html
<!-- URL bar com "sistema.seuapp.com.br" -->
<!-- Layout com sidebar (esquerda, estreita, ~40px) + área principal -->
<!-- Sidebar: 5 ícone-boxes empilhados (1º roxo, outros cinza) -->
<!-- Área principal: 3-col stats row + table com header + rows + mini bar chart -->
```

---

### 6. Diferenciais (section `id="diferenciais"`)
- Fundo `#080f1e`
- Label badge: "Por que a Iron Frame"
- H2: "O que nos torna diferentes"
- Subtítulo: "Tecnologia séria para negócios sérios. Processo estruturado, comunicação direta e compromisso do início ao fim."
- Grid 3 colunas (lg:grid-cols-3), 2 colunas no mobile (sm:grid-cols-2)
- Cada card: fundo `#0d1a2e/50`, borda `border-white/5`, hover borda `border-blue-500/20`

**6 cards:**
1. `check-circle` — Continuidade garantida — "Um responsável fixo pelo seu projeto. Sem rotatividade, sem surpresas, sem desaparecer depois da entrega."
2. `key-round` — Você é dono de tudo — "Domínio, hospedagem e código ficam no seu nome. Se um dia decidir sair, leva tudo sem complicação."
3. `headphones` — Suporte humano e direto — "Fale com quem criou o seu site. Sem call center, sem tickets sem resposta, sem terceirização de suporte."
4. `trending-up` — Foco em resultados reais — "Não fazemos apenas sites bonitos. Fazemos sites que geram contatos, leads e vendas mensuráveis."
5. `shield` — Sem compromisso de longo prazo — "Cancele quando quiser. Sem multas, sem letras miúdas. Só ficamos porque você quer."
6. `git-branch` — Processo estruturado — "Cada projeto passa por briefing, arquitetura, desenvolvimento e testes. Nada improvisado ou entregue pela metade."

---

### 7. Como funciona (section `id="como-funciona"`)
- Fundo `#050d1a`
- Label badge: "Como funciona"
- H2: "Do primeiro contato ao site no ar"
- Subtítulo: "Processo claro e documentado. Você acompanha cada etapa — sem surpresas."
- 4 colunas (md:grid-cols-4)
- Linha horizontal conectora entre os ícones (visível apenas no desktop)
- Cada step: número badge azul no canto superior direito + ícone grande + título + descrição

**4 steps:**
1. `message-square` — Conversa inicial — "Você nos conta sobre seu negócio pelo WhatsApp, formulário, ligação ou chamada de vídeo. Escolha o canal que preferir."
2. `palette` — Proposta e design — "Apresentamos um orçamento claro e começamos o design, com aprovação sua antes de começarmos o desenvolvimento."
3. `rocket` — Desenvolvimento e entrega — "Desenvolvemos com qualidade e entregamos no prazo. Você aprova e o site vai ao ar."
4. `check-circle` — Suporte contínuo — "Após o lançamento, cuidamos de tudo: atualizações, segurança, backups e melhorias."

---

### 8. Preços (section `id="precos"`)
- Fundo `#080f1e`
- Label badge: "Preços"
- H2: "Transparência em cada centavo"
- Subtítulo: "Sem surpresas, sem letras miúdas. Você sabe exatamente o que está pagando e o que vai receber."

**Banner de lançamento** (acima dos cards):
- Fundo âmbar `from-amber-950/40 to-orange-950/20`, borda `border-amber-500/30`
- Ícone cadeado + texto "Preços de lançamento — vagas limitadas"
- Corpo: "Estamos abrindo as primeiras 5 vagas com esses valores. Quando preenchermos, os preços sobem para o valor cheio. Clientes que entrarem agora mantêm o preço travado para sempre."
- Badge "5 vagas abertas" à direita

**3 cards de plano (md:grid-cols-3)** — o central (Site Institucional) é featured (`scale-105`, borda mais espessa, ribbon "⭐ Recomendado"):

| Plano | Setup | Mensal | Badge | Featured |
|-------|-------|--------|-------|----------|
| Landing Page | R$ 900 | R$ 99/mês | Alta conversão (verde) | Não |
| Site Institucional | R$ 1.500 | R$ 149/mês | Mais popular (azul) | **Sim** |
| Sistema Web | Sob consulta | A partir de R$ 249/mês | Personalizado (roxo) | Não |

**Cada card inclui:**
- Badge colorido + nome do plano + descrição
- Preço de setup em destaque (cor accent) + preço mensal
- Lista "Setup inclui:" (checklist com ícones Check coloridos)
- Lista "Manutenção inclui:" (checklist com ícones Check cinza)
- Botão WhatsApp "Solicitar proposta" (azul para featured, `bg-white/10` para os outros)

**Itens inclusos por plano:**

*Landing Page — Setup:*
- Design focado em conversão
- Copywriting estratégico
- Formulário de captura de leads
- Integração com pixel (FB/Google)
- Página de obrigado
- Responsivo mobile/desktop

*Landing Page — Manutenção:*
- Suporte via WhatsApp para problemas e dúvidas
- Atualizações de conteúdo (textos e imagens)
- Ajustes estéticos pontuais
- Gestão da hospedagem (Hostinger)
- SSL ativo

*Site Institucional — Setup:*
- Até 6 páginas personalizadas
- Design exclusivo e responsivo
- SEO on-page completo
- Formulário de contato
- Botão de WhatsApp
- Google Analytics + Maps
- Auxílio na contratação de hospedagem e domínio

*Site Institucional — Manutenção:*
- Suporte prioritário via WhatsApp
- Atualizações de conteúdo (textos, imagens, preços)
- Ajustes estéticos e de layout
- Correção de problemas e bugs
- Gestão da hospedagem (Hostinger)
- SSL ativo e segurança

*Sistema Web — Setup:*
- Levantamento de requisitos
- Arquitetura de solução
- Design do sistema e UX
- Desenvolvimento sob medida
- Testes e QA
- Treinamento da equipe
- Documentação do sistema

*Sistema Web — Manutenção:*
- Gestão da hospedagem do cliente
- Monitoramento de disponibilidade
- Backup diário
- Correção de bugs
- Melhorias pontuais acordadas previamente
- Suporte técnico prioritário

**Box "O que está incluso na manutenção?"** (abaixo dos cards):
- Fundo `#0d1a2e`, borda `border-white/5`, padding generoso
- Grid 2 colunas: texto explicativo à esquerda + checklist à direita
- Texto: "A mensalidade não é apenas hospedagem. É a garantia de que seu site vai continuar funcionando, seguro, atualizado e gerando resultados — sem que você precise se preocupar com nada."
- Checklist (7 itens):
  1. Suporte via WhatsApp para problemas e dúvidas
  2. Atualizações de conteúdo (textos, imagens, preços, horários)
  3. Ajustes estéticos e de layout
  4. Correção de problemas e bugs
  5. Gestão da hospedagem na Hostinger
  6. Certificado SSL ativo
  7. Atualizações de segurança

**Box de propriedade** (após a seção de manutenção):
- Fundo `bg-blue-950/20`, borda `border-blue-500/15`
- Ícone Check azul + título "Você é dono de tudo — domínio, hospedagem e código"
- Texto: "O domínio e a hospedagem ficam registrados no seu nome e você paga diretamente ao provedor (Hostinger). A Iron Frame entra como administradora técnica — cuida de tudo, mas a propriedade é sempre sua. Se um dia decidir sair, entregamos todos os acessos sem complicação."

---

### 9. CTA Final (section)
- Fundo `#050d1a`, overflow hidden
- Glow central azul (`bg-blue-600/10`, `blur-[100px]`)
- Badge: ponto verde pulsante + "Atendimento disponível"
- H2: `"Pronto para ter um site que trabalha por você?"` — a frase "que trabalha" em `.text-gradient`
- Parágrafo: "Fale conosco hoje e receba uma proposta personalizada sem compromisso."
- Botão WhatsApp grande: "Falar no WhatsApp agora" (mensagem genérica)
- Linha de confiança: "Sem compromisso. Proposta gratuita. Resposta rápida."

---

### 10. Footer (minimal)
- Fundo `#050d1a`, borda topo `border-white/5`
- Esquerda: logo texto IRON**FRAME** + tagline "Tecnologia séria para negócios sérios." + link WhatsApp verde pequeno
- Direita: link "Ver site completo →" apontando para `../` (site principal)
- Linha inferior: "© 2025 Iron Frame. Todos os direitos reservados." + "Feito com precisão por Iron Frame"

---

## Responsividade

- Mobile-first com breakpoints `sm:` (640px) e `md:` (768px) e `lg:` (1024px)
- Em mobile: tudo em coluna única, botões full-width
- Em mobile: nav do header oculto (mostrar apenas logo + botão WhatsApp)
- As pílulas da direita no Hero são `hidden lg:flex`
- Os mockups de browser aparecem acima do conteúdo no mobile (coluna única)

---

## Qualidade esperada

- Abrir o arquivo no Chrome/Firefox sem erros no console
- Todos os links WhatsApp funcionando com mensagem correta
- Scroll suave entre seções
- Header com backdrop-blur ao rolar
- Botão flutuante visível em mobile
- Visual idêntico à estética do site original (serviços e pricing pages)
