# Licenças de software

[English](software-licenses.en.md)

Licença é o texto que diz o que os outros podem fazer com um software: usar, copiar, modificar, vender. Eu preciso disso por dois motivos: escolher a licença dos meus projetos e saber se posso usar o código dos outros nos sites que eu vendo.

> Isso é anotação de estudo, não é conselho jurídico. Pra contrato que envolve dinheiro de verdade, vale pagar um advogado.

## O resumo

- Código sem licença não é código livre. Sem licença, todos os direitos continuam com o autor.
- "Grátis" e "livre" são coisas diferentes. Grátis fala de preço, livre fala do que eu posso fazer com o código.
- Dá pra vender software livre, e dá pra ter software proprietário de graça.
- As licenças abertas se dividem em **permissivas** (MIT, Apache 2.0) e **copyleft** (GPL, AGPL, LGPL, MPL). O copyleft é o que obriga a continuar livre.
- Num trabalho pra cliente, o contrato precisa dizer de quem é o código.

## Três perguntas diferentes

Muita confusão vem de misturar numa lista só coisas que respondem a perguntas diferentes:

| Pergunta | Opções |
|---|---|
| O que eu posso fazer com o código? | proprietário, código disponível (source-available), open source / livre |
| Como o software ganha dinheiro? | freeware, shareware, adware, licença perpétua, assinatura |
| Como ele chega em mim? | instalado na máquina ou pela internet (SaaS) |

Um mesmo programa responde às três. O WinRAR é proprietário, shareware e instalado. O Mastodon é open source (AGPL), gratuito, e pode ser usado pela internet.

## O que acontece sem licença

O código já nasce protegido por direito autoral, sem precisar de registro. No Brasil, quem cuida disso é a Lei 9.609/1998 (Lei do Software), e a proteção dura 50 anos, contados a partir de 1º de janeiro do ano seguinte à publicação.

Se eu deixo um repositório público no GitHub **sem licença**:

- os outros podem ver o código e fazer fork dentro do GitHub, porque os termos do site permitem isso;
- fora isso, ninguém ganha permissão pra usar, modificar ou distribuir.

O contrário também vale: se eu acho um código perfeito num repositório sem licença, eu não posso simplesmente colocar no site de um cliente. O caminho é pedir pro autor adicionar uma licença ou procurar outra opção.

## Modelos comerciais

### Software proprietário

O dono guarda os direitos e só libera o que tá escrito na licença. Normalmente é proibido copiar, redistribuir e modificar, e o código fonte não vem junto.

Nem toda cópia é proibida: a Lei do Software permite uma cópia de segurança de um programa adquirido legalmente.

Exemplos: Windows, Photoshop, WinRAR.

### Freeware

É gratuito pra usar, mas continua tendo dono e restrições. Pode proibir uso comercial, modificação ou redistribuição.

Exemplo: o Discord. Eu uso sem pagar, mas não recebo o código e não posso distribuir a minha versão.

### Shareware

É distribuído de graça pra pessoa testar, e continuar usando exige pagar. O limite pode ser de tempo (trial) ou de recursos (versão demo).

Exemplo: o WinRAR tem 40 dias de teste. O programa segue abrindo depois disso, mas usar sem comprar viola a licença. Conseguir usar não é o mesmo que ter permissão.

### Adware

É um software que se paga com propaganda. Em muitos casos dá pra remover os anúncios pagando, mas nem sempre essa opção existe.

O nome também é usado pra programa malicioso que instala anúncio sem a pessoa concordar. App com banner e versão paga sem anúncio é modelo de negócio. Programa que muda a página inicial do navegador escondido é malware.

### Licença perpétua

Eu pago uma vez e posso usar aquela versão pra sempre, enquanto cumprir o contrato. "Pra sempre" vale pro **uso**, e atualização e suporte podem ser cobrados à parte.

Exemplo: a licença do WinRAR é perpétua, mas as atualizações dependem de um pacote de manutenção de 12 meses.

### Assinatura

Eu pago por mês ou por ano, e o direito de usar acaba quando eu paro de pagar. Exemplo: Adobe Creative Cloud.

### SaaS (Software as a Service)

O software roda no servidor da empresa e eu acesso pela internet. Eu recebo o acesso, não uma cópia do programa.

SaaS **não é sempre pago**: Gmail e Notion têm plano grátis. E SaaS não é um tipo de licença de código. É um jeito de entregar, então pode existir SaaS feito com código aberto.

### EULA e termos de uso

São textos parecidos, mas não são a mesma coisa:

| Documento | O que regula | Onde aparece |
|---|---|---|
| **EULA** (contrato de licença com o usuário final) | o uso de uma cópia do programa | na tela do "Eu aceito" ao instalar |
| **Termos de uso** | o uso de um serviço: conta, pagamento, cancelamento, conduta | em sites e SaaS |
| **Política de privacidade** | o que é feito com os dados pessoais | em sites, apps e SaaS |

Pra um sistema de agendamento que eu hospedo, por exemplo, fazem mais sentido termos de uso e política de privacidade do que uma EULA.

## Software livre e open source

**Software livre** é o que dá quatro liberdades:

- **0:** rodar o programa pra qualquer finalidade
- **1:** estudar e modificar o código
- **2:** redistribuir cópias
- **3:** distribuir as minhas versões modificadas

**Open source** segue uma lista de 10 critérios da Open Source Initiative (OSI). Um deles é não proibir nenhuma área de uso, então uma licença que diz "proibido uso comercial" não é open source.

Na prática, quase toda licença que é uma coisa também é a outra. A diferença é o foco: software livre fala da liberdade de quem usa, e open source fala mais do modelo de desenvolvimento.

### Permissiva ou copyleft

Nem todo software livre precisa continuar livre. Depende do grupo da licença:

- **Permissiva:** pode fazer quase tudo, inclusive usar num produto fechado, desde que mantenha os avisos de autoria e licença.
- **Copyleft:** pode usar, modificar e vender, mas quem **distribui** precisa passar o código adiante com a mesma licença.

E o copyleft tem força diferente em cada licença:

| Licença | Tipo | Posso usar num produto fechado? | O que ela pede |
|---|---|---|---|
| **MIT** | permissiva | sim | manter o aviso de copyright e o texto da licença |
| **BSD 3-Clause** | permissiva | sim | igual a MIT, e não usar o nome dos autores pra promover o meu produto |
| **Apache 2.0** | permissiva | sim | manter os avisos, marcar os arquivos que eu mudei e repassar o `NOTICE`, se existir. Inclui licença de patentes |
| **MPL 2.0** | copyleft por arquivo | sim | se eu distribuir, abrir os arquivos MPL, com as minhas mudanças neles. Os meus arquivos separados podem ficar fechados |
| **CDDL** | copyleft por arquivo | sim | parecida com a MPL, mas incompatível com a GPL |
| **LGPL** | copyleft fraco | sim, como biblioteca | abrir as mudanças na biblioteca e deixar o usuário trocar ela por uma versão modificada |
| **GPL** | copyleft forte | não, se eu distribuir | o programa que inclui código GPL sai inteiro com a GPL, com código fonte |
| **AGPL** | copyleft de rede | não, se eu distribuir ou oferecer uma versão modificada pela rede | igual a GPL, e quem usa a minha versão modificada pela internet também tem direito ao código |

**GNU** não é uma licença. É o projeto que criou a família GPL, LGPL e AGPL.

### Exemplos que eu já encontro no dia a dia

| Projeto | Licença |
|---|---|
| React, Next.js, Tailwind CSS, Three.js, FastAPI | MIT |
| Flutter | BSD 3-Clause |
| Kubernetes, PDF.js | Apache 2.0 |
| Syncthing | MPL 2.0 |
| OpenZFS | CDDL (a maior parte) |
| FFmpeg | LGPL 2.1+, e vira GPL se eu ativar certas partes |
| Ansible, uBlock Origin | GPL 3.0 |
| Mastodon, Nextcloud, Grafana | AGPL 3.0 |

## Código disponível não é open source

Existem licenças em que o código tá público, mas com restrição de uso. O nome é **source-available**. Elas costumam proibir que alguém pegue o código e venda um serviço concorrente.

- **BUSL 1.1 (Business Source License):** limita o uso em produção e vira uma licença aberta depois de no máximo 4 anos. O Terraform usa ela desde a versão 1.6.
- **SSPL e RSAL:** o Redis trocou a BSD por essas duas na versão 7.4. Na 8.0, adicionou a AGPL como opção e voltou a ter uma licença open source.
- **Licença própria:** o GSAP é gratuito, até pra site comercial, mas a licença dele não é open source. Ela proíbe usar ele em ferramentas visuais de animação sem código que concorram com o Webflow.

O que eu tiro disso: ver o código no GitHub não diz nada sobre o que eu posso fazer. Quem diz é o arquivo `LICENSE`. E como um projeto pode trocar de licença entre versões, eu preciso olhar a da versão que eu uso.

## Situações práticas

**1. Fiz um site com React e Tailwind pra uma barbearia. Posso cobrar e deixar o código fechado?**
Sim. As duas são MIT. Só preciso manter os avisos de licença das bibliotecas no que eu distribuo.

**2. Modifiquei um programa GPL e uso só no meu computador. Preciso publicar?**
Não. A obrigação aparece quando eu distribuo o programa pra alguém.

**3. Uso um programa GPL modificado no meu servidor, e os clientes acessam pelo navegador. Preciso abrir o código?**
Em geral não, porque eles usam o serviço e não recebem uma cópia do programa. Se fosse **AGPL**, eu teria que oferecer o código da versão modificada pra quem usa.

Mas o JavaScript que vai pro navegador é entregue pro visitante. Então uma biblioteca GPL no **front end** é um caso diferente de um programa GPL no servidor.

**4. Posso vender um software GPL?**
Sim, pelo preço que eu quiser. Só que quem compra recebe o código e pode redistribuir, até de graça.

**5. Escrevi meu código num editor GPL. Meu código vira GPL?**
Não. A licença da ferramenta não passa pro que eu escrevo com ela.

**6. Posso juntar código Apache 2.0 num projeto GPL?**
Com a GPLv3, sim. Só com a GPLv2, não. Nem toda licença aberta combina com outra, então eu preciso conferir antes de misturar.

**7. Publiquei com MIT e me arrependi. Posso fechar?**
Posso mudar a licença das próximas versões, se todo o código for meu. Quem já pegou a versão MIT continua com os direitos dela. Se outras pessoas contribuíram, eu preciso da permissão delas também.

## Qual licença eu coloco no meu projeto?

| O que eu quero | Escolha |
|---|---|
| Que qualquer um use, inclusive empresas, com o mínimo de regra | **MIT** |
| O mesmo, com proteção de patentes no texto | **Apache 2.0** |
| Que quem distribuir uma versão modificada abra o código também | **GPL 3.0** |
| O mesmo, valendo também pra quem oferece como SaaS | **AGPL 3.0** |
| Uma biblioteca que pode ir em projeto fechado, mas com as melhorias dela abertas | **MPL 2.0** ou **LGPL** |
| Vender e não deixar ninguém reutilizar | **proprietário**, com repositório privado |
| Notas e textos, não código | **Creative Commons**, tipo a CC BY 4.0 |

Aplicando nos meus casos:

- **Repositório de estudo com código:** MIT. É simples, e quem estiver aprendendo pode reaproveitar.
- **Repositório só de notas:** CC BY 4.0, que deixa usar dando crédito. A própria Creative Commons não recomenda as licenças dela pra software, então código fica com MIT.
- **Produto que eu quero vender:** proprietário. Se o repositório for público, qualquer um consegue ler o código, mesmo sem ter permissão de usar.
- **Produto que eu quero vender e deixar aberto:** AGPL, com uma licença comercial paga pra quem não quiser cumprir a AGPL. Isso se chama **licenciamento duplo**, e só funciona se eu tiver os direitos de todo o código.

## Como colocar a licença

1. Criar um arquivo `LICENSE` na raiz do repositório. No GitHub: **Add file > Create new file**, digitar `LICENSE` e usar o botão de escolher modelo.
2. Copiar o texto inteiro, sem alterar. Na MIT, só troco o ano e o nome.
3. Citar a licença no README.
4. Preencher o campo `license` do `package.json`, se o projeto tiver um.

O GitHub reconhece as licenças conhecidas e mostra o nome na página do repositório.

**MIT no README e no `package.json`:**

```markdown
## Licença

Esse projeto usa a licença MIT. Veja o arquivo [LICENSE](LICENSE).
```

```json
{
  "license": "MIT"
}
```

**Projeto proprietário.** No arquivo `LICENSE`:

```text
Copyright (c) 2026 Seu Nome. Todos os direitos reservados.

Nenhuma permissão é concedida para usar, copiar, modificar ou distribuir
este software sem autorização por escrito do titular.
```

E no `package.json`:

```json
{
  "license": "UNLICENSED",
  "private": true
}
```

Cuidado com o nome: `UNLICENSED` quer dizer "ninguém tem permissão". Já a **Unlicense** é uma licença que faz o contrário e libera tudo.

## Quando o código é pra um cliente

Essa parte é a que mais me afeta. Pela Lei do Software (art. 4º), quando alguém é contratado pra desenvolver um programa, os direitos ficam com **quem contratou**, salvo se o contrato disser outra coisa.

Ou seja, se eu faço um sistema pra uma padaria e não combino nada, eu posso não ter o direito de reaproveitar aquele código no próximo cliente. Dá pra combinar de dois jeitos:

| | Cessão | Licença de uso |
|---|---|---|
| Quem fica com o código | o cliente | eu |
| Posso reutilizar em outro cliente | só se o contrato deixar | sim |
| Combina com | projeto sob medida, com preço maior | o mesmo sistema vendido pra vários negócios |

O que o contrato precisa responder:

- O cliente recebe o código ou só o direito de usar?
- O direito de usar acaba se ele parar de pagar a mensalidade?
- Eu posso reaproveitar as partes genéricas em outros projetos?
- De quem são o domínio, os textos, as fotos e a marca?
- As bibliotecas open source continuam com as licenças delas?

Um rascunho de cláusula pra licença de uso, pra eu levar pra um advogado revisar:

```text
O sistema é de titularidade do CONTRATADO, que concede ao CONTRATANTE
uma licença de uso não exclusiva e intransferível, válida enquanto este
contrato estiver em vigor. Textos, imagens, marca e domínio fornecidos
pelo CONTRATANTE continuam sendo dele. Componentes de terceiros seguem
as suas próprias licenças.
```

## Antes de usar o código dos outros

- [ ] Tem arquivo `LICENSE`? Se não tem, não uso.
- [ ] É a licença da versão que eu vou instalar?
- [ ] Permite uso comercial?
- [ ] É copyleft? Se for, eu vou distribuir ou colocar na rede?
- [ ] Combina com a licença do meu projeto?
- [ ] Guardei os avisos de copyright?
- [ ] Fontes, ícones, fotos e modelos 3D também têm licença. Eu olhei?

Pra ver as licenças das dependências de um projeto Node:

```bash
npm query '*' | grep '^    "license"' | sort | uniq -c
```

## O que eu tinha entendido errado

| Eu tinha anotado | O certo |
|---|---|
| SaaS só funciona depois do pagamento | Existe SaaS grátis. O que define é rodar no servidor de outra pessoa |
| Software livre tem que continuar livre | Só com copyleft. MIT e Apache 2.0 deixam usar em produto fechado |
| "GNU" e "GNL" como licenças | GNU é o projeto. As licenças são GPL, LGPL e AGPL |
| No adware, a propaganda sai quando compra | Só se o programa oferecer essa opção |
| EULA é a mesma coisa que termos de uso | EULA trata da cópia do programa, termos de uso tratam do serviço |
| No proprietário é proibida qualquer cópia | Depende da licença, e a lei permite uma cópia de segurança |

## Referências

- [Lei 9.609/1998 (Lei do Software)](https://planalto.gov.br/ccivil_03/leis/l9609.htm)
- [Choose a License](https://choosealicense.com/) e a página sobre [projetos sem licença](https://choosealicense.com/no-permission/)
- [GitHub: licenciando um repositório](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
- [GNU: o que é software livre](https://www.gnu.org/philosophy/free-sw.html), [categorias de software](https://www.gnu.org/philosophy/categories.html), [lista de licenças](https://www.gnu.org/licenses/license-list.html) e [FAQ da GPL](https://www.gnu.org/licenses/gpl-faq.html)
- [OSI: definição de open source](https://opensource.org/osd)
- [Mozilla: FAQ da MPL 2.0](https://www.mozilla.org/en-US/MPL/2.0/FAQ/)
- [MariaDB: FAQ da BSL](https://mariadb.com/bsl-faq/)
- [Licenças do Redis](https://redis.io/legal/licenses/) e [licença do GSAP](https://gsap.com/community/standard-license/)
- [WinRAR: licença perpétua](https://www.win-rar.com/license-perpetual-subscription.html)
- [Creative Commons: FAQ](https://creativecommons.org/faq/)
- [npm: campo `license`](https://docs.npmjs.com/cli/v11/configuring-npm/package-json)
