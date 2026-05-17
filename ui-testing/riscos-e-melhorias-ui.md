# Analise de Riscos e Sugestoes de Melhoria — UI Testing

**Aplicacao:** Swag Labs — https://www.saucedemo.com  
**Autor:** Felipe Castro  
**Data:** Maio 2025

---

## Analise de Riscos

### Riscos identificados na aplicacao

| ID | Area | Risco | Probabilidade | Impacto | Nivel |
|---|---|---|---|---|---|
| R-01 | Checkout | Pedido concluido sem itens (BUG-004) | Alta | Alto | Critico |
| R-02 | Carrinho | Itens nao adicionados para error_user (BUG-005) | Alta | Alto | Alto |
| R-03 | Produtos | Imagens incorretas para problem_user (BUG-001) | Alta | Medio | Alto |
| R-04 | Ordenacao | Filtro sem efeito para problem_user (BUG-002) | Alta | Medio | Medio |
| R-05 | Login | Sem feedback de carregamento (BUG-003) | Alta | Baixo | Medio |
| R-06 | Segurança | Ausencia de limite de tentativas de login | Media | Alto | Alto |

### Detalhamento dos riscos principais

**R-01 — Checkout sem itens**  
E o risco de maior impacto funcional. Permite que pedidos com valor zero sejam criados. Em um sistema real conectado a um ERP ou sistema de estoque, isso geraria registros invalidos e potencial impacto financeiro. Prioridade de correcao: imediata.

**R-02 — Itens nao adicionados (error_user)**  
Impede o fluxo de compra para o usuario afetado. Dependendo de quantos usuarios reais mapeassem para esse comportamento, o impacto em receita seria direto.

**R-06 — Sem limite de tentativas de login**  
A aplicacao nao apresenta nenhum mecanismo de bloqueio ou CAPTCHA apos multiplas tentativas de login com credenciais invalidas. Em um sistema de e-commerce real, isso exporia a plataforma a ataques de forca bruta. Risco nao coberto pelos casos de teste formais, identificado durante exploracao.

---

## Sugestoes de Melhoria

### Funcionais

**Melhoria 1 — Desabilitar checkout com carrinho vazio**  
Desabilitar o botao "Checkout" quando o carrinho nao tiver itens e exibir uma mensagem clara ao usuario. Isso previne tanto o bug atual quanto confusao de UX.

**Melhoria 2 — Feedback visual durante acoes de carregamento**  
Adicionar estado de loading no botao de login (desabilitado + spinner) enquanto a requisicao esta sendo processada. O mesmo padrao deve ser aplicado em outras acoes assincronas da aplicacao.

**Melhoria 3 — Mensagem de carrinho vazio mais informativa**  
A pagina do carrinho quando vazia poderia exibir uma mensagem do tipo "Seu carrinho esta vazio" com um link de retorno para a listagem de produtos, em vez de uma pagina em branco.

### Seguranca

**Melhoria 4 — Limite de tentativas de login**  
Implementar bloqueio temporario ou CAPTCHA apos 5 tentativas consecutivas de login com falha. Pratica padrao para prevencao de ataques de forca bruta em sistemas de autenticacao.

### UX

**Melhoria 5 — Links de redes sociais no footer**  
Corrigir os links do footer para apontar para os perfis reais da marca em cada rede social.

**Melhoria 6 — Confirmacao antes de "Reset App State"**  
A acao de reset do carrinho e irreversivel e nao exibe nenhuma confirmacao. Um dialogo simples ("Tem certeza que deseja limpar o carrinho?") previniria resets acidentais.

**Melhoria 7 — Indicador de quantidade no botao "Add to cart"**  
Em plataformas de e-commerce, e comum o botao de adicionar ao carrinho exibir a quantidade atual do item no carrinho quando ele ja foi adicionado. Isso reduziria a necessidade de o usuario acessar o carrinho para verificar o que ja foi adicionado.
