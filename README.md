# Automate - Relatório Automático com R Markdown

Este repositório está configurado para gerar e publicar automaticamente um relatório baseado em R Markdown.

## Funcionamento Autônomo

O projeto utiliza **GitHub Actions** para automatizar o processo de renderização e publicação:

1.  **Gatilho**: Sempre que um `push` é feito na branch `main`, o fluxo de trabalho é iniciado.
2.  **Ambiente**: Uma máquina virtual Ubuntu é configurada com R e Pandoc.
3.  **Renderização**: O arquivo `relatorio.Rmd` é convertido para `docs/index.html` usando o pacote `rmarkdown`.
4.  **Publicação**: O conteúdo da pasta `docs/` é publicado automaticamente no **GitHub Pages**.

## Interface Web

O relatório pode ser acessado através da interface web do GitHub Pages. Após a primeira execução bem-sucedida da Action, ele estará disponível em:

`https://<seu-usuario>.github.io/<nome-do-repositorio>/`

## Como Utilizar

- Edite o arquivo `relatorio.Rmd` para alterar o conteúdo do relatório.
- Ao salvar e enviar as alterações para o GitHub, o relatório web será atualizado automaticamente em alguns minutos.
