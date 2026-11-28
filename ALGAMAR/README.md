# ALGAMAR

**Plataforma de Estimativa de Risco de Florações de Algas Nocivas no Litoral do Estado de São Paulo**

## Visão geral

As florações de algas nocivas (FANs) constituem um desafio ambiental e de saúde pública. Esses eventos podem comprometer a qualidade da água, afetar organismos marinhos e causar impactos em atividades econômicas costeiras. Sua ocorrência resulta da interação entre características dos organismos e condições ambientais e oceanográficas, tornando relevante o desenvolvimento de ferramentas de apoio à antecipação e ao monitoramento desses episódios.

O **Algamar** é uma plataforma destinada à estimativa do risco de floração de algas nocivas no litoral do estado de São Paulo. A solução integra informações de sensoriamento remoto, variáveis ambientais e registros documentados de ocorrências, utilizando técnicas de engenharia de atributos e modelos supervisionados de classificação.

## Objetivo

Desenvolver uma plataforma computacional capaz de integrar diferentes fontes de dados ambientais e históricos para estimar o risco de ocorrência de florações de algas nocivas, contribuindo para a priorização do monitoramento costeiro.

## Dados e metodologia

A metodologia contempla:

- Aquisição e tratamento de dados do **Copernicus Marine Service**;
- Integração de informações de precipitação provenientes do **Open-Meteo**;
- Utilização de bases documentadas de ocorrências;
- Engenharia de atributos (*feature engineering*);
- Aplicação de modelos supervisionados de classificação para estimativa de risco.

## Arquitetura tecnológica

A solução reúne os seguintes componentes:

- **Machine Learning:** pipelines desenvolvidos em Python;
- **API de inferência:** FastAPI;
- **Backend:** Node.js, TypeScript e Express;
- **Banco de dados:** PostgreSQL;
- **Frontend:** HTML, CSS e JavaScript.

## Repositórios do projeto

O desenvolvimento está organizado em repositórios específicos para os diferentes componentes:

- **Frontend:** [FrontEnd_Algamar](https://github.com/TulioMedeirosBorges/FrontEnd_Algamar)
- **Backend:** [Algamar-Backend](https://github.com/JaoRufo/Algamar-Backend)
- **Machine Learning:** [AlgaMar_MachineLearning](https://github.com/joaopetruz/AlgaMar_MachineLearning)

## Resultados preliminares

Em resultados operacionais preliminares, relatórios emitidos em outubro de 2026 abrangeram **14 municípios** e apresentaram probabilidade média estimada de aproximadamente **75%**.

Esses valores correspondem às estimativas produzidas pela plataforma no contexto de sua operação preliminar. Não devem ser interpretados, isoladamente, como confirmação da ocorrência de florações ou como evidência de desempenho preditivo validado.

## Considerações e validação

O Algamar busca oferecer subsídios computacionais para apoiar a priorização do monitoramento costeiro. A confiabilidade das estimativas ainda requer validação quantitativa independente, incluindo comparação com dados biológicos e toxicológicos. Essa etapa é necessária para avaliar o desempenho dos modelos e delimitar adequadamente o alcance de sua aplicação.

---

*Este repositório apresenta a descrição institucional e técnica do projeto. Os códigos-fonte e componentes de desenvolvimento estão organizados nos repositórios específicos indicados acima.*
