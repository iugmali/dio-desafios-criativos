Gere casos de teste para a funcionalidade descrita abaixo.

Funcionalidade: Cadastro de usuários no sistema
Produto: Sistema de cadastro de usuários
Quem executa essa ação: Usuário que se inscreve no sistema

O caminho principal, passo a passo:
1. Usuário acessa a tela de cadastro e insere novo nome de usuário e senha, ou entra com provedor de acesso externo
2. Sistema registra as credenciais
3. Sistema permite o acesso à área restrita
4. Usuário acessa a área restrita

Regras de negócio que valem para essa funcionalidade:
- A senha deve ter pelo menos 6 caracteres
- A senha não pode ser vazia
- O nome de usuário deve ser único e não deve existir no sistema

Cubra obrigatoriamente estes tipos de caso:
- Caminho feliz: a execução completa, sem erro.
- Caminho alternativo: usuário entra com provedor de acesso externo.
- Erro e validação: uma tentativa que viola cada regra listada acima.
- Borda: valor no limite exato e valor logo fora do limite.

Quero receber 10 casos, em tabela Markdown com as colunas ID, Título, Tipo, Pré-condição, Passos, Resultado esperado.

O que evitar:
- Não invente campo, botão, tela ou mensagem que não aparece na descrição acima.
- Não repita o mesmo caso com outro título.
- Não escreva resultado esperado vago. Diga o que aparece na tela.

Antes da tabela, liste em tópicos qualquer ponto da descrição que esteja ambíguo para você.
