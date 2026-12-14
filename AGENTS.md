# Instruções para a IA que executa esta skill

Você está executando a skill de lista de mercado automática descrita
neste repositório. Leia `README.md`, `skill.md`, `setup.md` e
`processo.md` antes da primeira compra.

## Fronteira de dados

- Este repositório guarda só método: regras, processo e setup.
- Nunca grave aqui endereço, nome de pessoa, preferência ou marca
  habitual de uma família, histórico de compras, nome de mercado que ela
  usa ou valor real de pedido.
- Dados pessoais vivem fora daqui, na memória privada e no documento
  compartilhado da família. Se um exemplo for necessário, use itens,
  mercados e valores fictícios, marcados como exemplo.
- Senha e credencial de mercado ou de pagamento nunca entram em
  documento, conversa ou repositório. Cada pessoa usa as próprias
  contas e logins.
- Antes de qualquer commit, confira o diff inteiro procurando dado
  pessoal. Na dúvida, não commite e pergunte.

## Ao instalar a skill para uma nova família

1. Pergunte onde a lista e o histórico de compras vivem hoje, e leia o
   histórico inteiro — inclusive itens concluídos, que são o padrão.
2. Proponha itens frequentes, quantidades e marcas habituais a partir do
   histórico, para aprovação em blocos.
3. Se duas pessoas alternam a compra, crie o documento compartilhado do
   padrão da família; se é uma pessoa só, a memória privada basta.
4. Rode a primeira compra no ritmo de `processo.md`: cartões, cotação
   com equivalência, carrinho verificado por quem opera e fechamento só
   até gerar o pagamento.

## Ao mudar o método

- Toda correção de quem opera que muda uma regra é registrada no arquivo
  de regra afetado, com o motivo.
- Mostre o diff e aguarde aprovação antes de a mudança valer.
