
# Formulário de Cadastro (Mobile First)

![Status do Projeto](https://img.shields.io/badge/Status-Concluído-brightgreen) ![Mobile First](https://img.shields.io/badge/Design-Mobile_First-blueviolet) ![SASS](https://img.shields.io/badge/Style-SASS-pink)

## Sobre o Projeto
Este é um projeto de estudo focado na metodologia **Mobile First**. O objetivo foi criar um formulário de cadastro responsivo, desenhando primeiro a experiência para dispositivos móveis e expandindo para desktops.

O projeto consiste em uma interface limpa para coleta de:
- E-mail
- Senha
- Confirmação de Senha

---

## Tecnologias Utilizadas

* ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white) **HTML5:** Estrutura semântica.
* ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white) **CSS3:** Estilização final renderizada pelo navegador.
* ![SASS](https://img.shields.io/badge/SASS-hotpink?style=flat&logo=sass&logoColor=white) **SASS (SCSS):** Pré-processador utilizado para escrever estilos de forma modular e variáveis.
* ![NPM](https://img.shields.io/badge/NPM-CB3837?style=flat&logo=npm&logoColor=white) **NPM:** Utilizado para instalar o SASS e configurar os scripts de automação.

---

## Estrutura de Arquivos

```bash
/formulario
├── index.html        # Estrutura principal
├── style.scss        # Código fonte (SASS com variáveis e nesting)
├── style.css         # CSS gerado automaticamente
└── package.json      # Configuração do script de monitoramento

```

---

## Configuração e Scripts (SASS)

O arquivo `package.json` foi configurado para automatizar a compilação do SASS. O script monitora (`--watch`) o arquivo `.scss` e o transforma em `.css` em tempo real.

### Script configurado:

```json
"scripts": {
  "sass": "sass --watch style.scss:style.css"
}

```

### Como utilizar:

1. **Clone o repositório:**
```bash
git clone https://github.com/hallanrsantos/formulario-mobile-first.git

```


2. **Instale as dependências:**
```bash
npm install

```


3. **Ative o monitoramento:**
```bash
npm run sass

```



---

## Conceito Mobile First

A estilização utilizou **CSS Grid** para alterar a estrutura do layout dependendo do dispositivo, priorizando o mobile no carregamento inicial.

### Lógica Aplicada:

1. **Mobile (Padrão):** O layout é organizado em **linhas** (vertical), com a imagem no topo e o formulário abaixo.
2. **Desktop (Breakpoint > 1024px):** O layout se transforma em **colunas** (lado a lado).

```scss
/* Lógica do Grid utilizada no projeto */

// 1. Layout Base (Mobile) - Grid em Linhas
.grid {
    display: grid;
    grid-template-columns: 100%;
    grid-template-rows: 45% 55%;
}

// 2. Breakpoint definido
$desktop: 1024px;

// 3. Ajuste para Telas Grandes - Grid em Colunas
@media only screen and (min-width: $desktop) {
    .grid {
        grid-template-columns: 50% 50%;
        grid-template-rows: 100%;
    }
}

```

---

## Próximos Passos

* [ ] Conectar com um Back-end (Node.js ou Python).
* [ ] Implementar validação de senhas com JavaScript.
* [ ] Melhorar a acessibilidade (WAI-ARIA).

---

## Autor

**Hallan Santos** Estudante de Gestão da Informação & Pesquisador na SECTI