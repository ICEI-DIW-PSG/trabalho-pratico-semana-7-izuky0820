[![Open in Visual Studio Code](https://classroom.github.com/assets/open-in-vscode-2e0aaae1b6195c2367325f4f02e2d04e9abb55f0b24a779b69b11b9e10269abc.svg)](https://classroom.github.com/online_ide?assignment_repo_id=20650161&assignment_repo_type=AssignmentRepo)
# Trabalho Prático 05 - Semanas 7 e 8

**Páginas de detalhes dinâmicas**

Nessa etapa, vamos evoluir o trabalho anterior, acrescentando a página de detalhes, conforme o  projeto escolhido. Imagine que a página principal (home-page) mostre um visão dos vários itens que existem no seu site. Ao clicar em um item, você é direcionado pra a página de detalhes. A página de detalhe vai mostrar todas as informações sobre o item do seu projeto. seja esse item uma notícia, filme, receita, lugar turístico ou evento.

Leia o enunciado completo no Canvas. 

**IMPORTANTE:** Assim como informado anteriormente, capriche na etapa pois você vai precisar dessa parte para as próximas semanas. 

**IMPORTANTE:** Você deve trabalhar e alterar apenas arquivos dentro da pasta **`public`,** mantendo os arquivos **`index.html`**, **`styles.css`** e **`app.js`** com estes nomes, conforme enunciado. Deixe todos os demais arquivos e pastas desse repositório inalterados. **PRESTE MUITA ATENÇÃO NISSO.**

## Informações Gerais


- Nome: Evelyn Vitória Caetano Maestre 
- Matricula: 898742
- Proposta de projeto escolhida: Coleções e itens
- Breve descrição sobre seu projeto: Um acervo com as obras da cantora Billie Eilish, onde terá suas músicas, espaço para interação de usuários e muito mais

## Print da Home-Page

![HomePage](public/images/127.0.0.1_5500_public_.png)

## Print da página de detalhes do item

![item1](public/images/127.0.0.1_5500_public_detalhes.html_id=1.png)

![item2](127.0.0.1_5500_public_detalhes.html_id=2.png)

![item3](127.0.0.1_5500_public_detalhes.html_id=3.png)

## Cole aqui abaixo a estrutura JSON utilizada no app.js

```javascript
const destaque = [
  {
    "id": 1,
    "album": "Hit Me Hard and Soft",
    "lancamento": "2024",
    "informacoes": "Hit Me Hard and Soft é o terceiro álbum de estúdio da cantora e compositora americana Billie Eilish, lançado em 17 de maio de 2024, pelas gravadoras Darkroom e Interscope Records. Este é o primeiro álbum de estúdio completo lançado por Eilish desde Happier Than Ever, de 2021.",
    "imagem": "images/Hit_Me_Hard_And_Soft_Cover.webp",
    "youtube": "https://youtube.com/playlist?list=PLHO0cVB3HGmG0eDB7DuKndDqof0LYThtl&si=la6GHnjlHGlrjWy0",
    "spotify": "https://open.spotify.com/intl-pt/album/7aJuG4TFXa2hmE4z1yxc3n?si=aZdbrjrGRIeDjqYRi7P48Q"
    
  },
  {
    "id": 2,
    "album": "Happier Than Ever",
    "lancamento": "2021",
    "informacoes": "Happier Than Ever é o segundo álbum de estúdio da cantora estadunidense Billie Eilish, lançado em 30 de julho de 2021 através da Darkroom e Interscope Records. Eilish escreveu o álbum com seu colaborador frequente, seu irmão Finneas O'Connell, que produziu o álbum sozinho.",
    "imagem": "images/Billie-Eilish-Happier-Than-Ever.webp",
    "youtube": "https://youtube.com/playlist?list=PLHO0cVB3HGmG65bxI2EUSJGO2H-ztrQHt&si=vmoxoFRAig1KV4qB",
    "spotify": "https://open.spotify.com/intl-pt/album/0JGOiO34nwfUdDrD612dOp?si=AUtBJaNsTDei-NmXWeC_hA"

  },
  {
    "id": 3,
    "album": "When We All Fall Asleep, Where Do We Go?",
    "lancamento": "2019",
    "informacoes": "When We All Fall Asleep, Where Do We Go? é o álbum de estreia da cantora estadunidense Billie Eilish, lançado em 29 de março de 2019 através das gravadoras Darkroom e Interscope Records",
    "imagem": "images/Wwafawdwg3.webp",
    "youtube" : "https://youtube.com/playlist?list=PLHO0cVB3HGmHwZYcFHvQ4y7_3ByYJiqY9&si=iaIJUW5FIk7YELjw",
    "spotify": "https://open.spotify.com/intl-pt/album/0S0KGZnfBGSIssfF54WSJh?si=aG49kaD4RMOlIshVqcNUJQ"
  }
];
```