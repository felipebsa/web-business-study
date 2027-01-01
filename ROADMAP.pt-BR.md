# Roadmap

[English](ROADMAP.md)

Temas por área e nível. Ordem que eu pensei: começar pelo básico de entrega (CI/CD) e por SEO, pagamentos junto com o trabalho no Nidaris, e vendas em paralelo com o primeiro cliente.

## SEO

### Nível 1: básico

- [ ] Como os buscadores funcionam
  - Como uma página entra no índice?
  - O que os buscadores leem numa página?
  - Por que um site novo demora pra ranquear?
- [ ] Básico de SEO técnico
  - Quais tags toda página precisa ter?
  - Como eu monto um sitemap e envio ele?
  - O que deixa uma estrutura de URL limpa?
- [ ] SEO local
  - O que vai num Perfil da Empresa no Google?
  - Como manter nome, endereço e telefone iguais em todos os sites?
  - Como eu peço avaliação pros clientes?

### Nível 2: intermediário

- [ ] Performance e Core Web Vitals
  - Quais métricas o Google mostra?
  - Quais ferramentas medem elas?
  - O que normalmente deixa o site de um negócio pequeno lento?
- [ ] Dados estruturados
  - O que é schema markup?
  - Quais campos um negócio local precisa?
  - Como eu testo o markup?
- [ ] Medindo com o Search Console
  - Quais relatórios importam pra um site novo?
  - Como eu vejo quais buscas trazem visita?
  - De quanto em quanto tempo eu devo olhar?

## Pagamentos

### Nível 1: básico

- [ ] Conceitos do fluxo de pagamento
  - Quem participa de um pagamento?
  - Qual a diferença entre payment intent, charge e payout?
  - Onde o meu código entra nesse fluxo?
- [ ] Pix no Brasil
  - Como uma cobrança Pix é criada e confirmada?
  - Quanto tempo uma cobrança fica válida?
  - Quanto os provedores cobram de taxa?
- [ ] Pagamento com cartão e gateways
  - Quais provedores aceitam Pix, cartão e assinatura?
  - Como as taxas e os prazos de recebimento mudam entre eles?
  - O que eu preciso pra abrir uma conta?

### Nível 2: intermediário

- [ ] Webhooks e assinaturas
  - Por que pagamento depende de webhook?
  - Como a assinatura de uma notificação é conferida?
  - O que acontece se o meu servidor tiver fora do ar quando a notificação chegar?
- [ ] Idempotência e retentativas
  - O que é idempotência?
  - Como eu guardo os ids dos eventos já processados?
  - Como eu testo um evento duplicado?
- [ ] Assinaturas e cobrança recorrente
  - Em quais estados uma assinatura pode ficar?
  - O que acontece com o acesso do cliente quando um pagamento falha?
  - Como eu lido com cancelamento e reembolso?
- [ ] Testando pagamento com segurança
  - Como funcionam as contas de sandbox?
  - Como eu simulo um webhook local?
  - Quais casos entram nos testes automatizados?

### Nível 3: avançado

- [ ] Segurança e compliance em pagamentos
  - Quais dados nunca podem passar pelo meu servidor?
  - Como eu guardo as chaves de API?
  - Quais regras da LGPD valem pros dados dos clientes?

## Entrega

### Nível 1: básico

- [ ] Conceitos de CI e CD
  - O que roda em todo push?
  - Qual a diferença entre delivery e deployment?
  - Quais partes de CI/CD o Railway e o Netlify já fazem por mim?
- [ ] Primeiro workflow no GitHub Actions
  - O que é workflow, job e step?
  - Como eu leio uma execução que falhou?
  - Como os secrets chegam no workflow?
- [ ] Deploy com Railway e Netlify
  - Qual branch faz deploy pra produção?
  - Como as variáveis de ambiente são configuradas em cada serviço?
  - Como eu volto um deploy que deu ruim?
- [ ] Variáveis de ambiente e secrets
  - Quais valores são secrets?
  - O que eu faço se um secret foi commitado?
  - Como a configuração local e a de produção são diferentes?

### Nível 2: intermediário

- [ ] Testes automatizados no CI
  - Como eu rodo um banco de dados pros testes no CI?
  - Como eu faço teste falhando bloquear o merge?
  - Como eu deixo o pipeline rápido?
- [ ] Checagens de segurança no CI
  - Qual ferramenta checa dependência vulnerável?
  - Qual ferramenta acha secret no repositório?
  - Como eu lido com um alerta que é falso positivo?
- [ ] Armazenamento de arquivos enviados
  - Por que arquivo salvo no servidor pode sumir depois de um deploy?
  - O que é object storage e volume?
  - Como eu sirvo arquivo privado com segurança?

### Nível 3: avançado

- [ ] Backup e monitoramento
  - Como é feito o backup do banco?
  - Como eu recebo um alerta quando o site cai?
  - Como eu testo uma restauração?

## Vendas

### Nível 1: básico

- [ ] Oferta e pacotes
  - O que cada pacote inclui?
  - Qual pacote serve pra um negócio que só precisa de uma página?
  - O que não tá incluído, e como eu deixo isso claro?
- [ ] Preço: implantação mais mensalidade
  - O que a mensalidade cobre?
  - Quanto ferramentas parecidas cobram?
  - Qual desconto os primeiros clientes ganham, e em troca de quê?
- [ ] O que eu aprendo com o cliente
  - Como o negócio recebe agendamento hoje?
  - O que custa tempo ou dinheiro pra eles?
  - Quanto eles pagariam pra resolver isso?

### Nível 2: intermediário

- [ ] Capturando regras de negócio (continua "O que eu aprendo com o cliente" do Nível 1)
  - Quais perguntas revelam as regras do negócio?
  - Como eu escrevo uma regra de um jeito que ela vire teste?
  - O que fica no back end e o que fica na tela?
- [ ] Propostas e contratos simples
  - O que vai numa proposta?
  - De quem é o site e o domínio?
  - O que acontece quando o cliente para de pagar?
- [x] Licenças de software
  - O que os outros podem fazer com um código sem licença?
  - Qual a diferença entre permissiva e copyleft?
  - Qual licença combina com cada projeto meu?
- [x] Marcas e o INPI
  - Como eu sei se um nome já tem dono?
  - Em qual classe um projeto entra?
  - Como funciona e quanto custa o registro?
- [ ] Básico de LGPD
  - Quais dados pessoais um sistema de agendamento guarda?
  - O que um aviso de privacidade precisa dizer?
  - Como eu lido com um pedido pra apagar dados?
- [ ] Conteúdo e portfólio
  - O que eu gravo enquanto construo?
  - O que um estudo de caso curto tem?
  - Onde eu publico?
