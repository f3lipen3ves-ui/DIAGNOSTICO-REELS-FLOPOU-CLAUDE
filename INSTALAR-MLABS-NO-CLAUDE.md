# Instalar a mLabs no Claude

A ferramenta do vídeo é a **mLabs**. Ela não é um repositório do GitHub para baixar: é um serviço com servidor MCP remoto, incluso na assinatura da mLabs (beta), que se conecta ao Claude pelo endereço oficial:

`https://mcp.mlabs.io/mcp`

Pré-requisito: conta na mLabs com as redes conectadas (teste grátis sem cartão, segundo a mLabs) e login para autorizar.

## No Claude Code (terminal)
```bash
claude mcp add --transport http mlabs https://mcp.mlabs.io/mcp
```
Depois, dentro do Claude Code, rode `/mcp` e autentique com o login da mLabs.

## No Claude.ai
1. Personalizar → Conectores → Adicionar → Personalizado → Web
2. Nome: `mLabs` — endereço: `https://mcp.mlabs.io/mcp`
3. OAuth client: Register automatically → Add
4. Entre com o login da mLabs e autorize
5. Na conversa: + → Conectores → ativar mLabs

## Teste depois de conectar (só leitura)
"Liste os perfis conectados na minha conta mLabs. Não altere nada."

Fonte oficial: https://mlabs.io/blog/claude-mcp/ e https://mcp.mlabs.io/
