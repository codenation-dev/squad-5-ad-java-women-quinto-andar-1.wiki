Bem vindo ao Wiki do projeto realizado pela **squad-5** com muito amor para o programa **AceleraDev Java Women** da **Codenation** em parceria com o **Quinto Andar**!

# **Central de Erros**

## Objetivo
Em projetos modernos é cada vez mais comum o uso de arquiteturas baseadas em serviços ou microsserviços. Nestes ambientes complexos, erros podem surgir em diferentes camadas da aplicação (backend, frontend, mobile, desktop) e mesmo em serviços distintos. Desta forma, é muito importante que os desenvolvedores possam centralizar todos os registros de erros em um local, de onde podem monitorar e tomar decisões mais acertadas. Neste projeto vamos implementar um sistema para centralizar registros de erros de aplicações.

## A arquitetura do projeto é formada por:

### Backend - API
* Endpoints para serem usados pelo frontend da aplicação
* Endpoint que será usado para gravar os logs de erro em um banco de dados relacional

`<table>
  <tr>
    <th>URI</th>
    <th>Método</th>
    <th>Descrição</th>
  </tr>
  <tr>
    <td>/archive</td>
    <td>GET</td>
    <td>Procura todos os logs arquivados</td>
  </tr>
  <tr>
    <td>/archive/{id}</td>
    <td>GET</td>
    <td>Procura por um log arquivado por id</td>
  </tr>
  <tr>
    <td>/archive/{id}</td>
    <td>DELETE</td>
    <td>Deleta um log arquivado</td>
  </tr>
  <tr>
    <td>/archive/{id}/log</td>
    <td>GET</td>
    <td>Cria um log a partir de um log arquivado</td>
  </tr>
  <tr>
    <td>/logOccurrence</td>
    <td>GET</td>
    <td>Procura todos os logOccurrences</td>
  </tr>
  <tr>
    <td>/logOccurrence</td>
    <td>POST</td>
    <td>Cria um logOccurrence de um Tracked System</td>
  </tr>
  <tr>
    <td>/logOccurrence/{id}</td>
    <td>GET</td>
    <td>Busca um logOccurrence por id</td>
  </tr>
  <tr>
    <td>/logOccurrence/{id}</td>
    <td>DELETE</td>
    <td>Deleta logOccurrence de um Log id e Occurrence id</td>
  </tr>
  <tr>
    <td>/logOccurrence/{id}/archive</td>
    <td>GET</td>
    <td>Envia uma logOccurrence para arquivo</td>
  </tr>
  <tr>
    <td>/logOccurrence/{logId}/{occurrenceId}</td>
    <td>GET</td>
    <td>Busca todos os logOccurrences por Log id e Occurrence 
    id</td>
  </tr>
  <tr>
    <td>/logOccurrence/environment/{environment}</td>
    <td>GET</td>
    <td>Busca logOccurrences por filtro</td>
  </tr>
  <tr>
    <td>/login</td>
    <td>POST</td>
    <td>Cria um novo usuário</td>
  </tr>
  <tr>
    <td>/systemUser</td>
    <td>GET</td>
    <td>Busca todos os usuários</td>
  </tr>
  <tr>
    <td>/systemUser</td>
    <td>PUT</td>
    <td>Altera um dado do usuário</td>
  </tr>
  <tr>
    <td>/systemUser/{id}</td>
    <td>GET</td>
    <td>Busca um usuário por id</td>
  </tr>
  <tr>
    <td>/systemUser/{id}</td>
    <td>DELETE</td>
    <td>Deleta um usuário por id</td>
  </tr>
  <tr>
    <td>/tenant</td>
    <td>GET</td>
    <td>Busca todos os tenants</td>
  </tr>
  <tr>
    <td>/tenant</td>
    <td>POST</td>
    <td>Cria um tenant</td>
  </tr>
  <tr>
    <td>/tenant/{id}</td>
    <td>GET</td>
    <td>Busca tenants por id</td>
  </tr>
  <tr>
    <td>/trackedSystem</td>
    <td>GET</td>
    <td>Busca todos tracked systems</td>
  </tr>
  <tr>
    <td>/trackedSystem</td>
    <td>POST</td>
    <td>Cria um tracked system</td>
  </tr>
  <tr>
    <td>/trackedSystem</td>
    <td>PUT</td>
    <td>Altera um tracked system</td>
  </tr>
  <tr>
    <td>/trackedSystem</td>
    <td>DELETE</td>
    <td>Deleta um tracked system</td>
  </tr>
  <tr>
    <td>/trackedSystem/{id}</td>
    <td>GET</td>
    <td>Busca um tracked system por id</td>
  </tr>
  <tr>
    <td>/trackedSystem/{id}</td>
    <td>DELETE</td>
    <td>Deleta um tracked system por id</td>
  </tr>
  <tr>
    <td>/trackedSystem/name/{name}</td>
    <td>GET</td>
    <td>Busca um tracked system por nome</td>
  </tr>
  <tr>
    <td>/trackedSystem/tenant/{tenantId}</td>
    <td>GET</td>
    <td>Busca um tracked system por tenant</td>
  </tr>
  <tr>
    <td>/trackedSystem/token/{token}</td>
    <td>GET</td>
    <td>Busca um tracked system por token</td>
  </tr>
</table>`

Os endpoints podem ser vistos usando o Swagger

### Banco de Dados - [PostgreSQL](https://www.postgresql.org/) 
![](https://trello-attachments.s3.amazonaws.com/5d7f9097b3b2b64832dccee5/5db4a51ee275104c7bae7583/be75fab38796fba6997fbe510eab6f75/bdSakura.png)
