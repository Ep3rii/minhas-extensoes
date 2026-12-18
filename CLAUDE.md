# Instruções para o Claude

- Pasta de releituras próprias de extensões do Chrome, para uso local. Leia [README.md](README.md) para conhecer a convenção de identificação e o registro de projetos.
- Todo código novo ou alterado segue [CLEAN_CODE.md](CLEAN_CODE.md), com TDD: teste falhando primeiro.
- Uma extensão nova parte do código-fonte aberto da original, quando ele existe, e vira um produto independente: nome, ícone, ID e versão próprios, sem remote nem chamadas de rede ao projeto original, com o aviso de licença original preservado.
- Cada extensão é um repositório git próprio na sua pasta; este repositório raiz versiona só as regras comuns.
- Registre cada extensão nova na tabela do README.md.
