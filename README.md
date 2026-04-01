# ProjetoGoTask

## Clonando e executando o projeto

Vamos clonar o projeto, instalar as dependências e relembrar suas funcionalidades:

- Usamos o Projeto GoTask no [github](https://github.com/rocketseat-education/Projeto-GoTask) e executamos o comando `git clone https://github.com/rocketseat-education/Projeto-GoTask.git`.

- Adicionamos as dependências com o comando `npm install`

- O sistema permite criar, editar e excluir tarefas, além de adicionar e remover comentários, com a persistência de dados no LocalStorage.


## Definido a estrutura de pastas

Usamos a IA para gerar uma estrutura utilizando o padrão organizacional Feature Based Components com os requisitos de criar, editar e excluir tarefas, além de adicionar e remover comentários, com a persistência de dados no LocalStorage, com algumas modificações de acordo com o nosso projeto:
```
  src/
  ├── app/
  │   ├── core/                # Singleton services(auth, interceptors, guards, utils globais)
  │   │   ├── services/
  │   │   │   |── modal-controler.service.ts
  │   │   │   └── task.service.ts
  │   │   |── interfaces/
  │   │   |    ├── task-form-modal-data.interface.ts
  │   │   |    └── task-form-controls.interface.ts
  │   │   └── layouts/
  |   |        ├──header
  |   |        └──welcome-section
  |   |
  │   ├── shared/              # Componentes reutilizáveis (components, pipes, directives)
  │   │   └── utils/
  │   │        └── generate-unique-id-with-timestamps.ts
  │   │
  │   ├── features/            # Funcionalidades (UI + integração com domain)
  │   │   └── tasks/
  │   │       └── components/
  │   │           |── main-content/
  │   │           ├── task-card/
  │   │           |── task-comments-modal/
  │   │           ├── task-form-modal/
  │   │           └── task-list-section/
  │   │           
  │   ├── domain/             # Regras de negócio
  │   │   └── tasks/
  │   │       |── enuns/
  │   │       ├── interfaces/
  │   │       └── types/
  │   │      
  │   ├── app.routes.ts
  │   └── app.component.ts
  │
  └── assets/
```

## Aplicando o Feature Based Components no projeto

Feature Based Components é uma arquitetura que organiza o projeto por funcionalidades de negócio baseado em Domain Model Patterns (DDD).

Colocamos em prática a organização dos arquivos do projeto. 

Criamos as pastas core, domain, shared e features, tentamos evitar dependências desnecessárias entre as camadas do projeto e agrupamos interfaces e serviços de forma lógica.

No final, testamos a aplicação para garantir que tudo funcionasse corretamente.