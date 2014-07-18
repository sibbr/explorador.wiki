Este guia vai explicar os passos necessários para instalar e configurar o **portal-biodiversidade** no seu servidor.

# Dependências

Antes de instalar o portal-biodiversidade, é necessário instalar e configurar os seguintes softwares:

## Ferramentas de sistema
* [Java 1.6 (JDK)](https://java.com/download)
* [Tomcat 8](http://tomcat.apache.org/)

## Bibliotecas locais
* [portal-web-theme](https://github.com/sibbr/portal-web-theme)
* [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access)

### portal-web-theme

Esta biblioteca é responsável pelos componentes de front-end do portal-biodiversidade, como internacionalização, estilos, etc. Para instalar esta biblioteca localmente, acesse a [wiki de instalação do portal-web-theme](https://github.com/sibbr/portal-web-theme/wiki)

### Canadensys-data-access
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

## Suporte a mapas

* [tile-server](https://github.com/sibbr/tile-server)

Para ter o suporte da ferramenta de visualização dos registros de ocorrência em um mapa, é necessário instanciar um tile-server do Windshaft. Para aprender como instalar, configurar e iniciar esta aplicação, [clique aqui](https://github.com/sibbr/tile-server/wiki). Quando concluir esta etapa, siga para o próximo passo. **Caso você já tenha um tile-server pronto e conectado à base de dados povoada com registros, pule este passo.**

# Construindo a aplicação

Após concluir com sucesso todos os passos anteriors, siga os passos para construir a aplicação [clicando aqui](https://github.com/sibbr/portal-biodiversidade/wiki/Construindo-a-aplica%C3%A7%C3%A3o). 