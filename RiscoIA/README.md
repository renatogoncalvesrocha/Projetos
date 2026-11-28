# RiscoIA — Inteligência Artificial Aplicada à Predição de Zonas de Risco em Sinistros de Trânsito

**Estudo de caso: Ribeirão Preto – SP**

## Visão geral

O RiscoIA é uma plataforma web voltada à análise e à estimativa de risco de sinistros de trânsito, com aplicação ao planejamento urbano e à segurança viária. O projeto integra registros de diferentes bases públicas, realiza procedimentos de tratamento e padronização dos dados e organiza as informações em uma infraestrutura com suporte a dados geográficos.

A solução considera as particularidades e limitações das bases públicas de sinistros, cuja cobertura e qualidade podem variar entre fontes e períodos.

## Dados e infraestrutura

O estudo utiliza registros do **InfoSiga (DETRAN-SP)** e da **RENAEST (Senatran)** referentes ao município de Ribeirão Preto–SP. Após o tratamento e a padronização, os dados são armazenados em banco de dados PostgreSQL com extensão PostGIS, permitindo operações e análises espaciais.

## Abordagem metodológica

A estimativa de risco é realizada em duas escalas:

- **Zonas:** divisão do município em 781 células, com dimensões aproximadas de 550 metros;
- **Vias:** estimativas com horizonte de 12 meses.

A metodologia compara uma referência baseada na média histórica de cada célula com modelos de aprendizado de máquina, incluindo gradient boosting com função de perda de Poisson. A avaliação utiliza backtesting temporal em quatro cortes, com procedimentos para evitar vazamento de informações futuras.

## Resultados reportados

Nos testes temporais descritos no projeto:

- A referência baseada na média histórica por célula apresentou desempenho superior ao modelo de gradient boosting nessa escala;
- Na previsão mensal por via, foi reportado erro de 15%, em comparação com 23% para a referência sazonal.

Esses resultados devem ser interpretados no contexto dos dados disponíveis, do desenho experimental e das métricas adotadas no estudo. Não representam garantia de desempenho em períodos ou contextos distintos.

## Recursos da plataforma

A plataforma apresenta os resultados por meio de mapas de calor, fichas de vias e zonas, comparação entre municípios e uma área dedicada à transparência sobre as limitações dos dados.

## Aplicação e limitações

O RiscoIA busca oferecer subsídios analíticos para estudos de segurança viária e para a identificação de áreas que possam merecer atenção preventiva. Suas estimativas constituem apoio à análise e **não substituem a avaliação técnica, institucional ou operacional dos órgãos responsáveis**.

A qualidade das estimativas depende da cobertura, consistência e atualização das bases públicas utilizadas, além da validação contínua dos procedimentos analíticos.

## Acesso ao projeto

- **Repositório do projeto:** https://github.com/dedez1nn/projeto_unifran

---

*Projeto de pesquisa e desenvolvimento aplicado, integrando inteligência artificial, ciência de dados, análise geoespacial e segurança viária.*