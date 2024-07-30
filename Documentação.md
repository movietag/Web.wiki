# Documentação do Sistema - Movie Tag

## Minimundo

O sistema proposto para "Movie Tag" conterá as informações aqui detalhadas. Das produções audiovisuais serão armazenados id e o id da API. Das tags serão armazenados id e nome. Dos comentários devem ser armazenados id, o texto e a data/hora que o comentário foi feito. Dos usuários devem ser armazenados id, email, usuario, senha e o caminho da imagem de perfil no servidor. Das listas serão armazenadas o nome e o id. Ao avaliar uma produção, será guardado a porcentagem que o usuário deu àquela produção. Ao acessar uma produção ou tag, será armazenada a data/hora.

Usuários podem avaliar, acessar e comentar produções; acessar, favoritar e avaliar as tag; acessar e criar novas listas. 

## Histórias de Usuário

| **ID** | **Ator**       | **História**                                                                                     | **Motivação**                                            | **Prioridade** | **Complexidade** | **Status**    |
|--------|----------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------|----------------|------------------|---------------|
| 1      | Cliente        | Como cliente, eu quero poder fazer login                                                        | Para acessar minha conta de forma segura                | Could          | Média            | Em Andamento  |
| 2      | Cliente        | Como cliente, eu quero editar meu perfil                                                         | Para manter minhas informações atualizadas              | Could          | Média            | Pendente      |
| 3      | Cliente        | Como cliente, eu quero poder pesquisar por produções                                             | Para acessar os dados das produções                      | Must           | Alta             | Em Andamento  |
| 4      | Cliente        | Como cliente, eu quero poder criar novas listas                                                 | Para guardar as produções que tenho interesse            | Should         | Média            | Pendente      |
| 5      | Cliente        | Como cliente, eu quero poder criar comentários em produções                                       | Para interagir com os usuários nas produções e expor a minha opinião sobre a produção | Could          | Média            | Pendente      |
| 6      | Cliente        | Como cliente, eu quero poder criar tags nas produções                                            | Para poder encontrar estas produções por meio das Tags   | Must           | Média            | Pendente      |
| 7      | Cliente        | Como cliente, eu quero visualizar produções                                                       | Para ver os dados das produções, em detalhes             | Must           | Baixa            | Entregue      |
| 8      | Cliente        | Como cliente, eu quero acessar as Tags                                                            | Para ver os principais filmes relacionados àquela tag    | Must           | Média            | Em Andamento  |
| 9      | Cliente        | Como cliente, eu quero poder avaliar as Tags                                                     | Para definir se aquela tag é coerente ou não com a produção que assisti | Should         | Média            | Em Andamento  |
| 10     | Cliente        | Como cliente, eu quero poder acessar o perfil de cada integrante das produções                   | Para ver os dados desses integrantes                     | Should         | Baixa            | Em Andamento  |
| 11     | Cliente        | Como cliente, eu quero interagir com os comentários das produções                                 | Para expressar a minha opinião sobre o comentário        | Could          | Média            | Pendente      |
| 12     | Cliente        | Como cliente, eu quero poder avaliar as produções                                                | Para expressar a minha opinião sobre a produção          | Could          | Média            | Pendente      |
| 13     | Cliente        | Como cliente, eu quero favoritar tags                                                             | Para salvar as minhas tags favoritas                     | Could          | Baixa            | Pendente      |
| 14     | Visitante      | Como visitante, eu quero visualizar produções                                                     | Para ver os dados das produções, em detalhes             | Must           | Baixa            | Entregue      |
| 15     | Visitante      | Como visitante, eu quero poder pesquisar por produções                                            | Para acessar os dados das produções                      | Must           | Alta             | Em Andamento  |
| 16     | Visitante      | Como visitante, eu quero acessar as Tags                                                           | Para ver os principais filmes relacionados àquela tag    | Must           | Média            | Em Andamento  |
| 17     | Visitante      | Como visitante, eu quero poder acessar o perfil de cada integrante das produções                  | Para ver os dados desses integrantes                     | Should         | Baixa            | Em Andamento  |
| 18     | Visitante      | Como visitante, eu quero me cadastrar                                                             | Para ter acesso às funções que um cliente possui         | Could          | Média            | Em Andamento  |
| 19     | Administrador  | Como administrador, eu quero criar relatórios                                                      | Para analisar o desempenho do sistema                    | Should         | Alta             | Pendente      |
| 20     | Administrador  | Como administrador, eu quero gerenciar usuários                                                    | Para controlar o acesso ao sistema                       | Could          | Média            | Pendente      |

## Casos de Uso
![image](https://github.com/user-attachments/assets/a8daf95c-30ed-4e75-90e8-6e8985df6479)

## Diagramas de Atividades
![image](https://github.com/user-attachments/assets/d0fe2926-54f9-45d6-bd60-f1636cab04db)

## Modelo de Dados


### Modelo Conceitual
![image](https://github.com/user-attachments/assets/6d813ea7-7b13-4a19-8b28-c75d8569be29)

### Modelo Lógico
![image](https://github.com/user-attachments/assets/795cecd0-82b2-4e2d-8122-caf4d29890a4)

## Prototipação de Telas

### Link do Protótipo Web: [Protótipo QuanUX Web](https://app.quant-ux.com/#/test.html?h=a2aa10aMmoy6p0Ez9UIMNB81SzpHO0JlD03FXMkYKkyxoBzA9VqGrqtjqmBi&ln=en)

### Link do Protótipo Mobile: [Protótipo QuantUX Mobile](https://app.quant-ux.com/#/test.html?h=a2aa10aUfoMBgWK7CHvO7R8nVKivySXinkHeBPgJLhdtEuyC1ms0O37PsupW&ln=en)

### Tela Inicial Web
![image](https://github.com/user-attachments/assets/9db38904-3048-4ec0-a326-4c9af69f52d6)



## Implementação

### Tela Inicial
![image](https://github.com/user-attachments/assets/c87bcf50-132f-4ddc-901d-ac9a2d7127b2)

### Pesquisa
![image](https://github.com/user-attachments/assets/7231093d-c66f-4c88-a821-9311974e6079)

### Tela Visualização de Produção
![image](https://github.com/user-attachments/assets/9fcfe1df-5684-406b-9c63-50dcfb08a03d)

### Tela Visualização de Integrante
![image](https://github.com/user-attachments/assets/54a667ee-c359-43e9-b9c3-256d56a0e04a)

### Tela Visualização de Tag
![image](https://github.com/user-attachments/assets/826f7d86-c9c8-441e-b6e4-59f69daac5b5)

### Tela Busca Avançada
![image](https://github.com/user-attachments/assets/98dd8362-d5ae-409d-bd10-79354b39a1bd)