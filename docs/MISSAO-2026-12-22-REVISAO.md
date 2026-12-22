# Missão: revisão do Heuristik Space

Aberta em 22/12/2026 por Christian Fenix, por ordem do Adilson Rabelo Junior. **Sem responsável ainda.** Quem recebe a missão é indicado por ele. Nada do site foi alterado aqui.

## De onde vem

Os 373 artigos foram lidos e o site foi testado em Chromium, numa cópia local da edição de 04/11/2026. O relatório completo fica em repositório privado, em `docs/missoes/2026-12-22-sites/` do corpus Christian Fenix. Peça o acesso ao Adilson.

## Defeitos confirmados no navegador

1. **Biblioteca vazia.** Qualquer filtro de assunto ou autoria deixa a Biblioteca sem resultado. As 39 referências não têm autoria e usam outros nomes de assunto. Recomendação: dar a elas os mesmos assuntos e não aplicar autoria a essa vista.
2. **"Ir para o conteúdo" muda de vista.** Quem está em Fontes ou Biblioteca é levado a Explorar. Recomendação: mover o foco sem trocar o endereço da vista.
3. **Frases que dizem o contrário do post.** Em `2026-08-22-notebook-rabelus-lab-criado` e `2026-10-18-fechar-bem-e-voltar-ao-canteiro`, a alegação perdeu a negação. Recomendação: corrigir primeiro, porque é erro de sentido.
4. **Acentos quebrados** nas alegações de 15 artigos. Títulos e descrições guardados de centenas de artigos também os têm, herdados do catálogo do blog.
5. **Busca larga demais.** "ui" devolve 326 dos 373 artigos, porque casa dentro de outras palavras. Recomendação: casar palavra inteira nos termos curtos.
6. **Percurso muda de número** quando há filtro.
7. **Leitura e teclado.** Há rótulos de 7 a 9 pixels, contorno de foco fraco nos cartões e links com 13 a 14 pixels de altura.
8. **No celular** some o único atalho para o blog.

## Edição nova

Faltam 116 posts, de 03/11 a 20/12/2026. A ingestão deve esperar a missão de revisão do blog, porque este site copia os textos de lá. O roteiro está em `docs/OPERATIONS.md`.

## Quando está pronta

Cada defeito tem teste que falhava antes e passa depois, a edição nova foi gerada do blog já revisto e os recibos de publicação foram refeitos.
