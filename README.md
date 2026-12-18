# Minhas extensões

Releituras próprias de extensões do Chrome, para uso local.

## Convenção de identificação

Cada extensão desta pasta é um produto próprio, que não pode ser confundido com a extensão em que se baseou:

| Onde | Regra | Exemplo |
| --- | --- | --- |
| Nome | nome próprio, sem a marca original | `Noctis` |
| Pasta | nome próprio em minúsculas | `noctis/` |
| Nome em builds de debug | sufixo `(Debug)` após o nome | `Noctis (Debug)` |
| Versão | numeração própria, a partir de `1.0.0` | `1.0.0` |
| Ícone e logotipo | desenho próprio | lua crescente |
| ID | fixo e próprio, definido pela chave pública no manifest (`key`) | — |
| Projeto original | sem remote no git, sem atualização automática, sem chamadas de rede aos servidores dele | — |
| Licença | aviso de copyright original preservado em `LICENSE` | — |

A identidade de cada extensão fica em `src/<nome>/<nome>-identity.json` e o build dela em `tasks/<nome>/`. Um teste de independência garante que a marca e os servidores do projeto original não voltem ao código.

## Registro

| Pasta | Baseada em | ID | Versão | GitHub |
| --- | --- | --- | --- | --- |
| `noctis/` | Dark Reader 4.9.135 (MIT) | `knhbfkhkepphmoplahjlhlallggiipeb` | 1.0.0 | [Ep3rii/noctis](https://github.com/Ep3rii/noctis) |

## Repositórios

Este repositório guarda só as regras comuns. Cada extensão é um repositório git próprio (veja a coluna GitHub do registro), clonado numa subpasta com o seu nome e ignorado aqui.

## Qualidade

Todo projeto segue a [política de Clean Code](CLEAN_CODE.md).
