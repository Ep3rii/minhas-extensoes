# Política de Clean Code

Vale para todo código **novo ou alterado** em qualquer extensão desta pasta. O código herdado do upstream não é reescrito só para seguir a política. Ele é refatorado quando uma melhoria precisar tocá-lo.

1. **Tamanho de arquivos e funções:** Mantenha arquivos enxutos (idealmente até 200–300 linhas; evite passar disso). Cada função deve caber em uma única leitura rápida, ter um objetivo claro e ser curta o bastante para ser entendida sem rolagem excessiva.
2. **Responsabilidade única (SRP):** Cada classe, componente ou módulo principal deve ter uma única responsabilidade e ficar em seu próprio arquivo. Nunca agrupe múltiplas classes no mesmo arquivo.
3. **Nomes únicos e buscáveis:** Use nomes específicos, descritivos e fáceis de localizar com `grep` ou busca textual. Evite nomes genéricos (`data`, `helper`, `utils`, `handle`, `temp`) ou abreviações ambíguas.
4. **Comentários de contexto (sem óbvios):** Explique o *porquê* de decisões não óbvias, regras de negócio ou restrições técnicas. Nunca escreva comentários que apenas repetem o que o código já diz.
5. **Tipagem explícita:** Declare tipos explícitos nas assinaturas de funções, parâmetros, retornos e estruturas públicas. Evite `any`, tipos implícitos frágeis ou inferências obscuras nas bordas do sistema.
6. **Não se repita (DRY):** Extraia lógica duplicada para funções, módulos ou helpers reutilizáveis quando houver repetição real de comportamento ou regra — sem criar abstrações prematuras para casos únicos.
7. **Test-Driven Development (TDD):** Ao implementar novas funcionalidades ou corrigir bugs, escreva ou atualize os testes primeiro (falhando pelo motivo esperado), implemente o código mínimo necessário para passar e então refatore mantendo os testes verdes.
8. **Estrutura de pastas previsível:** Organize os arquivos por domínio, feature ou camada de forma consistente e previsível. Coloque cada novo arquivo no diretório correspondente ao seu papel no projeto.
9. **Injeção de dependência:** Receba dependências externas (clientes HTTP, bancos, repositórios, relógio, logger) via parâmetros ou construtor em vez de instanciá-las hardcoded dentro da classe ou função.
10. **Sem aninhamento profundo:** Use *guard clauses* e retornos antecipados para eliminar `else` desnecessários. Mantenha no máximo 2 níveis de aninhamento.
11. **Erros com contexto:** Sempre que lançar ou retornar um erro de validação/formato/estado, inclua o contexto relevante, o valor recebido (quando seguro) e o formato ou condição esperada.
12. **Formatação automática:** Respeite estritamente a formatação, o linter e as convenções de estilo configuradas no projeto em todo código gerado ou editado.
13. **Logs estruturados:** Use logging estruturado (campos/chave-valor ou JSON consistente, com contexto como IDs de operação/entidade) em vez de strings soltas concatenadas. Nunca registre segredos, tokens ou dados sensíveis.
