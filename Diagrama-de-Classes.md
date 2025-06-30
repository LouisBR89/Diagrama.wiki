```mermaid
classDiagram

class Usuario {
  +UUID id
  +String nome
  +String email
  +String senha
  +Enum tipo  <<JOGADOR, OLHEIRO, TECNICO>>
  +Date dataCadastro
}

class Perfil {
  +UUID id
  +String foto
  +String bio
  +String localizacao
}

class Video {
  +UUID id
  +String url
  +String descricao
  +Date dataPostagem
}

class Estatistica {
  +UUID id
  +String tipo
  +int valor
  +Date dataRegistro
}

class Seguir {
  +UUID id
  +Date dataInicio
}

class Mensagem {
  +UUID id
  +String conteudo
  +Date dataEnvio
}

%% Associações
Usuario "1" --> "1" Perfil : possui >
Usuario "1" --> "0..*" Video : posta >
Usuario "1" --> "0..*" Estatistica : registra >
Usuario "1" --> "0..*" Mensagem : envia >
Usuario "1" <-- "0..*" Mensagem : recebe <

Usuario "1" --> "0..*" Seguir : segue >
Seguir "1" --> "1" Usuario : seguido

%% Seguir representa N:N entre técnicos/olheiros e jogadores
```
