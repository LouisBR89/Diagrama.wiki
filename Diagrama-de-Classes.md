![diagrama declasses](https://github.com/user-attachments/assets/3f6b05f7-6229-4578-8f93-82c225ab89ad)


### Usuário  
Representa quem acessa o sistema. Contém dados de autenticação (`nome`, `email`, `senha`), o `tipo` de usuário (`JOGADOR`, `OLHEIRO` ou `TECNICO`) e a `data de cadastro`.

### Perfil  
É a identidade pública do usuário na plataforma. Armazena `foto`, `bio`, `localização`, `data de nascimento`, `gênero`, `contato` e `posição` (no caso de jogadores). Cada usuário possui um perfil.

### Descrição  
Ligada a um perfil, permite que o usuário detalhe suas `características`, `habilidades` e `estatísticas` (em formato de texto e lista). É usada para destacar o que torna o usuário único.

### Post  
Conteúdo compartilhado pelo perfil. Pode ser `vídeo`, `imagem` ou `texto`, com campos para `hashtags`, `curtidas` e `compartilhamentos`. Usado para mostrar jogadas, conquistas ou atualizações.

### Mensagem  
Permite a comunicação entre perfis. Pode conter `texto`, `imagem` ou `vídeo`, com `status de leitura` e `data de envio`. Perfis podem enviar e receber várias mensagens.

### Seguir  
É uma ação direta entre perfis. Um perfil pode seguir outros para acompanhar suas atividades, criando conexões entre `jogadores`, `olheiros` e `técnicos`.

