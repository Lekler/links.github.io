# links.lekler.com.br

[Links de Alexandre “Lekler” Rodrigues](https://links.lekler.com.br/) · GitHub Pages

O layout **Órbita** destaca o canal principal do YouTube no início da grade. No celular, ele ocupa a primeira linha inteira. A imagem dourada do cabeçalho é decorativa.

A página reúne 13 destinos em HTML, CSS e JavaScript puro. Não há compilação, dependências de execução, cookies ou ferramentas de análise de tráfego. Fontes, ícones e imagens ficam no próprio repositório. Sem JavaScript, a lista inteira, a biografia e o contato permanecem disponíveis.

## Como usar

- Busque por título, descrição, categoria ou palavra-chave. Por exemplo, `fotos` encontra o Flickr e `codigo` encontra o GitHub. A busca ignora acentos e maiúsculas e combina todos os termos com a categoria ativa.
- A primeira visita usa o tema do sistema. A escolha manual de tema fica em `localStorage`, na chave `lekler-theme`. Se o navegador bloquear o armazenamento, a escolha vale para a página aberta.
- O botão de compartilhamento usa o endereço público canônico. Se o compartilhamento nativo falhar, a página tenta copiar o endereço. O botão ao lado do e-mail copia `blog@lekler.com.br`. Se a cópia automática falhar, um diálogo permite selecionar o texto.
- A navegação inclui um atalho para pular ao conteúdo, foco visível, contagem de resultados para leitores de tela, aviso de nova aba e suporte à preferência por movimento reduzido.

| Tecla | Ação |
| --- | --- |
| `/` | Foca a busca quando o cursor está fora de um campo de edição ou diálogo. |
| `Esc` | Na busca, limpa o texto e mantém a categoria. |
| `Enter` | Na busca com um único resultado, move o foco até o link. Outro `Enter` abre o destino. |

## Estrutura

```text
index.html                  links, perfil, contato, metadados e JSON-LD
404.html                    página de endereço não encontrado
assets/css/styles.css       layout, temas e adaptação a telas menores
assets/js/theme.js          tema inicial antes da exibição da página
assets/js/main.js           busca, filtros, teclado, tema, compartilhamento e cópia
assets/fonts/               fontes locais e licenças
assets/img/avatar.avif      retrato otimizado
assets/img/avatar.jpg       retrato alternativo e imagem de compartilhamento
assets/img/orbita.webp      ilustração abstrata do cabeçalho
assets/icons/               favicon SVG e apple-touch-icon
favicon.ico                 favicon legado
robots.txt, sitemap.xml     descoberta pelos mecanismos de busca
CNAME, .nojekyll            domínio e configuração do GitHub Pages
tests/                      testes de integridade e interação
.github/workflows/checks.yml validação de pull requests e de alterações em master
```

## Como editar os links

Em `index.html`, mova ou duplique um `<li>` dentro de `#links-grid`. A ordem do HTML determina a ordem de leitura. A busca e os contadores usam a própria lista. O atributo `data-keywords` é opcional e ajuda a encontrar o destino por outros nomes.

```html
<li class="link-item" data-category="projetos" data-keywords="site pessoal">
  <a class="link-card" href="https://exemplo.com/"
     target="_blank" rel="noopener noreferrer" aria-describedby="new-tab-hint">
    <svg class="icon card-icon" aria-hidden="true"><use href="#i-globe" /></svg>
    <div class="card-text">
      <h3>Nome do projeto</h3>
      <p>Descrição curta do projeto</p>
    </div>
    <svg class="icon card-arrow" aria-hidden="true"><use href="#i-arrow" /></svg>
  </a>
</li>
```

| Filtro | `data-category` | Links |
| --- | --- | ---: |
| Conteúdo | `conteudo` | 5 |
| Projetos | `projetos` | 3 |
| Redes | `redes` | 3 |
| Indico | `recomendo` | 2 |

- Para criar uma categoria, adicione um botão com o mesmo valor em `data-filter`.
- A classe `primary` destaca o canal principal. Para trocar o destaque, mova a classe e coloque o novo item no início da lista.
- Nos links de afiliado, mantenha a categoria `recomendo`, a classe `card-featured`, a indicação junto ao link e `rel="noopener noreferrer sponsored"`. O aviso da Amazon acompanha os resultados filtrados.
- Ao trocar um endereço, confira o campo `sameAs` do JSON-LD e os destinos esperados em `tests/test_site.py`. Ao adicionar ou remover itens, atualize os totais deste documento e dos testes.

## Visualização local e testes

Na raiz do projeto, inicie o servidor com Python 3 e abra [localhost na porta 8000](http://localhost:8000/).

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

O compartilhamento e o acesso à área de transferência dependem do navegador e das permissões de HTTPS ou localhost. Em outro terminal, rode os testes com Python 3 e Node.js.

```sh
python3 -m unittest discover -s tests -v
node --test tests/interactions.test.cjs
node --check assets/js/theme.js
node --check assets/js/main.js
```

Antes de publicar, confira os temas claro e escuro em celular e computador, a busca combinada com os filtros, o estado vazio, o teclado, o aviso de afiliado e as alternativas à cópia automática. Os testes usam recursos locais e não verificam se os serviços externos estão disponíveis.

## Publicação

O GitHub Pages serve os arquivos estáticos do repositório. Preserve `CNAME` e `.nojekyll` e siga o fluxo de revisão da branch `master`. A página 404 usa caminhos absolutos a partir da raiz do domínio personalizado.

## Versão anterior à Órbita

O layout amarelo e preto anterior está guardado na [branch de backup](https://github.com/Lekler/links.github.io/tree/backup/pre-orbita-2026-12-14). Para visualizá-lo sem alterar a versão atual, [baixe o ZIP do commit `9763a41`](https://github.com/Lekler/links.github.io/archive/9763a4197b82759c9abcef101d1ad9947fc94f8f.zip), extraia os arquivos em outra pasta e siga as instruções de visualização local nela.

## Créditos

- Space Grotesk e Chakra Petch sob SIL Open Font License 1.1, em [assets/fonts/OFL.txt](assets/fonts/OFL.txt). A interface usa Space Grotesk.
- Ícones de marca do [Simple Icons](https://simpleicons.org), CC0 1.0. As marcas pertencem a seus respectivos titulares.
- A ilustração de partículas douradas foi gerada com o ImageGen e otimizada em WebP.
- Projeto de origem em [LinkFree](https://github.com/MichaelBarney/LinkFree). Consulte a [licença do repositório](LICENSE).
