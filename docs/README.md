# GRU Cargo LAB

Portal estático educacional sobre inteligência logística aeroportuária no GRU Airport. O projeto é independente e usa fontes públicas com recorte de pesquisa em 05/11/2026.

## Executar localmente

Abra `index.html` diretamente no navegador ou sirva a pasta com qualquer servidor estático:

```powershell
python -m http.server 8080
```

Depois acesse `http://localhost:8080`.

## Estrutura

- `index.html`: página única e módulos do portal.
- `assets/css/styles.css`: design system responsivo, modo escuro e acessibilidade visual.
- `assets/js/app.js`: navegação, fluxos, Chart.js, CSV/PNG, simulador, glossário, quiz e biblioteca.
- `data/`: indicadores, fontes, documentos, vídeos, glossário e quiz em JSON.
- `docs/`: arquitetura, pesquisa, testes e confidencialidade.

## Atualização de conteúdo

Atualize primeiro `data/fontes.json` e só depois os indicadores que dependem da fonte. Preserve o campo `status` e o universo metodológico de cada série. Nunca misture TECA faturado, carga recebida/embarcada, courier ou carga aeroportuária total sem documentação compatível.

O gráfico de referência é renderizado no `assets/js/app.js` para facilitar o uso sem backend. O código inclui uma cópia curta de dados para a experiência; ao atualizar, mantenha `data/indicadores.json` como registro principal.

## Dependências

O site é buildless e não requer Node.js. Usa Google Fonts, Bootstrap Icons e Chart.js por CDN. Se a rede estiver indisponível, o conteúdo textual continua disponível; o gráfico depende do carregamento de Chart.js.

## Publicação

Hospedagem estática: publique a raiz do projeto ou a pasta `dist` gerada para entrega. O arquivo `robots.txt` não autoriza rastreamento por padrão enquanto o conteúdo estiver em validação.
