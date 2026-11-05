# Arquitetura

## Princípios

1. Site estático, sem backend, banco de dados ou credenciais.
2. Dados tratados como conteúdo versionável em JSON.
3. Interface de página única com âncoras semânticas e módulos independentes.
4. Análises identificadas como análise e números provisórios marcados visualmente.
5. Diagramas CSS/HTML próprios no lugar de telas internas, fotos sem autorização ou reprodução de ativos protegidos.

## Componentes

- `index.html`: composição das seções e acessibilidade estrutural.
- `styles.css`: tokens de cor, layout, bento grid, estados de foco, responsividade e preferências.
- `app.js`: funções pequenas por módulo; usa Chart.js somente para o dashboard.
- `data/*.json`: inventário inicial para futura migração para um CMS ou pipeline de atualização.

## Fluxo de atualização

Pesquisa → registro em `fontes.json` → classificação de confiabilidade → atualização de `indicadores.json` → revisão da nota metodológica → teste funcional → pacote.

## Limites

O portal não oferece autenticação, rastreamento real, consulta de sistemas do terminal, cotação contratual ou procedimento aduaneiro. Links externos sempre abrem o original em nova aba.
