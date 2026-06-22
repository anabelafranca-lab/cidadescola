# Escola Cidade — Trabalho 2 (CSS3 e Design Responsivo)

Site institucional da Escola Cidade estilizado com CSS3, layout responsivo e design visual profissional.

---

## Estrutura de Arquivos

```
trabalho2/
├── index.html          # Página inicial
├── sobre.html          # Sobre a escola
├── cursos.html         # Cursos e galeria
├── contato.html        # Formulário e localização
├── css/
│   ├── global.css      # Variáveis, reset, header, footer, animações
│   ├── index.css       # Estilos exclusivos da página inicial
│   ├── sobre.css       # Estilos exclusivos da página Sobre
│   ├── cursos.css      # Estilos exclusivos da página Cursos
│   └── contato.css     # Estilos exclusivos da página Contato
├── IMAGEM/             # Imagens do projeto
└── README.md
```

---

## Design

**Paleta de cores (cores oficiais da escola):**
| Cor | Hex | Uso |
|-----|-----|-----|
| Azul marinho | `#1A3A6B` | Header, footer, títulos, hero |
| Laranja | `#E87722` | Destaques, botões, badges, hover |
| Branco | `#FFFFFF` | Fundo geral, textos sobre azul |
| Cinza claro | `#F7F8FA` | Fundo de seções alternadas |

**Tipografia:**
- `Fraunces` (serif) — títulos e headings
- `DM Sans` (sans-serif) — corpo de texto, parágrafos

**Fontes carregadas via Google Fonts.**

---

## Responsividade

| Breakpoint | Largura | Comportamento |
|------------|---------|---------------|
| Mobile | até 767px | Coluna única, menu hambúrguer, cards empilhados |
| Tablet | 768px – 1023px | Layout adaptado, 2 colunas |
| Desktop | 1024px+ | Layout completo, múltiplas colunas |

---

## Requisitos Atendidos

### Estilização Geral
- [x] Google Fonts: Fraunces + DM Sans
- [x] Hierarquia tipográfica com `clamp()` para escalabilidade
- [x] Paleta de 3 cores principais com contraste WCAG AA
- [x] Variáveis CSS (`:root`) para consistência

### Layout e Estrutura
- [x] Header sticky com logo e navegação horizontal
- [x] Menu hambúrguer funcional em mobile (JavaScript)
- [x] Hover animado nos links de navegação
- [x] Layouts de 2 colunas (Flexbox) no hero, sobre e contato
- [x] Grid de cards para cursos e equipe (CSS Grid)
- [x] Footer com 3 colunas em desktop

### Responsividade
- [x] Mobile: coluna única, hambúrguer, fontes escaláveis
- [x] Tablet: layout intermediário adaptado
- [x] Desktop: layout completo
- [x] Tabela responsiva: colapsa em cards no mobile
- [x] Imagens responsivas (`max-width: 100%`)

### Componentes Especiais
- [x] Formulário estilizado com foco, validação e hover nos botões
- [x] Tabela com cabeçalho azul destacado e linhas zebradas
- [x] Galeria de imagens em grid com efeito hover (overlay azul)

### Organização do CSS
- [x] Classes semânticas (`.hero`, `.secao-titulo`, `.card`, `.btn-primario`…)
- [x] Sem uso de `!important`
- [x] Código comentado e dividido por página

---

## Bônus

- [x] **Animações CSS criativas** (+0,5): fade-slide nas seções, pulse no badge, hover no logo, escalonamento de cards
- [x] **Qualidade visual** (+0,5): design fiel às cores oficiais da escola, cards com hover suave, hero com gradiente

---

## Como Visualizar

### Opção 1 — Direto no navegador
1. Abra a pasta do projeto
2. Dê duplo clique em `index.html`

### Opção 2 — Live Server (recomendado)
1. Abra o projeto no VS Code
2. Instale a extensão **Live Server** (Ritwick Dey)
3. Clique em **"Go Live"** no canto inferior direito
4. Acesse `http://127.0.0.1:5500`

### Testar responsividade
1. Abra o site no Chrome
2. Pressione `F12` → clique no ícone de dispositivo (`Ctrl+Shift+M`)
3. Teste nos perfis: iPhone SE (mobile), iPad (tablet), padrão (desktop)

---

## Tecnologias Utilizadas

- HTML5 semântico
- CSS3 (Flexbox, Grid, Custom Properties, Media Queries, Animations)
- JavaScript (menu hambúrguer)
- Google Fonts (Fraunces, DM Sans)

---

## Equipe

| Nome | Função |
|------|--------|
| Anabela França | Desenvolvimento front-end |
| Levy Cálide | Desenvolvimento front-end |

---

*Escola Cidade — Trabalho 2 — Desenvolvimento de Software — UFRB 2026*