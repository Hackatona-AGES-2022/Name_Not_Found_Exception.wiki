| [**Home**](home) |  [Configuração](configuracao) | [Arquitetura](arquitetura) |  [Data Base](banco_dados) | 
| :--------------: | :---------------------------: | :------------------: | :--------------: | :--------------------------: | :------------------------: | :--------------: | :---------------: | :--------------------: | :----------------------: |

# Banco de Dados

## Descrição

A modelagem, a documentação e a organização do banco de dados se situará nessa seção.



## Modelagem

### Esquema Lógico


**Schema:**

<img src="resources/images/esquemaConceitual.png">

## Implementação

### Schemas

Pensando no fluxo dos usuários, teremos dois tipos, loja e cliente. 
As lojas deverao criar um login para cadastras seus produtos em promocao. 
Os clientes precisarão criar um login para verificar promoçoes e efetuar compras. Utilizamos o Python para criar os perfis na parte de backend e VueJS para a parte de frontend.
A implementação do perfil segue o script definido no esquema lógico da sessão anterior.

#### SQLite

SQLite é uma biblioteca em linguagem C que implementa um banco de dados SQL. 
Programas que usam a biblioteca SQLite podem ter acesso a banco de dados SQL sem executar um processo SGBD separado.
SQLite é uma biblioteca que conecta de maneira rapida e independente em servidor proprio. 
A biblioteca SQLite lê e escreve diretamente no arquivo de banco de dados no disco.


```
