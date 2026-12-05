# Melhorias práticas — Portifolio-Dev

Sugestões prontas para aplicar no `index.html` e nos arquivos de CSS. Substitua pelos trechos correspondentes.

## 1. Links de contato reais (index.html)

Hoje os botões usam `href="#"`. Troque por endereços reais:

```html
<div id="buttons">
  <a class="button"
     href="https://www.linkedin.com/in/ademir-thiago-sandrini-2984454a/"
     target="_blank" rel="noopener noreferrer"
     aria-label="Abrir perfil no LinkedIn">
    <span>
      <img src="./assets/icons/social/linkedin.svg" alt="" aria-hidden="true">
      <span>LinkedIn</span>
    </span>
    <img src="./assets/icons/arrow-up-right.svg" alt="" aria-hidden="true">
  </a>

  <a class="button"
     href="https://www.instagram.com/ademirsandrini/"
     target="_blank" rel="noopener noreferrer"
     aria-label="Abrir perfil no Instagram">
    <span>
      <img src="./assets/icons/social/instagram.svg" alt="" aria-hidden="true">
      <span>Instagram</span>
    </span>
    <img src="./assets/icons/arrow-up-right.svg" alt="" aria-hidden="true">
  </a>

  <a class="button"
     href="https://github.com/ademirsandrini"
     target="_blank" rel="noopener noreferrer"
     aria-label="Abrir perfil no GitHub">
    <span>
      <img src="./assets/icons/social/github.svg" alt="" aria-hidden="true">
      <span>GitHub</span>
    </span>
    <img src="./assets/icons/arrow-up-right.svg" alt="" aria-hidden="true">
  </a>

  <a class="button"
     href="mailto:SEU-EMAIL@exemplo.com"
     aria-label="Enviar e-mail para Ademir">
    <span>
      <img src="./assets/icons/social/email.svg" alt="" aria-hidden="true">
      <span>E-mail</span>
    </span>
    <img src="./assets/icons/arrow-up-right.svg" alt="" aria-hidden="true">
  </a>
</div>
```

> Troque `SEU-EMAIL@exemplo.com` pelo seu e-mail real.

## 2. Seta de rolagem clicável (index.html)

Hoje a seta é apenas uma imagem. Transforme em âncora para a seção de projetos:

```html
<a href="#my-work" id="caret-double-down" aria-label="Ver meus trabalhos">
  <img src="./assets/icons/caret-double-down.svg" alt="" aria-hidden="true">
</a>
```

Ajuste no `main.css` para o link herdar o alinhamento:

```css
#caret-double-down {
  margin-top: 94px;
  display: block;
  margin-inline: auto;
  height: 32px;
}
```

## 3. Tipografia no celular (main.css, dentro do media query de 768px)

O `h1` tem 56px e pode ficar grande em telas estreitas. Acrescente:

```css
@media (max-width: 768px) {
  main h1 {
    font-size: 32px;
    line-height: 120%;
  }
}
```

## 4. Cards de projeto clicáveis (quando houver projetos próprios)

Troque o `<div class="card">` por âncora:

```html
<a class="card" href="https://github.com/ademirsandrini/SEU-PROJETO"
   target="_blank" rel="noopener noreferrer">
  <img src="./assets/images/thumbnail/project-01.png" alt="Thumbnail do projeto">
  <h4>Nome do projeto</h4>
  <p>Descrição curta do que foi construído.</p>
</a>
```

No `section.css`, o hover já existe; só remova `cursor: pointer` do `div` se trocar para `a` (o cursor de link já é automático).

## 5. Meta descrição para compartilhamento (index.html, dentro de `<head>`)

```html
<meta name="description" content="Portfólio de Ademir Thiago Sandrini — desenvolvimento front-end em HTML, CSS e JavaScript em evolução.">
```

## 📌 Ordem sugerida

1. Links de contato (item 1) — maior impacto imediato
2. Seta clicável (item 2)
3. Tipografia mobile (item 3)
4. Meta descrição (item 5)
5. Cards clicáveis (item 4) — quando os projetos próprios estiverem publicados
