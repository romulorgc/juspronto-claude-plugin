# Marketplace do JusPronto para o Claude

Esta pasta é a raiz de um marketplace Git com um plugin, `juspronto` (conector do escritório e 21 rotinas de advogado). Para o administrador de uma organização Team ou Enterprise instalar:

1. Publique esta pasta como a raiz de um repositório Git (GitHub ou GitLab). O arquivo `.claude-plugin/marketplace.json` tem de ficar na raiz.
2. No Claude, abra Organization settings, Plugins & skills, e adicione o repositório como marketplace. A sincronização lê o `marketplace.json`.
3. Marque o plugin `juspronto` como "Installed by default" (já vem instalado para todos) ou "Required" (não dá para remover).
4. Cada pessoa entra com a própria conta do JusPronto na primeira vez que o Claude usar uma ferramenta. O plugin não carrega credencial nenhuma.

Em uma conta individual ou no Claude Code: `/plugin marketplace add <endereço do repositório>` e depois `/plugin install juspronto@juspronto`.

As rotinas e as permissões de cada uma estão em `juspronto/README.md`. A pasta `juspronto/` é o plugin; o que muda o comportamento são os arquivos `skills/*/SKILL.md`.

## Submissão como Pacote de Plugins oficial no Diretório do Claude (`claude.ai/directory/manage`)

O envio oficial no portal da Anthropic (`https://claude.ai/directory/manage/new/plugin`) funciona por repositório GitHub (sem upload de arquivo ZIP no portal) e pode ser pareado ao conector MCP já publicado (`https://api.juspronto.com.br/api/mcp`) dentro da mesma organização:

1. Verifique manifestos, ícone, licença, links legais e catálogo no teste automatizado (`backend/src/__tests__/claude-plugin-manifest.test.ts`) e execute `node integracoes/claude-plugin/scripts/empacotar-plugin-zip.mjs --dry-run`.
2. Publique o conteúdo de `integracoes/claude-plugin/` em um repositório GitHub público dedicado (para manter o monorepo principal privado; na etapa de validação o portal aceita acesso via Claude GitHub App, mas a listagem pública exige repositório público).
3. No formulário `claude.ai/directory/manage/new/plugin`: informe o repositório GitHub e, se estiver em subpasta, o caminho `juspronto` e a branch monitorada; valide origem, conteúdo, tratamento de dados e conformidade.
4. O pacote já declara `juspronto/.claude-plugin/plugin.json` com `"license": "UNLICENSED"`, `juspronto/LICENSE`, `"icon": "./icon.svg"`, `"privacyPolicyUrl": "https://juspronto.com.br/privacidade"`, `"termsOfServiceUrl": "https://juspronto.com.br/termos"`, `"documentationUrl": "https://juspronto.com.br/developers"` e `"supportUrl": "https://juspronto.com.br/contato"`.
