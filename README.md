# Minhas extensões

Versões pessoais de extensões do Chrome, com melhorias para uso próprio.

## Convenção de identificação

Toda extensão desta pasta segue estas regras, para nunca ser confundida com a original:

| Onde | Regra | Exemplo |
| --- | --- | --- |
| Pasta | `<nome-da-original>-pessoal` | `dark-reader-pessoal/` |
| Nome no Chrome | `<Nome original> Pessoal` | `Dark Reader Pessoal` |
| Nome em builds de debug | sufixo ` (Debug)` | `Dark Reader Pessoal (Debug)` |
| `version_name` | `<versão upstream>-pessoal.<n>` | `4.9.135-pessoal.1` |
| Ícone | selo laranja com "P" no canto inferior direito | — |
| ID | fixo e próprio, definido pela chave pública no manifest (`key`) | — |
| Descrição | termina com "Não é a versão oficial." | — |
| Atualização automática | sem `update_url`: o Chrome nunca a substitui pela oficial | — |

Os arquivos que dão identidade à extensão ficam em `src/personal/` e `tasks/personal/` de cada projeto.

## Registro

| Pasta | Original (ID na Web Store) | ID da versão pessoal | Base |
| --- | --- | --- | --- |
| [dark-reader-pessoal](dark-reader-pessoal/PESSOAL.md) | Dark Reader (`eimadpbcbfnmbkopoojfekhnkhdbieeh`) | `knhbfkhkepphmoplahjlhlallggiipeb` | v4.9.135 |

## Qualidade

Todo projeto segue a [política de Clean Code](CLEAN_CODE.md).
