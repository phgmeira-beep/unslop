# Instruções para o Claude

## PDFs enviados pelo usuário: markitdown

Quando o usuário mandar um PDF, pergunte antes se pode convertê-lo com o markitdown (a ferramenta `convert_to_markdown` do servidor MCP `markitdown`). Diga qual arquivo é e quantas páginas tem.

Use o markitdown só se ele não piorar o entendimento do texto:
- Funciona bem em PDF com texto selecionável, como diretrizes, artigos e apostilas.
- Não use em PDF escaneado nem em conteúdo cujo sentido está na imagem, como gráficos, curvas de ventilação, ECG, imagens de exame e fluxogramas. Nesses casos leia o PDF do jeito normal e avise o usuário.
- Se a conversão sair com tabelas quebradas, colunas embaralhadas ou texto faltando, avise e leia do jeito normal as páginas afetadas.

Depois de converter, faça uma avaliação curta com o usuário:
- Estime os tokens do texto convertido e compare com o custo aproximado da leitura normal do PDF, que manda cada página também como imagem.
- Diga o que se perdeu na conversão, se algo se perdeu.
