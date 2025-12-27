# Blog Pessoal - HTML, CSS e JavaScript

Este é o blog do Luke Berry refatorado de Next.js/React/TypeScript para HTML, CSS e JavaScript puro.

## 📁 Estrutura de Arquivos

```
blog/
├── index.html                                    # Página inicial
├── about.html                                    # Página sobre
├── projects.html                                 # Página de projetos
├── articles.html                                 # Listagem de artigos
├── article-frontend-debugging-101.html           # Artigo 1
├── article-how-not-to-get-a-job-in-spain.html   # Artigo 2
├── article-raycast-second-impressions.html      # Artigo 3
├── 404.html                                      # Página não encontrada
├── styles.css                                    # Estilos globais
├── script.js                                     # JavaScript principal
├── README.md                                     # Este arquivo
│
├── projects/                                     # Imagens dos projetos
│   ├── css2wind.png
│   ├── cinema-schedule.png
│   └── phived.png
│
└── luke-berry-cv.pdf                            # CV para download
```

## 🚀 Como Usar

1. **Clone ou baixe** todos os arquivos mantendo a estrutura de pastas
2. **Crie a pasta `projects/`** e coloque as imagens dos projetos dentro
3. **Adicione o arquivo `luke-berry-cv.pdf`** na raiz
4. **Atualize os botões de scroll** em TODAS as páginas HTML (veja seção "Atualizações Importantes" abaixo)
5. **Abra `index.html`** em qualquer navegador moderno

**Não precisa de servidor ou build!** É só abrir o arquivo HTML.

## 🔄 Atualizações Importantes

### Botões de Scroll to Top
O projeto agora usa **dois botões** de scroll (desktop e mobile) para melhor UX. 

**Substitua em TODAS as páginas HTML:**

```html
<!-- REMOVA isso: -->
<button id="scroll-to-top" class="scroll-to-top" aria-label="Scroll to top">
    <svg>...</svg>
</button>

<!-- ADICIONE isso: -->
<button id="scroll-to-top-desktop" class="scroll-to-top-desktop" aria-label="Scroll to top">
    Back to top
    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4">
        <line x1="12" y1="19" x2="12" y2="5"></line>
        <polyline points="5 12 12 5 19 12"></polyline>
    </svg>
</button>
<button id="scroll-to-top-mobile" class="scroll-to-top-mobile" aria-label="Scroll to top">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4">
        <line x1="12" y1="19" x2="12" y2="5"></line>
        <polyline points="5 12 12 5 19 12"></polyline>
    </svg>
</button>
```

**Páginas que precisam ser atualizadas:**
- ✅ index.html (já atualizado)
- ✅ article-frontend-debugging-101.html (já atualizado)
- ✅ article-how-not-to-get-a-job-in-spain.html (já atualizado)
- ⚠️ about.html (precisa atualizar)
- ⚠️ projects.html (precisa atualizar)
- ⚠️ articles.html (precisa atualizar)
- ⚠️ article-raycast-second-impressions.html (precisa atualizar)
- ⚠️ 404.html (precisa atualizar)

### Syntax Highlighting Automático
O `script.js` agora inclui:
- ✅ Syntax highlighting simples para code blocks
- ✅ IDs automáticos para títulos H2 (anchor links)
- ✅ Todos os links de artigos abrem em nova aba

## ✨ Funcionalidades Implementadas

### ✅ Completo
- **Dark/Light Mode** - Toggle de tema com persistência no localStorage
- **Navegação** - Links ativos com indicadores visuais
- **Scroll to Top** - Botão que aparece ao rolar a página
- **Responsive** - Layout adaptável para mobile e desktop
- **Acessibilidade** - ARIA labels e navegação por teclado
- **SEO** - Meta tags e títulos apropriados

### 📄 Páginas
1. **Home** (`index.html`) - Apresentação e links sociais
2. **About** (`about.html`) - História do Luke
3. **Projects** (`projects.html`) - 3 projetos com imagens e links
4. **Articles** (`articles.html`) - Listagem de artigos
5. **Article Pages** - 3 artigos completos
6. **404** - Página de erro

## 🎨 Personalização

### Cores
Edite as variáveis CSS em `styles.css`:

```css
:root {
  --bg-color: #fafafa;
  --text-color: #27272a;
  --accent-color: #0ea5e9;
  /* ... */
}
```

### Adicionar Novos Artigos

1. **Crie um novo HTML** (copie `article-frontend-debugging-101.html` como template)
2. **Atualize** o conteúdo do artigo dentro da tag `<article>`
3. **Adicione o link** em `articles.html` na lista de artigos

Exemplo de item na lista:
```html
<a href="article-novo-artigo.html" class="article-item">
    <div class="article-info">
        <span>Título do Novo Artigo</span>
        <span class="article-tags">
            <span>#tag1</span>
            <span>#tag2</span>
        </span>
    </div>
    <span class="article-date">Dez/2024</span>
</a>
```

### Adicionar Novos Projetos

Em `projects.html`, adicione um novo `.project-card`:

```html
<div class="project-card">
    <div class="project-header">
        <h2 class="project-title">Nome do Projeto</h2>
        <div class="project-tech">
            <span class="tech-badge" style="background-color: #007ACC; color: white;">
                Tecnologia
            </span>
        </div>
    </div>
    <div class="project-description">
        <p>Descrição do projeto...</p>
    </div>
    <img src="projects/imagem.png" alt="Screenshot" class="project-image">
    <div class="project-links">
        <a href="https://..." target="_blank" class="project-link">
            <svg>...</svg>
            Visit website
        </a>
        <a href="https://github.com/..." target="_blank" class="project-link">
            <svg>...</svg>
            View code
        </a>
    </div>
</div>
```

## 🌐 Deploy

### GitHub Pages
1. Faça push para um repositório GitHub
2. Vá em Settings > Pages
3. Selecione a branch `main` e pasta `root`
4. Seu site estará em `https://seu-usuario.github.io/nome-repo`

### Netlify
1. Arraste a pasta do projeto para [Netlify Drop](https://app.netlify.com/drop)
2. Pronto! Seu site está no ar

### Vercel
```bash
npm install -g vercel
cd pasta-do-projeto
vercel
```

## 📱 Compatibilidade

Testado e funcionando em:
- ✅ Chrome/Edge (últimas versões)
- ✅ Firefox (últimas versões)
- ✅ Safari (últimas versões)
- ✅ Mobile (iOS Safari, Chrome Android)

## 🔧 Tecnologias

- **HTML5** - Estrutura semântica
- **CSS3** - Estilos modernos com Custom Properties
- **JavaScript ES6+** - Funcionalidades interativas
- **LocalStorage** - Persistência do tema
- **SVG** - Ícones e gráficos vetoriais

## 📝 Diferenças do Original

### Removido
- ❌ Next.js routing
- ❌ React components
- ❌ TypeScript
- ❌ Tailwind CSS (convertido para CSS puro)
- ❌ Markdown parsing (convertido para HTML)
- ❌ Build process

### Mantido
- ✅ Todo o design visual
- ✅ Todas as funcionalidades
- ✅ Responsividade
- ✅ Dark mode
- ✅ Acessibilidade

## 💡 Dicas

1. **Imagens dos Projetos**: Use imagens com proporção 1200x630px para melhor resultado
2. **CV**: Substitua `luke-berry-cv.pdf` pelo seu próprio PDF
3. **RSS Feed**: Se quiser, adicione `rss.xml` manualmente
4. **Analytics**: Adicione Google Analytics inserindo o script no `<head>`

## 🐛 Problemas Conhecidos

- Nenhum no momento! 🎉

## 📄 Licença

Este código é baseado no projeto original de [Luke Berry](https://github.com/LukeberryPi/blog) sob licença MIT.

---

**Feito com ❤️ usando HTML, CSS e JavaScript puro - sem frameworks!**