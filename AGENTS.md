

<!-- graphify-managed:start -->
## Graphify — mapa do projeto

- Para perguntas sobre o código, consulte primeiro `graphify query "<pergunta com nomes de símbolos>" --budget 1800`, a partir desta pasta, quando `graphify-out/graph.json` existir. Use `graphify path "A" "B"` e `graphify explain "símbolo"` para relações específicas.
- Se a consulta não encontrar o termo, tente nomes reais de arquivos/funções e confirme a resposta no código; o grafo é um índice, não uma garantia de cobertura completa.
- Se o grafo estiver ausente, execute `graphify update .` nesta raiz de projeto. Nunca indexe a pasta pessoal inteira.
- Após modificar código, execute `graphify update .` e confira o resultado. Depois atualize o catálogo compartilhado: `graphify global add graphify-out/graph.json --as gsr-mrv-protocol`. Faça adições ao catálogo em sequência.
- Se houver `graphify-out/wiki/index.md`, use-o para navegação geral. Leia o relatório completo apenas quando precisar de uma visão ampla.
- A configuração atual usa análise estrutural local. Conteúdo de PDFs, imagens e vídeos precisa de uma etapa semântica específica, quando solicitada.
<!-- graphify-managed:end -->
