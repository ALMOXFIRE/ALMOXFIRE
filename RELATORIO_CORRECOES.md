# ALMOXFIRE — V3 CORRIGIDA

Foram agrupadas as quatro correções solicitadas:

1. **Saldo separado por obra** — materiais passam a manter `saldosObra`.
2. **Transferência** — reduz o saldo da obra de origem e aumenta o saldo da obra destino.
3. **Filtro de estoque por obra** — a tela de estoque usa o saldo da obra selecionada.
4. **Perfis/permissões** — o perfil `Consulta` fica impedido de alterar dados; Administrador e Almoxarife podem operar.

Também foi incluída migração automática dos dados existentes para a estrutura de saldo por obra e inicialização dessa estrutura ao restaurar backup.

## Próxima validação
Abrir a versão corrigida e repetir a bateria de testes, especialmente:
- entrada em obra;
- saída por obra;
- devolução;
- transferência origem → destino;
- requisição/atendimento;
- filtro de estoque;
- perfil Consulta;
- backup/restauração.
