Gere casos de teste para a funcionalidade descrita abaixo.

Funcionalidade: registrar a presença ou ausência de um aluno em uma aula
Produto: AulaViva, uma plataforma de gestão de cursos e turmas que permite aos instrutores acompanhar a frequência dos alunos
Quem executa essa ação: instrutor responsável pela turma, ao encerrar uma aula e atualizar a frequência dos alunos matriculados

O caminho principal, passo a passo:
1. O instrutor abre uma turma pela qual é responsável e escolhe uma aula realizada há no máximo 7 dias corridos.
2. O sistema exibe a lista de alunos matriculados naquela turma.
3. O instrutor seleciona um aluno e escolhe o status "Presente".
4. O instrutor confirma o registro; o sistema salva a frequência e exibe "Presença registrada".

Regras de negócio que valem para essa funcionalidade:
- Só é possível registrar frequência para alunos matriculados na turma; caso contrário, o sistema exibe "Aluno não matriculado nesta turma".
- A frequência pode ser registrada até 7 dias corridos após a aula, inclusive; após esse prazo, o sistema exibe "Prazo para registrar frequência encerrado".
- Somente o instrutor responsável pela turma pode registrar frequência; para outro instrutor, o sistema exibe "Você não tem permissão para registrar frequência".

Cubra obrigatoriamente estes tipos de caso:
- Caminho feliz: a execução completa, sem erro.
- Caminho alternativo: registrar o status "Ausente" para um aluno matriculado dentro do prazo.
- Erro e validação: uma tentativa que viola cada regra listada acima.
- Borda: valor no limite exato e valor logo fora do limite.

Quero receber 7 casos, em tabela Markdown com as colunas ID, Título, Tipo, Pré-condição, Passos, Resultado esperado.

O que evitar:
- Não invente campo, botão, tela ou mensagem que não aparece na descrição acima.
- Não repita o mesmo caso com outro título.
- Não escreva resultado esperado vago. Diga o que aparece na tela.

Antes da tabela, liste em tópicos qualquer ponto da descrição que esteja ambíguo para você.
