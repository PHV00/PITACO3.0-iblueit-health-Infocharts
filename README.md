# I Blue It Health InfoCharts — extensão PITACO 3.0

## Contribuições da extensão

Resultados e Comparativos com séries de fluxo respiratório, BPM, SpO₂ DEMO e PPG RED/IR; consumo da API por HTTPS e tratamento de séries ausentes. A predição de setup e funcionalidades anteriores pertencem ao projeto original.

**Aplicação publicada:** [Resultados](https://iblueit-health-infocharts-cqcfckepc9cma7fq.switzerlandnorth-01.azurewebsites.net/plataforma/resultados) · [Comparativos](https://iblueit-health-infocharts-cqcfckepc9cma7fq.switzerlandnorth-01.azurewebsites.net/plataforma/comparativo). A consulta requer autorização.

## Executar e testar

Node.js 22 conforme CI. React 16 e MUI 5 são dependências legadas; a instalação usa `--legacy-peer-deps` conforme workflow.

```bash
npm install --legacy-peer-deps
cp src/providers/_config.template.js src/providers/_config.js
cp .env.template .env.local
npm start
```

Configure `REACT_APP_BASE_URL_I_BLUE_IT` em `.env.local` com a API de teste autorizada terminada em `/api`. Não inclua tokens ou segredos no frontend.

```bash
CI=true npm run test -- --watchAll=false
PUBLIC_URL=/ npm run build
```

[Referências frontend](docs/PITACO3_FRONTEND_REFERENCES.md) · [Marco 04](docs/MARCO_04_ENCERRAMENTO.md) · [Hospedagem Azure](docs/AZURE_REACT_STATIC_HOSTING.md) · [CI/CD](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/actions) · [Escopo Sonar](docs/SONAR_SCOPE_PORTFOLIO.md).

## Ecossistema, autoria e documentação

A extensão PITACO 3.0 integra o projeto de pesquisa original [UDESC-LARVA](https://github.com/UDESC-LARVA), cujas contribuições e propriedade intelectual são preservadas. A oximetria SpO₂ DEMO é experimental, não calibrada e sem finalidade clínica.

[Portal e RFC](https://github.com/PHV00/RFC-IBlueIt-Pitaco3.0-Multimodal) · [Arquitetura](https://github.com/PHV00/RFC-IBlueIt-Pitaco3.0-Multimodal/blob/main/docs/ARQUITETURA.md) · [Observabilidade](https://github.com/PHV00/RFC-IBlueIt-Pitaco3.0-Multimodal/blob/main/docs/OBSERVABILIDADE.md) · [Firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE) · [Backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side) · [Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow) · [Frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts).

## Licenciamento

[MIT](LICENSE) limitada às contribuições autorais licenciáveis da extensão; código e assets herdados não são relicenciados. A ausência de licença explícita na origem não concede autorização de redistribuição. Avisos de terceiros permanecem em vigor.

---
## Documentação original (referência histórica)

## I Blue It 5.0 Health InfoCharts 🐬
**[UDESC-LARVA](https://github.com/UDESC-LARVA)** 

## Sobre
Este Repositório contém o módulo *Front-end* (aplicação de métricas analíticas de fisioterapia) da versão 5.0 do Ecosistema I Blue It.

• Acesse o site: [I Blue It Health InfoCharts](https://www.iblueit.com.br)

### Repositório GitHub I Blue It 5.0 Flow Psicofisiológico

- [I Blue It](https://github.com/UDESC-LARVA/iblueit-psychophysiological-flow)

## Resumo

O "I Blue It: Health InfoCharts" oferece uma interface que permite a terapeutas e pacientes visualizarem gráficos detalhados sobre a saúde e o progresso das sessões de reabilitação. Esses gráficos são gerados com base em dados coletados durante as sessões de fisioterapia, possibilitando um acompanhamento contínuo e uma análise do desenvolvimento do tratamento.

Com a atualização do ecossistema I Blue It para a versão 5.0, o sistema  I Blue It Health InfoCharts introduz um novo recurso: *a predição do setup do exergame.*

O sistema de predição de setup do exergame é um módulo que utiliza técnicas de aprendizado de máquina para prever e recomendar os parâmetros ideais para as sessões de reabilitação respiratória. Ele analisa dados históricos de pacientes anteriores para personalizar o tratamento de novos pacientes ou redefinir planos de treinamento para sessões futuras. A predição automatizada, combinada com a possibilidade de ajustes manuais pelo terapeuta, garante que o exergame seja adaptado às necessidades específicas de cada paciente.
