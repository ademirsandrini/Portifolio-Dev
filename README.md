# Portfólio Dev — Página Pessoal de Desenvolvedor

**Home page de portfólio pessoal**, com apresentação do perfil, grade de projetos em destaque, lista de serviços e botões de contato. Página estática construída em HTML e CSS, com breakpoints básicos para telas menores.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-Base%20em%20768px-2ea44f?style=flat-square)
![Portfolio](https://img.shields.io/badge/Portfolio-Static%20Page-a855f7?style=flat-square)

**[Acessar portfólio publicado](https://ademirsandrini.github.io/Portifolio-Dev/)**

> **English version:** A developer portfolio homepage built with semantic HTML and modular CSS — introduction, featured projects, services and contact buttons, with a basic mobile breakpoint.

---

## 📋 Sobre o projeto

Página de prática da trilha **Rocketseat (Discover/Explorer)**, com foco em:

- Estrutura de página de portfólio em seções claras
- Exibição de projetos em grade com thumbnails
- Cartões de serviços e área de contato
- Organização do CSS por responsabilidade e uso de variáveis de design

## 🗂️ Seções da página

| Seção | Conteúdo |
| --- | --- |
| **Introdução** | Avatar, nome, cargo e frase de apresentação; tags de tecnologias |
| **Meu Trabalho** | Grade com seis projetos em destaque (thumbnails e descrições curtas) |
| **Meus Serviços** | Três cartões: Websites e Aplicativos, API e banco de dados, DevOps |
| **Contato** | Botões para LinkedIn, Instagram, GitHub e e-mail |

## 🛠️ Tecnologias aplicadas

- **HTML5 semântico** — `main`, `section`, cartões e botões de âncora com `aria-label`
- **CSS3** — variáveis de cor e tipografia no `:root`, Flexbox com `flex-wrap`, hover nos cards e botões, media query em `768px` e CSS aninhado por seção
- **Tipografia** — Asap, Inconsolata e Maven Pro (Google Fonts)
- **Organização** — CSS dividido em `global`, `utility`, `main`, `section` e `index`

> Observação: este repositório é a **interface estática** da página (HTML + CSS). As tags de tecnologias representam as habilidades em evolução; os projetos listados são peças da trilha de estudos.

## ▶️ Como executar localmente

```bash
git clone https://github.com/ademirsandrini/Portifolio-Dev.git
cd Portifolio-Dev
# Abra o arquivo index.html no navegador
```

## 📁 Estrutura de arquivos

```
Portifolio-Dev/
├── index.html
├── styles/
│   ├── index.css     # Entrada dos estilos (imports)
│   ├── global.css    # Reset, variáveis e base tipográfica
│   ├── utility.css   # Classes de cor auxiliares
│   ├── main.css      # Seção de introdução + breakpoint mobile
│   └── section.css   # Projetos, serviços e contato + breakpoint mobile
└── assets/
    ├── images/       # Avatar, thumbnails e fundos
    └── icons/        # Tecnologias, redes e setas
```

## 🧭 Status e próximos passos

- [x] Estrutura das quatro seções
- [x] Estilização dos cards e botões
- [x] Breakpoint básico de responsividade em `768px`
- [ ] Conectar os links reais de contato (hoje em `#`)
- [ ] Transformar os cards de projeto em links dos repositórios
- [ ] Ajuste fino da tipografia em telas muito pequenas
- [ ] Substituir thumbnails da trilha por projetos próprios publicados
- [ ] Adicionar meta descrição e tags de compartilhamento (Open Graph)

## 🤝 Contribuição

Sugestões e pull requests são bem-vindos.

## 📄 Licença

Distribuído sob a licença **MIT**.

## 👤 Autor

**Ademir Thiago Sandrini** — Desenvolvedor front-end em formação

- GitHub: [@ademirsandrini](https://github.com/ademirsandrini)
- LinkedIn: [in/ademir-thiago-sandrini](https://www.linkedin.com/in/ademir-thiago-sandrini-2984454a/)

---

🖥️ Projeto desenvolvido com acompanhamento da [Rocketseat](https://www.rocketseat.com.br/).
