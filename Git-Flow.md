Nossa squad optou por realizar um fluxo do git flow para nos ajudar na organização do projeto,e ter total controle do que será produzido.

A **master** irá conter todo o código já testado, versionado que será entregue ao cliente.

A **develop** é onde todo o fluxo de desenvolvimento irá ocorrer antes de fazer o merge na master. 
Esta branch deve sempre conter o código mais atual, 

As branchs de **feature** seram ramificadas tendo a develop como base, e é nesse tipo de branch que deve ocorrer o desenvolvimento.

![](https://trello-attachments.s3.amazonaws.com/5d7f9097b3b2b64832dccee5/5dd93eb3df598d184b97a48f/3a18814fac14e280c8a197c68127204a/WhatsApp_Image_2019-11-23_at_11.34.41.jpeg)

Utilizamos o seguinte Git Flow:

* Criar branch dev a partir da branch master
* Criar branch da atividade a partir da dev
   * Nomenclatura:
       * feature-nomeAtividade
* Realizar Pull Request da branch filha para a pai, ao finalizar o desenvolvimento
   * foi bloqueado o commit nas branchs master e dev, então obrigatóriamente é necessário abrir um pull request para realizar o merge
   * minimo de duas aprovações de code review do pull request para que o pull request seja completado
* Deletar branch do desenvolvimento após o Pull Request
* No final de todo o desenvolvimento, realizar Pull Request da dev para a Master
    * isso só deve acontecer após todo o desenvolvimento finalizado, entrega do projeto

Exemplo gráfico
![](https://trello-attachments.s3.amazonaws.com/5d7f9097b3b2b64832dccee5/5dd93eb3df598d184b97a48f/a2ec35d36d513b4ae32e4a01aa1ec413/gitflow.png)
