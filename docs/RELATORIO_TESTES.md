# Relatório de testes

Data: 05/11/2026

## Verificações realizadas

- Estrutura de arquivos: aprovada; HTML, CSS, JS, JSON e documentação presentes.
- JavaScript: revisão estática de sintaxe e de seletores; módulos sem dependência de backend.
- Navegação: âncoras, menu mobile, voltar ao topo, tema, contraste e tamanho de fonte implementados.
- Dashboard: troca de visões, tabela acessível, exportação CSV e exportação PNG implementadas.
- Jornada: abas de importação/exportação, seleção de etapas e detalhes atualizados dinamicamente.
- Simulador: cálculo reproduzível por tarifa × dias/frações e aviso de estimativa.
- Biblioteca, glossário e quiz: busca, filtro, feedback e progresso implementados.
- Conteúdo sensível: fotos e áudio fornecidos não foram incluídos na publicação.
- Responsividade: regras explícitas para mobile, tablet, desktop e telas largas.
- Acessibilidade: skip link, foco visível, labels, tabela com cabeçalhos, `aria-live`, `prefers-reduced-motion` e alternativas textuais.

## Limitações

- Não havia navegador automatizado disponível no ambiente para captura Playwright.
- Não foi feita validação visual em dispositivos físicos.
- URLs externas foram pesquisadas e registradas, mas podem mudar ou exigir acesso/rede.
- Chart.js, fontes e ícones são carregados por CDN; o conteúdo textual permanece funcional sem esses recursos.
- A transcrição automática do áudio não foi produzida porque não havia Whisper ou ferramenta equivalente instalada.
