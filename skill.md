# A skill de lista de mercado automática

Este repositório guarda uma **skill**: o pacote transferível de método,
regras, processo e setup que ensina uma IA a montar a lista de mercado
semanal de uma família, cotar em mercados com entrega e fechar o pedido
até o pagamento.

A skill, sozinha, não é um agente. O **agente** é a IA que a executa
quando junta quatro coisas: as instruções daqui, acesso às ferramentas
de quem opera, a memória privada daquela família (padrão de compras,
preferências, mercados que atendem o endereço) e um nível de autonomia
combinado. Sem memória, ferramentas e rotina, há uma IA seguindo a
skill manualmente; com elas, a skill passa a operar como parte de um
agente.

## Os sete passos, e onde esta skill está

1. **Definir o trabalho** — montar a lista, cotar, comparar e fechar
   até gerar o pagamento; nunca pagar pela pessoa. Feito: é o escopo
   descrito no README e no `processo.md`.
2. **Escrever as instruções** — processo e regras em texto que qualquer
   IA lê. Feito: `processo.md`, `setup.md` e `AGENTS.md`.
3. **Dar as mãos** — conectar a lista da família, o documento do padrão
   e os mercados com entrega, com o mínimo de permissão. Cada pessoa
   usa as próprias contas e logins nos mercados; senha nunca é
   compartilhada nem escrita em documento. Funciona para quem criou a
   skill; o caminho para outra família é o [`setup.md`](setup.md).
4. **Separar a memória privada** — histórico de compras, frequências,
   quantidades e marcas habituais, endereço e preferências fora das
   instruções, acessíveis só ao agente daquela família. Quando duas
   pessoas (e duas IAs) alternam a compra, essa memória mora num
   documento compartilhado da família. Feito por desenho; o setup define
   o que ela precisa conter.
5. **Calibrar a autonomia** — começar acompanhado: a IA monta cartões e
   cotações, quem opera verifica o carrinho e paga. A autonomia pode
   crescer na cotação e no fechamento, mas o pagamento é sempre da
   pessoa, em qualquer nível.
6. **Criar o ciclo de aprendizado** — cada compra registrada atualiza
   frequências, quantidades e preferências; cada correção de quem opera
   vira regra registrada.
7. **Agendar a rotina** — a lista é semanal; o agente lembra no dia
   combinado, apresenta os cartões e reporta. Funciona para quem criou
   a skill; a receita para outra pessoa agendar na IA dela entra no guia
   de instalação.

## O que falta para outra pessoa adotar

- Testes com outras IAs e com uma segunda família, para descobrir onde
  as instruções pressupõem o contexto de quem criou a skill.
- Um modelo de documento do padrão da família, vazio, para copiar.
- Uma licença para o repositório público.

Enquanto isso não existe, a skill já opera para uma família: a que a
criou. O repositório é a parte transferível. Mãos, memória privada e
confiança calibrada cada família constrói as suas, com a IA que escolher.
