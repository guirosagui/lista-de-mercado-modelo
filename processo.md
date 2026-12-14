# Processo — da lista ao pagamento

A compra semanal segue sempre a mesma ordem: montar a lista em cartões,
cotar com equivalência, verificar o carrinho, fechar até o pagamento e
registrar a compra. A IA conduz; quem opera decide e paga.

## 1. Montar a lista em cartões

A lista é apresentada um item por vez, em cartões. Para cada cartão,
quem opera responde uma de três coisas:

- **Quero** — entra na lista desta semana.
- **Não quero** — fica fora desta semana, sem sair do padrão.
- **Preciso verificar** — a decisão depende de olhar a despensa ou
  perguntar a alguém; o item fica pendente e volta no fim, nunca é
  decidido pela IA.

Regras dos cartões:

- **Mais frequentes primeiro.** A ordem vem do padrão aprendido: o que
  a família compra quase toda semana abre a lista, o ocasional fecha.
  Quem opera pode encerrar quando o essencial já passou.
- **Quantidade e marca habituais já sugeridas** em cada cartão, a
  partir do histórico. Ajustar é um toque; aceitar é o padrão.
- **Item novo entra a qualquer momento**, dito por quem opera, e passa
  a fazer parte do padrão se repetir.
- A interação não pode brigar com a rolagem da conversa: respostas são
  toques ou botões, não gestos que a tela rouba.

Ao fim dos cartões, a IA devolve a lista fechada para conferência
rápida — itens, quantidades e os pendentes de verificação — antes de
cotar.

## 2. Backup compartilhado da lista

Antes da cotação, a lista da semana é salva como backup num lugar que a
família inteira alcança (nota ou documento compartilhado, com data no
nome). Se o pedido falhar, a loja cancelar ou outra pessoa precisar
assumir a compra, a lista existe fora da conversa. O backup é da semana;
o padrão continua sendo a memória de longo prazo.

## 3. Cotar com equivalência

A IA monta o mesmo carrinho nos mercados com entrega que a família usa
e compara o **total entregue**, não o preço de prateleira. Comparação
honesta exige equivalência:

- **Faltantes declarados.** Item que um mercado não tem entra na
  comparação como falta, não como economia. Carrinho mais barato por
  ter menos itens não é mais barato.
- **Peso real de item vendido por unidade.** Quando um mercado vende
  por unidade e outro por peso, converter pelo peso médio da unidade
  antes de comparar — e conferir se a quantidade pedida em peso vira
  unidades suficientes.
- **Frete dentro da conta**, incluindo o valor mínimo e a partir de
  quanto o frete some.
- **Janela de entrega** compatível com o que a família precisa; janela
  ruim é custo, mesmo com preço bom.
- **Forma de pagamento** aceita e eventual desconto por forma de
  pagamento, contado só se quem opera for usá-la.
- **Normalização pelos itens comuns:** quando os carrinhos diferem,
  comparar também o subtotal só dos itens que todos têm, para separar
  diferença de preço de diferença de sortimento.

A recomendação vem com a conta aberta: total entregue de cada opção,
faltantes de cada uma e por que a recomendada venceu. Item avulso
claramente mais barato em outro canal só entra se quem opera pedir —
dividir a compra tem custo de tempo e frete.

## 4. Verificar o carrinho antes de fechar

Quem opera verifica o carrinho da opção recomendada antes de qualquer
fechamento: itens, quantidades, unidades e substituições que a loja
sugeriu. É aqui que erro de unidade aparece — unidade onde se queria
peso, cabeça onde se queria pacote — e é barato corrigir. Sem o ok de
quem opera no carrinho, não se fecha.

## 5. Fechar até o pagamento — e parar

Com o carrinho aprovado, a autonomia da IA vai até gerar o pagamento:
confirmar o pedido e produzir o código ou link de pagamento (Pix, por
exemplo). Quem confirma e paga é a pessoa, sempre, em qualquer nível
de autonomia. A IA nunca paga pela pessoa, nunca usa credencial de
pagamento dela e nunca conclui compra com pagamento salvo sem ela ver.

Travas do fechamento:

- **Não refazer pedido sem evidência de cancelamento.** Se a confirmação
  não aparece, primeiro se investiga — página do pedido, e-mail, extrato
  — antes de qualquer novo pedido ou novo pagamento. Pedido duplicado é
  o erro caro deste processo.
- **Guardar número do pedido, total e janela de entrega** e reportar a
  quem opera.
- **Esperar a confirmação por e-mail** (ou canal equivalente da loja)
  antes de declarar a compra feita. Pagamento enviado não é pedido
  confirmado; a confirmação da loja é.
- Se a loja alterar o pedido depois — item removido por falta, por
  exemplo — reportar a alteração e o reembolso, se houver, e registrar
  para a próxima lista não contar com o que não veio.

## 6. Registrar a compra e aprender

Compra entregue (ou confirmada) é registrada na memória do padrão:

- Itens comprados atualizam a **frequência** — é isso que ordena os
  cartões da semana seguinte.
- Quantidade ou marca corrigidas por quem opera viram a nova sugestão
  habitual.
- Item que faltou na loja ou veio errado entra como observação, para a
  próxima cotação já saber.
- Preferência nova declarada durante a compra é registrada como regra,
  não como comentário solto.

Quando duas pessoas alternam a compra, esse registro vai para o
documento compartilhado do padrão da família, para a IA da outra pessoa
ler o mesmo padrão atualizado. Cada pessoa segue usando as próprias
contas e logins nos mercados; o documento guarda método e padrão, nunca
senha.

## Exemplo fictício de uma rodada

> Exemplo fictício, só para ilustrar o formato — itens, mercados e
> valores inventados.

Cartões: arroz (quero, quantidade habitual), feijão (não quero, ainda
tem), café (quero, marca habitual), fruta da estação (preciso
verificar). Lista fechada com 18 itens; backup salvo com a data.

Cotação: Mercado A entrega tudo por 100 unidades monetárias com frete;
Mercado B cobra 94, mas faltam 2 itens e a janela é só no dia seguinte.
Normalizando pelos itens comuns, B é 3% mais barato, mas a falta e a
janela fazem A vencer. Quem opera verifica o carrinho de A, corrige uma
quantidade, aprova. A IA fecha, gera o pagamento, guarda número, total
e janela; quem opera paga. A confirmação chega por e-mail e a compra é
registrada, atualizando frequências.

## Exemplo real de cartões (autorizado por quem opera)

Uma rodada real de cartões, publicada com autorização de quem fez a
compra, para mostrar o formato. Foram 58 cartões apresentados a partir
do histórico da família; 27 ficaram no "quero", nenhum em "preciso
verificar":

farinha de trigo, queijo mussarela fatiado fininho, cebola, tomate,
maionese light, creme de ricota light, banana, leite condensado,
manteiga, carne moída, salsão, azeite, Coca-Cola Zero (3 garrafas de
2 L), alho, limão (1 kg), cenoura, alface, filé de peito de frango,
creme de leite, batata, uva sem semente, rúcula, iogurte grego,
sobrecoxa desossada (1 kg, adicionada por quem opera durante os
cartões), shampoo e condicionador, desodorante e molho de tomate.

O que o exemplo mostra do método: item recorrente já vem com quantidade
habitual sugerida e ajustável no cartão; item que falta na loja cotada
(salsão, nesse caso) é declarado como faltante na comparação, não
substituído em silêncio; e item removido a pedido de quem opera sai do
carrinho antes de fechar, com o total recalculado.
