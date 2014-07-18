Este guia vai explicar os passos necessários para instalar e configurar o **portal-biodiversidade** no seu servidor.

# Dependências

Antes de instalar o portal-biodiversidade, é necessário instalar e configurar os seguintes softwares:

## Core system
* [Tomcat 8](http://tomcat.apache.org/)
* [Postgresql 9.2](http://www.postgresql.org/)
* [Postgis 2.1](http://postgis.net/)

## Bibliotecas locais
* [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access)

Esta biblioteca é análoga à camada de conexão ao banco de dados. Para instalar esta biblioteca localmente com o maven, faça um clone do código fonte. No terminal:

```bash
git clone git@github.com:Canadensys/canadensys-data-access.git
cd canadensys-data-access
mvn clean install
```
## Configurar a base de dados

O **portal-biodiversidade** exibe dados e consultas trazidas de uma base PostgreSQL ao qual ele se conecta.  Para aprender a configurar umaa base de dados a ser utilizada pelo portal, acesse a [Wiki do projeto portal-database](https://github.com/sibbr/portal-database/wiki). **Caso você já tenha uma base de dados pronta e povoada com registros, pule esta parte.**

## Adicione dados

O **portal-biodiversidade** atualmente trabalha com dados inseridos pela **ferramenta de colheita e indexação do Canadensys**, o [canadensys-harvester](https://github.com/Canadensys/canadensys-harvester). Entretanto, o portal-biodiversidade não depende da ferramenta de colheita em si, desde que os esquemas e regras da base de dados sejam respeitados. **Caso você já tenha uma base de dados pronta e povoada com registros, pule esta parte.**

## Map support

* [tile-server](https://github.com/sibbr/tile-server)

Para ter o suporte da ferramenta de visualização dos registros de ocorrência em um mapa, é necessário instanciar um tile-server do Windshaft. Para aprender como instalar, configurar e iniciar esta aplicação, [clique aqui](https://github.com/sibbr/tile-server/wiki)

# Construindo a aplicação

### Baixando o código fonte

```bash
git clone git@github.com:Canadensys/canadensys-explorer.git
```
# Configurar o portal-biodiversidade

## Propriedades
1. Crie o arquivo 'config/production/portal-config.properties' baseado no arquivo de exemplo 'portal-config.properties.example' utilizando os seus parâmetros.

Aqui, as configurações **mais importantes** a se observar e adaptar para uma customização são:

* Língua - línguas suportadas
* Conexão ao banco de dados - parâmetros de conexão à base de dados
* Servidor de e-mail - parâmetros de conexão ao servidor de e-mail para envio de mensagens aos usuários
* Tile-server - parâmetros de conexão ao tile-server para projeção dos pontos no mapa

2. Habilite o log, isto porde ser útil se a aplicação não estiver operando como o esperado. Crie o arquivo 'src/main/resources/log4j.properties' baseado no arquivo 'log4j.properties.example'.
3. O arquivo 'config/production/version.properties' é utilizado para armazenar a versão da aplicação. Este arquivo será automaticamente produzido pelo script Gradle quando a opção 'buildProduction' for utilizada. A versão da aplicação será utilizada para acessar recursos como arquivos JavaScript e CSS. Isto irá obrigar os navegadores a pegar a versão mais atual dos arquivos sempre que uma nova versão da aplicação for compilada.

Para construir a aplicação, basta executar no terminal o seguinte comando, no diretório raiz do projeto portal-biodiversidade
```
gradle clean buildProduction
```

Testes
-----

Para realizar os testes unitários, basta executar no terminal o seguinte comando, no diretório raiz do projeto portal-biodiversidade

```
gradle clean test
```