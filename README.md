# Curso de MCP

Aprenda a criar servidores MCP (Model Context Protocol): do conceito à publicação, com um servidor que cresce a cada aula.

## O que você constrói

Um servidor de banco que responde a agentes de IA: saldo, tarifas e cadastro de contas. Começa com uma ferramenta e termina testado, protegido e pronto para publicar.

## Trilha

Siga na ordem. Cada aula usa o código da anterior e termina com um exercício.

| Aula | Pergunta que responde |
|---|---|
| `basics` | [O que é MCP e quando usar?](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-basics-readme-md) |
| `build` | [Como crio o primeiro servidor?](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-build-readme-md) |
| `capabilities` | [Ferramenta, recurso ou prompt: qual escolher?](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-capabilities-readme-md) |
| `connect` | [Como ligo o servidor ao agente?](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-connect-readme-md) |
| `design` | [Como faço o modelo escolher a ferramenta certa?](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-design-readme-md) |
| `errors` | [Como o agente se recupera de uma falha?](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-errors-readme-md) |
| `inspect` | [Como testo sem depender do modelo?](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-inspect-readme-md) |
| `protect` | [Como evito acesso e uso indevidos?](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-protect-readme-md) |
| `publish` | [Como entrego para outras pessoas?](https://ai.thiagoeti.dev/mcp#doc-mcp-guide-publish-readme-md) |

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
