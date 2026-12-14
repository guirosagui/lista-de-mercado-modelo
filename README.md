# Skill de Lista de Mercado Automática

Skill para uma IA montar a lista de mercado semanal de uma família,
cotar em mercados com entrega e fechar o pedido até o pagamento. Este
repositório guarda apenas método: regras, processo e guia de instalação.
Nenhum dado pessoal, endereço, preferência ou histórico de compra mora
aqui — isso vive fora, na memória privada e nos documentos de quem usa
a skill.

A skill é o pacote transferível. O agente é a IA que a executa com a
memória da família, acesso às ferramentas, rotina semanal e um nível de
autonomia combinado.

## Como funciona

1. A lista nasce em cartões, um item por vez: **quero**, **não quero**
   ou **preciso verificar**. Os itens mais frequentes da família vêm
   primeiro, aprendidos do histórico de compras — inclusive dos itens já
   comprados e concluídos em listas anteriores, que são o registro do
   padrão.
2. Cada cartão já sugere a quantidade e a marca habituais; quem opera
   só ajusta o que mudou. O esforço é decidir, não lembrar.
3. Com a lista fechada, a IA cota nos mercados com entrega que a família
   usa e compara com equivalência: faltantes, peso real de item vendido
   por unidade, frete, total entregue, janela de entrega e forma de
   pagamento.
4. Quem opera verifica o carrinho da opção recomendada antes de fechar.
   A autonomia da IA vai até gerar o pagamento (Pix, por exemplo); quem
   confirma e paga é a pessoa. A IA nunca paga pela pessoa.

## Como começar

Entregue este repositório à sua IA de preferência e cole este prompt:

> Quero adotar a skill de lista de mercado automática deste repositório:
> https://github.com/guirosagui/lista-de-mercado-modelo
>
> Leia estes documentos antes de começar (versão web, legível online):
> - Visão geral: https://guirosagui.github.io/lista-de-mercado-modelo/
> - README: https://guirosagui.github.io/lista-de-mercado-modelo/README.html
> - AGENTS.md: https://guirosagui.github.io/lista-de-mercado-modelo/AGENTS.html
> - skill.md: https://guirosagui.github.io/lista-de-mercado-modelo/skill.html
> - setup.md: https://guirosagui.github.io/lista-de-mercado-modelo/setup.html
> - processo.md: https://guirosagui.github.io/lista-de-mercado-modelo/processo.html
>
> Depois conduza o setup comigo, passo a passo: onde fica minha lista
> atual e meu histórico de compras, quais mercados com entrega atendem
> meu endereço e quem da família alterna a compra. Não presuma nada
> sobre a minha família — pergunte. Começamos no nível acompanhado:
> você monta os cartões e as cotações, eu aprovo o carrinho, e o
> pagamento é sempre meu.

## Arquivos

- [`processo.md`](processo.md) — o processo completo: cartões,
  aprendizado do padrão, cotação com equivalência, verificação do
  carrinho, fechamento até o pagamento e registro da compra
- [`skill.md`](skill.md) — o que é a skill, como ela se diferencia do
  agente que a executa e o que falta para outra família adotar
- [`setup.md`](setup.md) — guia de instalação: histórico da lista,
  mercados com entrega, documento compartilhado do padrão da família e
  primeira compra acompanhada
- [`AGENTS.md`](AGENTS.md) — instruções para a IA que for executar a skill
