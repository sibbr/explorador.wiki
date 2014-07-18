## Sejam bem vind@s à Wiki do portal-biodiversidade!

Esta Wiki descreve a estrutura geral do Portal de Dados de Biodiversidade do Sistema de Informação sobre a Biodiversidade Brasileira, o SiBBr. O portal é um esforço da equipe de desenvolvimento, alocada no Laboratório Nacional de Computação Científica, o LNCC, em Petrópolis-RJ.

Este portal tem como objetivo exibir todos os conjuntos de dados dos publicadores que participam da rede SiBBr, através da busca de seus dados nas instâncias da ferramenta Integrated Publishing Toolkit, o IPT, do Global Biodiversity Information Facility, o GBIF.

Portanto, o portal é um repositório de dados de biodiversidade, focado em registros de ocorrências de espécies, no qual os usuários - sejam leigos, gestores públicos ou pesquisadores científicos, etc. - podem realizar consultas em busca de dados e visualizar indicadores sobre a biodiversidade brasileira, com o objetivo de contribuir para a construção do conhecimento que permita o uso sustentável e responsável dos recursos do meio ambiente.

O código deste portal foi baseado no código produzido pela rede [Canadensys](http://www.canadensys.net), e está organizado da seguinte forma:

1. [portal-biodiversidade](github.com/sibbr/portal-biodiversidade): Código base do portal, comporta as funcionalidades do explorador geográfico de dados, busca com filtros, download dos dados, etc. Em termos de desenvolvimento, é o back end do portal.
2. [portal-web-theme](github.com/sibbr/portal-web-theme): Em termos de desenvolvimento, está relacionado à customização do front end do portal, especialmente temas, estilo, liguagem, etc.

É possível instanciar o portal para visualizar os seus dados. Caso seja este o seu interesse, mais informações disponíveis na página [Preparando o ambiente de desenvolvimento](https://github.com/sibbr/portal-biodiversidade/wiki/ambiente)

The Canadensys Explorer allows you to explore, filter, visualize and download all the specimen records published through the Canadensys network. All individual datasets are available on the Canadensys repository and via the Global Biodiversity Information Facility (GBIF) as well.

## Table of contents
### User documentation
* [Filters](wiki/Filters)
* [Download result](wiki/download-result)
* [Data processing](wiki/data-processing)

### Technical documentation
* [Customization](wiki/Customization) 
* [Internationalization (i18n)](wiki/Internationalization)
* [Architecture](wiki/Architecture)
* [Installation Guide](wiki/Guia-de-instala%C3%A7%C3%A3o)