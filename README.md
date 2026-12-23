# fda-aviso-acerto (repositório separado, público)

Só repassa o aviso do Acerto para a busca das notas do estoque (`verlac/FDA-Estoque`,
workflow "Caixa do Acerto"). Existe para a chave que fica no Acerto não alcançar o estoque.

- **No Acerto (chave `aviso-gabriel`):** chave fina com acesso só a este repositório,
  permissão Actions: leitura e escrita. Ela só roda o workflow "Aviso do Acerto": não muda
  arquivos daqui (não tem escrita no conteúdo) e não lê segredos.
- **Aqui dentro (segredo `ESTOQUE_DISPARO`, chave `estoque-disparo`):** chave fina com acesso
  só a `verlac/FDA-Estoque`, permissão Actions: leitura e escrita. Ela alcança todos os botões
  do estoque (também Publicar app e Banco), por isso nunca sai do GitHub.
- Público para não gastar os minutos grátis da conta. O log daqui só diz "Busca do estoque
  chamada"; os dados das notas ficam no log do estoque, que é privado. Pedido de mudança de
  fora não roda nada aqui (o workflow só começa por chamada direta).

Chamada do Acerto (depois de gravar uma conta na caixa e depois da rodada de hora em hora):

    POST https://api.github.com/repos/verlac/fda-aviso-acerto/actions/workflows/aviso.yml/dispatches
    Authorization: Bearer <chave>
    Accept: application/vnd.github+json
    Content-Type: application/json

    {"ref":"main"}

Resposta 204 = recebido. Erro: o Acerto registra e segue, sem travar o salvamento.
