<h1 align="center">🎟️ pass.in</h1>

<p align="center">
  Uma página de inscrição e check-in para eventos: você cadastra um participante com nome e e-mail, ele aparece na lista e depois é só confirmar o check-in dele com um clique.
</p>

<p align="center">
  <a href="https://luccas03x.github.io/Pass-In/"><strong>Acessar o site »</strong></a>
</p>

<p align="center">
  <img alt="Prévia do site: o formulário de inscrição e a lista de participantes, com um participante novo aguardando o check-in" src="./readme/banner.jpg" width="100%">
</p>

## 📌 Sobre

O **pass.in** é um site de gestão de participantes de eventos, feito com HTML, CSS e JavaScript, usando só a biblioteca **Day.js** para mostrar as datas. Fiz ele em 2024, durante a **NLW Unite**, a edição da Next Level Week da [Rocketseat](https://www.rocketseat.com.br/), na trilha de HTML, CSS e JavaScript.

A página já começa com dez participantes de exemplo, com a data da inscrição e a do check-in. As datas aparecem de forma relativa, como "há 3 anos" ou "há poucos segundos", em vez de dia e hora.

Como usar:

- ✍️ Preencha o nome completo e o e-mail e clique em **Realizar inscrição**
- ✅ Na lista, clique em **Confirmar check-in** no participante novo e confirme na janela que aparece

## ✨ Funcionalidades

- **Formulário de inscrição** com nome e e-mail, os dois obrigatórios.
- **Bloqueio de e-mail repetido**: se o e-mail já estiver na lista, aparece um aviso e a inscrição não é feita.
- **Lista de participantes** em tabela, com o participante mais novo aparecendo no topo.
- **Datas relativas** em português, como "há 2 anos" e "há poucos segundos".
- **Botão de check-in** para quem ainda não fez, com uma confirmação antes de registrar.
- **Formulário que se limpa sozinho** depois de cada inscrição.

## 🛠️ Tecnologias

- HTML
- CSS
- JavaScript
- [Day.js](https://day.js.org/) (datas relativas)
- Git e GitHub
- GitHub Pages (hospedagem)

## 🧠 O que eu aprendi

- A diferença entre `const` (valor que não muda) e `let` (valor que muda)
- Guardar os participantes num **array de objetos**, com nome, e-mail e datas
- Criar datas com `new Date()`, lembrando que **os meses começam do zero**
- Escrever funções com **arrow functions** (`() => {}`)
- Montar o HTML de cada linha da tabela com **template strings** e trocar o conteúdo da página com `innerHTML`
- Percorrer a lista com o loop `for...of`
- Usar uma **condicional** (`if`) para mostrar o botão de check-in só para quem ainda não fez
- Pegar os dados do formulário com `FormData` e impedir a página de recarregar com `event.preventDefault()`
- Procurar um item na lista com `find`, para achar e-mails repetidos e o participante do check-in
- Colocar o participante novo no começo da lista com o **spread operator** (`[novo, ...lista]`)
- Guardar o e-mail no próprio botão com um atributo `data-` e ler ele depois com `dataset`
- Mostrar avisos e confirmações com `alert` e `confirm`
- Usar uma biblioteca externa pela **CDN** (Day.js), com plugin e idioma em português
- Montar o layout com **Flexbox** e **variáveis CSS**, e limpar o estilo padrão dos inputs com `all: unset`

## 🙏 Créditos

O pass.in foi o projeto da **NLW Unite**, da [**Rocketseat**](https://www.rocketseat.com.br/), e eu fiz a versão da trilha de HTML, CSS e JavaScript acompanhando as aulas. O layout e o código base vieram do material do evento.

Esse é um projeto de estudo, sem fins comerciais.
