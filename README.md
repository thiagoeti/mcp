# Curso de MCP

Aprenda a criar servidores MCP (Model Context Protocol): do conceito à publicação, com um servidor que cresce a cada aula.

## O que você constrói

Um servidor de banco que responde a agentes de IA: saldo, tarifas e cadastro de contas. Começa com uma ferramenta e termina testado, protegido e pronto para publicar.

## Trilha

Siga na ordem. Cada aula usa o código da anterior e termina com um exercício.

| Aula | Pergunta que responde |
|---|---|
| [`basics`](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-basics-readme-md) | O que é MCP e quando usar? |
| [`build`](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-build-readme-md) | Como crio o primeiro servidor? |
| [`capabilities`](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-capabilities-readme-md) | Ferramenta, recurso ou prompt: qual escolher? |
| [`connect`](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-connect-readme-md) | Como ligo o servidor ao agente? |
| [`design`](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-design-readme-md) | Como faço o modelo escolher a ferramenta certa? |
| [`errors`](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-errors-readme-md) | Como o agente se recupera de uma falha? |
| [`inspect`](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-inspect-readme-md) | Como testo sem depender do modelo? |
| [`protect`](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-protect-readme-md) | Como evito acesso e uso indevidos? |
| [`publish`](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-publish-readme-md) | Como entrego para outras pessoas? |

Depois das aulas, veja o [exemplo completo](https://ai.thiagoeti.dev/mcp#doc-mcp-server-readme-md), com HTTP, ElysiaJS e PostgreSQL.

## Requisitos

- TypeScript básico
- [Bun](https://bun.sh) 1.x
- Node.js 22, 24 ou 26 em versão recente, para o Inspector

## Versões

| Item | Versão |
|---|---|
| Protocolo | revisão `2026-07-28` |
| SDK | `@modelcontextprotocol/server` 2.x |

O pacote antigo, `@modelcontextprotocol/sdk` 1.x, tem outra API. Tutorial que importa dele não serve para este curso.

## Referências

- [Especificação do MCP](https://modelcontextprotocol.io)
- [SDK TypeScript](https://github.com/modelcontextprotocol/typescript-sdk)
- [MCP no Claude Code](https://code.claude.com/docs/en/mcp)

## Licença

Veja [LICENSE](LICENSE).
