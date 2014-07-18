Comportamento dos filtros e descrições
--------------------------------------

## Sugestão
Para alguns filtros, uma lista de valores sugeridos aparece na caixa de busca. Esta lista está populada com os 10 valores com maior quantidade de registros correspondentes ao filtro (ex.: 10 famílias com mais registros).

O "top 10" é calculado com base no número de ocorrências às quais e aplica este filtro. Quando o usuário **começa a digitar**, a lista é atualizada automaticamente com os valores que começam com os caracteres entrados pelo usuário. Por exemplo, as 10 famílias com mais registros que começam com "ca". O usuário pode então selecionar valores da lista. Isso fará com que a caixa de filtros seja populada com o filtro selecionado. A lista com sugestões é apenas para auxiliar o usuário. Para alguns filtros, o usuário pode submeter um valor incompleto se ele assim o desejar (ex.: "Ros").

## Traduções de filtros
Para pesquisar os dados, os filtros selecionados são transformados em "queries". Para fazer isso, uam regra simples é aplicada: todos os critérios são separados por **'OR'** caso pertençam a um mesmo campo, e por um **'AND'**, caso contrário. 

Assim, se um usário utiliza o filtro "Reino" = 'Animalia', "País" = 'Canadá', "País" = 'Noruega', a consulta será interpretada como:

``` `kingdom = 'Animalia' AND (country = 'Canada' OR country = 'Norway')`. ```

## Filtros suportados e comportamento
Seção|Filtro|Termo DarwinCore|Observações|
:-----------|:-----------|:-----------|:-----------|
Conjunto de dados|Institution|institutioncode|apenas seleção
Conjunto de dados|Dataset name|datasetname|apenas seleção
Espécime|Collection code|collectioncode|apenas seleção
Espécime|Catalognumber|catalognumber|%_
Espécime|Collector|recordedby|%_%, sugestões
Espécime|Collector number|recordnumber|%_
Classificação|Scientific name|scientificname|_%, sugestões
Classificação|Kingdom|kingdom|apenas sugestões
Classificação|Phylum|phylum|apenas sugestões
Classificação|Class|class|apenas sugestões
Classificação|Order|order|apenas sugestões
Classificação|Family|family|apenas sugestões
Classificação|Taxon rank|taxonrank|apenas sugestões
Localização|Continent|continent|apenas sugestões
Localização|Country|country|apenas sugestões
Localização|State/Province|stateprovince|apenas sugestões
Localização|County|county|apenas sugestões
Localização|Locality|locality|%_%
Localização|Altitude|minimumelevationinmeters,maximumelevationinmeters|exato, entre
Data|Date|eventdate|exato, entre
Extra|Coordinates|-|booleano
Extra|Image(s)|-|booleano

Legenda: %\_ = termina com, \_% = começa com, %\_% = contém