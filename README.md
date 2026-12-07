# BiblioFlow

Sistema web para gerenciar uma biblioteca escolar ou comunitária: acervo, empréstimos, devoluções e controle de atrasos.

Site no ar: https://biblioflow-murex.vercel.app

Equipe: Samantha e Deivid

## O problema

Muitas bibliotecas pequenas controlam livros e empréstimos em caderno ou planilha. Isso faz o bibliotecário perder tempo, esquecer devoluções, emprestar livro para quem já está com atraso e ter cadastros duplicados.

## Para quem é

O usuário principal é o bibliotecário, que usa o sistema todo dia no balcão. O sistema funciona no computador e no celular.

## Funcionalidades (MVP)

1. Gestão do acervo: cadastrar, editar, buscar e inativar livros, com a quantidade de exemplares e a situação de cada um.
2. Empréstimos e devoluções: registrar a saída de um livro para um leitor, calcular a data de devolução, registrar a devolução e atualizar a disponibilidade.
3. Painel de atrasos: mostrar os empréstimos vencidos e os que vencem em breve, calcular a multa e permitir a renovação.

## Regras de negócio

- O ISBN de cada livro é único.
- Só é possível emprestar se houver exemplar disponível.
- Cada leitor pode ter no máximo 3 livros emprestados ao mesmo tempo.
- O prazo de empréstimo é de 7 dias.
- Leitor com livro em atraso não pode pegar outro livro.
- Cada empréstimo pode ser renovado uma vez, por mais 7 dias, e só se não estiver atrasado.
- A multa é de R$ 0,50 por dia de atraso.
- O ano do livro deve estar entre 1000 e o ano atual.

## Tecnologias

- HTML, CSS e JavaScript (arquivo único: index.html)
- Supabase: banco de dados PostgreSQL e login
- Vercel: hospedagem, com deploy automático a cada commit
- GitHub: versionamento
- IA usada no desenvolvimento: Claude (Anthropic)

## Identidade visual

Cores: azul-petróleo #0F4C5C, âmbar #E09F3E, creme #FFF8EC, grafite #2B2D42.
Fonte: Poppins.

## Como configurar

1. Crie um projeto no Supabase e rode o arquivo supabase.sql no SQL Editor.
2. Crie um usuário em Authentication > Users.
3. No início do index.html, preencha SB_URL e SB_KEY com a URL e a chave publishable do projeto.
4. Publique o repositório na Vercel.

Sem as chaves do Supabase, o sistema abre em modo demonstração, com dados de exemplo guardados no próprio navegador.
