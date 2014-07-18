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

Pronto! Com isso, esta biblioteca estará instalada com sucesso e pronta para ser utilizada pelo portal-biodiversidade no momento da compilação. Siga para o próximo passo!

## Configurar a base de dados

O **portal-biodiversidade** exibe dados e consultas trazidas de uma base PostgreSQL ao qual ele se conecta.  Para aprender a configurar umaa base de dados a ser utilizada pelo portal, acesse a [Wiki do projeto portal-database](https://github.com/sibbr/portal-database/wiki). **Caso você já tenha uma base de dados pronta e povoada com registros, pule este passo.**

## Adicione dados

O **portal-biodiversidade** atualmente trabalha com dados inseridos pela **ferramenta de colheita e indexação do Canadensys**, o [canadensys-harvester](https://github.com/Canadensys/canadensys-harvester). Entretanto, o portal-biodiversidade não depende da ferramenta de colheita em si, desde que os esquemas e regras da base de dados sejam respeitados. **Caso você já tenha uma base de dados pronta e povoada com registros, pule este passo.**

## Map support

* [tile-server](https://github.com/sibbr/tile-server)

Para ter o suporte da ferramenta de visualização dos registros de ocorrência em um mapa, é necessário instanciar um tile-server do Windshaft. Para aprender como instalar, configurar e iniciar esta aplicação, [clique aqui](https://github.com/sibbr/tile-server/wiki). Quando concluir esta etapa, siga para o próximo passo. **Caso você já tenha um tile-server pronto e conectado à base de dados povoada com registros, pule este passo.**

# Construindo a aplicação

### Baixando o código fonte

```bash
git clone git@github.com:sibbr/portal-biodiversidade.git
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

## Compilando o código

É necessário tanto o maven quanto o gradle instalados para construir o código da aplicação.

### Gradle

O portal-biodiversidade utiliza o [Gradle](http://www.gradle.org/) como ferramenta de gestçai de construção.
A versão sugerida é a 1.10+. Para instalar o gradle em distribuições GNU/Linux baseadas em Ubuntu:

```bash
sudo aptitude install gradle
```

### Testes

Para realizar os testes unitários, basta executar no terminal o seguinte comando, no diretório raiz do projeto portal-biodiversidade:

```
gradle clean test
```

É possível realizar testes de integração e executar alguns testes automatizados em uma janela do navegador (Firefox). O Firefox deve estar instalado na máquina em que os testes de integração sejam executados. Atualizações do navegador podem quebrar alguns testes, especialmente quando envolvem JavaScript. *Às vezes, o processo Gradle pode falhar em encerrar quando os testes terminarem de executar*. Para executar os testes de integração, execute no terminal:

```bash
gradle clean --daemon runIntegrationTest
```

### Construção (build)

Para construir a aplicação, basta executar no terminal o seguinte comando, no diretório raiz do projeto portal-biodiversidade:

```bash
gradle clean buildProduction
```

Uma alternativa prática para o ambiente de desenvolvimento é a utilização do script [deploy](https://github.com/sibbr/portal-biodiversidade/blob/master/deploy). Abra o arquivo, edite de acordo com as suas configurações de ambiente. O script conta com um **--help** que descreve a sua utilização. Este script realiza as seguintes funções:

1. Derruba o servidor tomcat da aplicação, caso esteja ligado
2. Compila o código
3. Remove arquivos temporários e de trabalho do build anterior do servidor tomcat
4. Move o .war compilado do diretório target/ para o diretório webapps/ do servidor tomcat
5. Reinicia o servidor tomcat
6. Limpa o cache do servidor redis local

'**Observação:** Durante a compilação(2), o processo pede uma confirmação no console sobre a versão do projeto, que o usuário deve responder usando o teclado, com "y" para prosseguir, ou "n" para cancelar.'