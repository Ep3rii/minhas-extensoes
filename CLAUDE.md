# Instruções para o Claude

- Pasta de versões pessoais de extensões do Chrome. Leia [README.md](README.md) para conhecer a convenção de identificação e o registro de projetos.
- Todo código novo ou alterado segue [CLEAN_CODE.md](CLEAN_CODE.md), com TDD: teste falhando primeiro.
- Uma extensão nova é criada como fork do código-fonte oficial, quando ele existe, na pasta `<nome>-pessoal/`. As mudanças pessoais ficam isoladas em arquivos novos (`src/personal/`, `tasks/personal/`) e o código do upstream recebe ganchos mínimos, para facilitar atualizações.
- Registre cada extensão nova na tabela do README.md.
- O remote do upstream se chama `upstream`. Nunca faça push para ele.
