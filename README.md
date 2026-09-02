# CompActJr

## Desafios propostos
1. Grid fora do padrão

O bloco de 6 caixas (dentro da seção "Sobre") deveria ser exibido em um grid de 3 colunas, formando duas linhas de três caixas. Atualmente ele está exibindo apenas 2 colunas, quebrando o layout esperado.

Onde procurar: classe .grid-caixas, propriedade grid-template-columns.

2. Links do cabeçalho não levam ao lugar certo

O cabeçalho tem links âncora para duas seções da própria página:

Produtos: é a primeira seção de conteúdo da home e deveria ser aberta ao clicar nesse link.
Sobre: é uma seção interna mais abaixo na página e também deveria ser aberta ao clicar no respectivo link.

Hoje nenhum dos dois funciona corretamente — os href dos links não coincidem com os id das seções de destino.

Onde procurar: os <a href="..."> dentro de <nav> e os atributos id das tags <section>.

3. Botão de download com caminho errado

4. Calculadora de IMC (imc.html) — o clássico erro de script no topo da página

O imc.html tem um formulário com peso e altura, um botão "Calcular IMC" e uma div#resultado para mostrar o valor calculado — sem recarregar a página.

O bug está em onde o <script> foi colocado: ele está dentro do <head>, ou seja, roda antes do navegador ler o <body> e criar o <form id="form-imc"> no DOM. Por isso document.getElementById('form-imc') retorna null, e a linha seguinte (form.addEventListener(...)) explode com TypeError: Cannot read properties of null (reading 'addEventListener'). O script para de executar ali, nenhum listener de submit é registrado, e o formulário volta a se comportar como um formulário comum — recarregando a página ao ser enviado, em vez de calcular o IMC na tela.

Onde procurar: a tag <script> logo no <head> de imc.html.

Correção esperada: mover o código para rodar só depois que o DOM existir — por exemplo, colocando o <script> no fim do <body>, usando o atributo defer, ou envolvendo o código em um listener de DOMContentLoaded.

Proposta de refatoração (depois de corrigir): depois que o formulário estiver funcionando, extraia esse código para um arquivo separado, por exemplo imc.js, e importe com <script src="imc.js" defer></script>. Isso separa estrutura (HTML) de comportamento (JS) e facilita reaproveitar a lógica de cálculo em outras páginas.