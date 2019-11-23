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
    <th>Company</th>
    <th>Contact</th>
    <th>Country</th>
  </tr>
  <tr>
    <td>Alfreds Futterkiste</td>
    <td>Maria Anders</td>
    <td>Germany</td>
  </tr>
  <tr>
    <td>Centro comercial Moctezuma</td>
    <td>Francisco Chang</td>
    <td>Mexico</td>
  </tr>
  <tr>
    <td>Ernst Handel</td>
    <td>Roland Mendel</td>
    <td>Austria</td>
  </tr>
  <tr>
    <td>Island Trading</td>
    <td>Helen Bennett</td>
    <td>UK</td>
  </tr>
  <tr>
    <td>Laughing Bacchus Winecellars</td>
    <td>Yoshi Tannamuri</td>
    <td>Canada</td>
  </tr>
  <tr>
    <td>Magazzini Alimentari Riuniti</td>
    <td>Giovanni Rovelli</td>
    <td>Italy</td>
  </tr>
</table>`

Os endpoints podem ser vistos usando o Swagger

### Banco de Dados - [PostgreSQL](https://www.postgresql.org/) 
![](https://trello-attachments.s3.amazonaws.com/5d7f9097b3b2b64832dccee5/5db4a51ee275104c7bae7583/be75fab38796fba6997fbe510eab6f75/bdSakura.png)
