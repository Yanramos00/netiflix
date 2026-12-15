# Regras do projeto · Kit Documental Yr Physio Studio

Regras para quem for mexer no projeto, seja pessoa ou assistente de IA. Leia antes de alterar qualquer coisa.

## 1. Arquitetura

- O projeto é **um único arquivo `index.html`**, com HTML, CSS e JavaScript puros. Não adicione framework, bundler, backend nem dependência de npm.
- Logos e ilustrações ficam **dentro do arquivo**: as logos em base64 e as ilustrações em SVG. Não crie pastas de imagens nem links para arquivos externos.
- O único recurso externo permitido é o Google Fonts.
- Todo o JavaScript fica dentro de uma IIFE com `"use strict"`. Não crie variáveis globais.
- Os dados ficam só no `localStorage`, com as chaves `yr:profile`, `yr:drafts` e `yr:sel`. Não renomeie essas chaves: isso apagaria os rascunhos dos clientes. Se for preciso mudar, escreva uma migração, como a que já existe para as chaves antigas `mv:`.

## 2. Identidade visual

| Elemento | Valor |
|---|---|
| Fundo principal | `#02031c` |
| Azul-marinho da marca | `#000547` |
| Ciano de destaque | `#5ED5FF` |
| Cartões | `#0b1150` / `#131a63` |
| Texto secundário | `#a3abcf` |

- O ciano faz o papel do vermelho da Netflix: botões de destaque, barras de progresso, selos e seleção. Não introduza outra cor de destaque.
- Use sempre as variáveis CSS do `:root` (`--cyan`, `--navy`, `--bg` etc.), nunca a cor escrita direto no código.
- A logo da Yr Physio aparece **só na interface**: barra do topo, capas, abertura e rodapé. **Nunca nos documentos impressos**, que levam a marca da clínica do comprador.

## 3. Tipografia

| Uso | Fonte |
|---|---|
| Títulos grandes, capas e números do Top 6 | Bebas Neue, em caixa alta |
| Interface: menus, botões, formulários | Inter |
| Detalhes de marca, como "D O C U M E N T O" | Poppins |
| Corpo dos documentos A4 | Source Serif 4 |
| Títulos e rótulos dentro dos documentos | Inter |

Não use outras fontes. Use as variáveis `--display`, `--ui`, `--brand` e `--paper`.

## 4. Padrão Netflix

Mantenha os componentes existentes em vez de criar outros parecidos:

- **Hero:** título em Bebas, linha de metadados, descrição, botão branco "Preencher" e botão cinza "Mais informações".
- **Fileiras:** rolagem horizontal com setas que aparecem no hover.
- **Capa (`.tile`):** proporção 16:9, com o "YR" no canto, o código do documento, o título, a ilustração e, ao passar o mouse, um painel com os botões.
- **Top 6 (`.top`):** número grande vazado e pôster vertical 2:3.
- **Modal do documento:** seções no formato de episódios e "Mais títulos como este".
- **Editor:** formulário à esquerda, prévia A4 à direita e, no celular, abas Formulário/Documento.

## 5. Ilustrações

- Todas são **desenhadas em SVG próprio**. Não use imagens de banco (Freepik, Pngtree etc.) nem ícones de terceiros sem licença.
- Padrão de desenho: `viewBox="0 0 120 100"`, preenchimento branco `#fff`, contorno `#000547` com espessura `3.4`, pontas e cantos arredondados e detalhes em `#5ED5FF`.
- Estilo de "adesivo recortado": formas simples, sem fundo, com sombra aplicada pelo CSS.
- Cada documento tem a sua no objeto `ILL`, com a chave igual ao número do documento (por exemplo, `"14"`).

## 6. Documentos

### Para adicionar um documento novo

1. Inclua um objeto no array `DOCS` com `num`, `code`, `title`, `short`, `cat`, `badge`, `match`, `meta`, `tagline`, `sections`, `groups` e `render(v)`.
2. Siga a numeração sequencial `DOC.xx` e não reaproveite números.
3. Use uma das categorias existentes: `Clínico`, `Contratos` ou `Referência`.
4. Crie a ilustração em `ILL` e inclua o número em `TOP`, se ele entrar no Top 6.
5. Atualize a contagem de títulos de cada fileira, os textos que citam "6 documentos" e o `README.md`.

### Ao escrever o `render`

- Comece com `head(this.code)` e termine com `foot(this.code)`.
- Mostre os valores **sempre pelos helpers**, nunca direto no texto:
  - `h.F(campo, largura)`: texto;
  - `h.D(campo)`: data curta;
  - `h.L(campo)`: data por extenso;
  - `h.M(campo)`: valor em reais;
  - `h.N(campo, singular, plural)`: número com unidade ("1 vez", "2 vezes");
  - `h.P(campo)`: porcentagem.
- Campo vazio vira uma linha em branco para preencher à mão. O documento precisa fazer sentido impresso em branco.
- O nome da clínica entra com `clinic(h)`. **Nunca escreva o nome de uma clínica fixo no texto.**
- Assinaturas usam `sig()` e `fisioSig(h)`, dentro de `.sigs`.
- Todo campo precisa de um exemplo (`ex`) fictício e verossímil. Não use dados reais de pessoas.

## 7. Textos

- Escreva em português do Brasil, em tom profissional e direto.
- Evite "(s)" e "(es)" sempre que o número for conhecido: use `h.N`. Mantenha "o(a)" só onde o gênero não é conhecido.
- Confira acentos e crase, e verifique se a marca está escrita certo: **Yr Physio Studio**.
- Ao citar lei ou resolução, use número e ano completos: Lei nº 13.709/2018 (LGPD) e Resolução COFFITO nº 424/2013.

## 8. Conteúdo jurídico

- **Não altere cláusulas sem revisão de um advogado.** Mudanças de texto jurídico vão em commit separado, com a fonte ou a revisão descritas na mensagem.
- Não prometa conformidade legal que o documento não garante.
- Resumos, como o do Código de Ética, devem ser chamados de resumo, nunca de "texto oficial".

## 9. Privacidade (LGPD)

- Nenhum dado digitado pode sair do navegador. Não adicione formulários que enviem dados, APIs nem webhooks.
- Não adicione ferramentas de análise ou rastreamento (Google Analytics, Pixel etc.) que capturem o conteúdo dos campos.
- Nunca coloque dados de pacientes na URL.
- Mantenha o botão **Limpar** e o aviso de que os rascunhos ficam só no navegador.

## 10. Acessibilidade e qualidade

- Elementos clicáveis precisam funcionar pelo teclado (Tab, Enter, Espaço e Esc para fechar).
- Imagens decorativas usam `alt=""`. Botões só com ícone precisam de `aria-label`.
- Respeite `prefers-reduced-motion`: as animações já se desligam por CSS, não crie animação que fuja disso.
- Mantenha o contraste do texto legível sobre os fundos escuros.

### Antes de publicar, teste

- [ ] Computador, largura de 1440 px: hero, fileiras, hover das capas, modal e editor.
- [ ] Celular, largura de 390 px: menu, fileiras e abas do editor.
- [ ] "Preencher exemplo" em cada documento, com a prévia correta.
- [ ] "Imprimir / PDF": cada documento cabe em A4, sem a interface e sem o destaque azul dos campos.
- [ ] Logo e cor da clínica aparecendo nos documentos.
- [ ] Console do navegador sem erros.
- [ ] Rascunho salvo depois de recarregar a página.

## 11. Git e publicação

- A branch `main` é publicada automaticamente pela Vercel. Teste antes de dar `push`.
- Mensagens de commit em português e no imperativo, por exemplo: `Adiciona DOC.19 ficha de avaliação` ou `Corrige quebra de página no DOC.16`.
- Mantenha o repositório **privado**: o código é o produto.
- Não suba senhas, tokens ou dados de clientes.
