# LinkCompact

Encurtador de URLs em lote, desenvolvido em HTML, CSS e JavaScript. O LinkCompact permite colar o conteúdo de um e-mail, identificar nomes e links, encurtar as URLs e copiar os resultados organizados.

## Funcionalidades

- Extração automática de URLs de textos colados.
- Identificação do nome associado a cada link.
- Numeração automática dos resultados.
- Encurtamento de vários links em uma única operação.
- Exibição dos nomes e das URLs encurtadas, sem poluir a lista com os links originais.
- Cópia individual de cada URL encurtada.
- Botão **Copiar todos**, mantendo a numeração e os nomes, mas copiando apenas os links encurtados.
- Mensagens de erro para links que não puderem ser encurtados.
- Interface simples, escura e responsiva.

## Como usar

1. Abra o LinkCompact no navegador.
2. Copie o conteúdo do e-mail que contém os nomes e URLs.
3. Cole o texto no campo **Conteúdo do e-mail**.
4. Clique em **Encurtar links**.
5. Confira os resultados e, se necessário, use **Ver erro** para consultar falhas.
6. Clique em **Copiar link** para copiar uma URL individual ou em **Copiar todos** para copiar a lista completa de nomes e links curtos.

## Exemplo

Entrada:

```text
BSC100
https://www.exemplo.com/produto/bsc100

BSC300T
https://www.exemplo.com/produto/bsc300t
```

Saída ao usar **Copiar todos**:

```text
1. BSC100
https://is.gd/abc123

2. BSC300T
https://is.gd/xyz789
```

*Os endereços encurtados acima são apenas exemplos ilustrativos.*

## Executar localmente

O projeto é uma página estática e não exige instalação de dependências.

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` em um navegador moderno.
3. Tenha uma conexão com a internet para utilizar os serviços de encurtamento.

## Publicar com GitHub Pages

1. Envie o arquivo `index.html` para a raiz do repositório.
2. No GitHub, acesse **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**.
4. Selecione a branch `main` e a pasta `/ (root)`.
5. Salve e aguarde a publicação.

O endereço publicado será semelhante a:

`https://SEU-USUARIO.github.io/linkcompact/`

## Tecnologias

- HTML
- CSS
- JavaScript
- APIs externas de encurtamento de URL

## Observações e privacidade

- O encurtamento depende de serviços externos e de uma conexão com a internet.
- Se houver uso de proxy para contornar restrições do navegador, as URLs enviadas podem passar por esse serviço intermediário.
- Evite encurtar URLs privadas, com tokens de acesso, dados pessoais ou informações confidenciais.
- Serviços externos podem sofrer indisponibilidade, aplicar limites ou alterar suas APIs.

## Licença

Este projeto ainda não especifica uma licença. Se pretende permitir que outras pessoas reutilizem ou modifiquem o código, escolha e adicione uma licença apropriada ao repositório.
