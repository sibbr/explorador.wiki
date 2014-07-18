Este guia vai explicar os passos necessários para instalar o portal-biodiversidade no seu servidor.

# Dependências
Antes de instalar o portal-biodiversidade, é necessário instalar e configurar os seguintes softwares:
## Core system
* [Tomcat 8](http://tomcat.apache.org/)
* [Postgresql 9.2](http://www.postgresql.org/)
* [Postgis 2.1](http://postgis.net/)

## Map support
* [Windshaft](https://github.com/Vizzuality/Windshaft)
* [tile-server](https://github.com/Canadensys/tile-server)

Para um guia de instalação do Windshaft, acesse [Configurando o Windshaft](https://github.com/sibbr/portal-biodiversidade/wiki/Configurando-o-Windshaft)

# Configurar o portal-biodiversidade
## Fonte
Saiba como configurar o código fonte na sessão [Configurando o código fonte](https://github.com/Canadensys/canadensys-explorer/wiki/SourceSetup)

## Configurar a base de dados
Saiba como configurar a base de dados utilizada pelo portal na sessão [Configurando o banco de dados](https://github.com/Canadensys/canadensys-explorer/wiki/PostgreSQL-Setup)

## Configurações

1. Crie o arquivo 'config/production/portal-config.properties' baseado no arquivo de exemplo 'portal-config.properties.example' utilizando os seus parâmetros.
2. O arquivo 'config/production/version.properties' é utilizado para armazenar a versão da aplicação. Este arquivo será automaticamente produzido pelo script Gradle quando a opção 'buildProduction' for utilizada. A versão da aplicação será utilizada para acessar recursos como arquivos JavaScript e CSS. Isto irá obrigar os navegadores a pegar a versão mais atual dos arquivos sempre que uma nova versão da aplicação for compilada.
3. Habilite o log, isto porde ser útil se a aplicação não estiver operando como o esperado. Crie o arquivo 'src/main/resources/log4j.properties' baseado no arquivo 'log4j.properties.example'.

# Adicione dados
O portal-biodiversidade atualmente trabalha com dados inseridos pela ferramenta de colheita e indexação do Canadensys, o [canadensys-harvester](https://github.com/Canadensys/canadensys-harvester). Entretanto, o portal-biodiversidade não depende da ferramenta de colheira em si, desde que os esquemas e regras da base de dados sejam respeitados.
