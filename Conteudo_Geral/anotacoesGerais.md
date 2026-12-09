## CONCEITOS, FUNDAMENTOS E OBSERVAÇÕES

# *VSCODE*
## COMPLETIONS GITHUB COPILOT
        `--->>> uma sugestão de completação do código que você está escrevendo.
        Para Habilitar/Desabilitar:
            Ctrl+Shift+P
                `-> Digite: GitHub Copilot: Disable Colpetions

# *HTML*

## -------------------------------------------- ESTRUTURA BASE HTML -------------------------------------------- 
    <!DOCTYPE html>
    <hmtl>
        <head>
        </head>

        <body>
        </body>
    </html>

### TAG DE IDIOMA
Tag colocada dentro da abertura de TAG html:
    lang=" "
        Exp.:
            <!DOCTYPE html>
            <html lang="pt-br">
                    `--->> sinaliza que idioma do site será PORTUGUÊS do BRASIL
                <head></head>
                <body></body>
            </html>
                    
## -------------------------------------------- TAGS HEAD --------------------------------------------
A "cabeça" do site, onde ficam as configurações comportamentais, ou seja, as coisas que não aparecem na tela do site.

### <meta charset=" ">
            `--->> sinaliza o PADRÃO DE CARACTERES trabalhado nesse site. Nesse caso (UTF-8), o padrão de caracteres da América Latina, onde se usa acentuações e outros caracteres.
    OBS.: Essa TAG não possui fechamento.
        Exp.:
            <meta charset="UTF-8">

### <meta name="viewport" content="width=device-width, initial-scale=1.0">
            `--->> sinaliza a acessibilidade em que o site é compatível, ou seja, onde ele está adaptado para abrir. O caso acima sinaliza que ele foi feito para ser aberto em computadores e smartphones.
    OBS.: Essa TAG não possui fechamento.

### <title></title>
            `--->> sinaliza o TÍTULO DA PÁGINA, ou seja, o nome que ficará na aba do site.
        Exp.:
            <title>Curso de HTML5</title>

### <link rel="stylesheet" href=" ">
            `--->> linkagem com o arquivo css, que será colocado entre " ".

### <style></style>
            `--->> sinaliza a manipulação do CSS sem precisar criar um arquivo a parte, diretamente no HTML.

### <script></script>
        `--->> indica a inclusão ou execução de um código javascript direto no html, sem precisar criar um arquivo a parte.
    OBS.: em um arquivo html pode haver mais de uma tag "<script>", podendo ser colocada à uma altura preferida da diagramação da página. Na parte HEAD ficam a denominações das funções.
            Exp.:
                <script>
                    function acendeLampada(){

                    }
                </script>

## -------------------------------------------- TAGS BODY --------------------------------------------
As TAGs que fazem parte do visual do site, ou seja, tudo que aparece na tela do site.

### <a></a>
            `--->> cria uma linkagem, ou uma ancoragem. Você pode mascarar o link escrevendo algo entre as TAGs, que ficará em evidência e destacará o local onde será clicado.
    OBS.: deve-se ser indicada na TAG de abertura a referência, ou seja, o link que será redirecionado ao clicar, através do href=" " e colocado o link desejado entre " ". Se for um link externo, ou seja, um site que já existe, não se deve esquecer de manter o http.
        Exp.: 
            <a href="https://www.youtube.com/watch?v=WX9vucyEcJs&list=PLHz_AreHm4dlAnJ_jJtV29RFxnPHDuk9o&index=15">Aula 12 - Curso HTML5 - Curso em Vídeo</a>
        caso a linkagem seja com uma página própria deve-se descrever o arquivo e a pasta, caso esteja em pasta diferente da raiz.
        Exp.:
            <a href="pagina2.html">Página 2 do site</a>
    DICA: ao criar um link, quando o usuário clicar no local indicado, a página será redirecionada para o link que foi especificado. Caso você tenha interesse que o usuário permaneça na sua página, e seja aberto outra aba com o link indicado, você pode, ainda na TAG de abertura, acrescentando TARGET e escolhendo a especificação "_blank" você direciona o conteúdo do link para outra aba.
        Exp.:
            <a href="pagina2.html" target="_blank"></a>

### <button></button>
            `--->> cria um botão na página.

### <div></div>
            `--->> cria uma "caixa" divisória.

### <iframe></iframe>
            `--->> cria um elemento usado para incorporar outra página ou conteúdo externo dentro da página atual. Não é uma TAG multimídia mas pode ser utilizada para incorporar vídeos do Youtube, mapas e players de áudios.

### <label></label>
        `--->> anexa uma informação ao local informado, geralmente para identificar para quê serve aquele campo.
            Exp.:
                <label>E-mail</label>

### <map></map>
        `--->> cria um mapa de imagem (image map), permitindo definir diferentes áreas clicáveis dentro de uma única imagem, ou seja, transformar uma imagem em várias áreas interativas e clicáveis, cada uma podendo ter seu próprio link ou ação. Para utilização dessa ferramenta é preciso se atentar à alguns detalhes:
    - usemap=" "
            `--->> colocado na imagem que será utilizada como mapa, e usando o "#" para fazer a ligação com o nome escolhido para o mapa.
                    Exp.: 
                        <img src="brasil.png" usemap="#mapa-brasil">
    - name=" "
            `--->> identifica o mapa.
                    Exp.:
                        <map name="mapa-brasil">
    - <area>
            `--->> utilizada em conjunto com o <map>, sinaliza a área de clique.
                    Exp.:
                        <img src="brasil.png" usemap="#mapa-brasil">
                        <map name="mapa-brasil">
                            <area shape="rect"
                                coords="10,10,100,100"
                                href="sao-paulo.html"
                                alt="São Paulo">
                        </map>
    - shape=" "
            `--->> define o formato da área clicável.
                - rect
                    `--->> retangulo, onde para as coordenadas são dois pontos (um pra X e um pra Y em cada ponto) compostas de quatro valores, sendo respectivamente:
                        1°: valor (x1): coordenada X do canto superior esquerdo.
                        2°: valor (y1): coordenada Y do canto superior esquerdo.
                        3°: valor (x2): coordenada X do canto inferior direito.
                        4°: valor (y2): coordenada Y do canto inferior direito.
                                Exp.:
                                    coords="10,10,100,100"
                - circle
                    `--->> círculo, onde para as coordenadas deve-se informar o ponto do centro da circunferência e o tamanho (em pixel) do raio.
                            Exp.:
                                coords="158,243,12"
                                            `--->> onde 158,243 é o ponto central, e 12 é a medida do raio em pixels.
                - poly
                    `--->> polígono, onde para as coordenadas podem haver de três até quantos pontos você achar necessário para demarcar o local. O primeiro ponto sempre começa pelo ponto superior esquerdo, indo no sentido horário.
                            Exp.:
                                coords="28,143,83,216,84,249,27,169"
                - default
                    `--->> toda a área restante.
    - coords=" "
            `--->> define as coordenadas da área clicável.
                    Exp.:
                        coords="10,10,100,100"
    - href=" "
            `--->> determina para onde o usuário será redirecionado após clicar.
                    Exp.:
                        href="sao-paulo.html"
            OBS.: caso você queira que seja apresentado um local específico do html informado, pode usar "#" pa linkar com o local específico.
                    Exp.:
                        href="google-glass.html#tela"
                                `--->> nesse caso, vai ser aberto o arquivo "google-glas" e será procurado a parte de id="tela".
    - alt=" "
            `--->> descreve a área clicável.
                    Exp.:
                        alt="São Paulo"
    - target=" "
            `--->> estipula o local onde será aberta a página.
                    Exp.:
                        target="janela"
                                `--->> informa que será aberto no local com o name="janela"

### <script></script>
        `--->> indica a inclusão ou execução de um código javascript direto no html, sem precisar criar um arquivo a parte.
    OBS.: em um arquivo html pode haver mais de uma tag "<script>", podendo ser colocada à uma altura preferida da diagramação da página.

### <span></span>
        `--->> evidencia um local, facilitando o trabalho de modificação ou atribuição de identificadores nele.


## ATRIBUTOS
        `--->> informação extra que você coloca dentro da TAG para configurar ou modificar o comportamento ou característica dela.

### class=" "
        `--->> cria uma identificação para o local indicado, chamado CLASSE.

### id=" "
        `--->> cria uma identificação ÚNICA para o local indicado, chamado ID.

### OBS.: uma CLASSE pode ser repetida em vários elementos, mas um ID é único, não podendo ser atribuído à outro elemento.

### action=" "
        `--->> usado principalmente na TAG <form>, define para onde os dados do formulário serão enviados, que é o local informado entre " ".
                    Exp.:
                        <form action="/login">
                            `--->> informa que esse formulário vai pegar os dados (action) e enviará para "/login".

### alt=" "
        `--->> usado dentro da TAG <img>, descreve a imagem em formato de texto. Muito importante para acessibilidade e para situações não consegue ser carregada.
                    Exp.:
                        <img alt="Duas mão dadas">

### checked
        `--->> geralmente usado em <input> do tipo "checkbox" ou "radio", é colocado na opção que deseja que venha marcado por sugestão inicial, padrão ou opção comumente mais marcada, mas que não impede o usuário de fazer outra escolha de marcação.

### cols=" "
        `--->> defina a largura aproximada do campo de texto do formulário, considerando a quantidade de caracteres por linha.
                    Exp.:
                        <textarea cols="40"></textarea>
                                    `--->> sinaliza espaço de 40 caracteres amostra por linha.

### disabled
        `--->> desabilita o campo para que o usuário não interaja com ele. Muito usado quando não há opção do usuário mudá-lo, ou caso precise preencher algum outro campo para habilitá-lo. O "disabled" não oculta o local, só "bloqueia" modificações. Ele geralmente não permite que o usuário selecione e copie o texto.

### for=" "
        `--->> geralmente usado em IMPUT, ele conecta a LABEL ao INPUT, para quando o usuário clicar no texto "E-mail" o INPUT receber foco automaticamente, melhorando a acessibilidade, facilitando a navegação, aumentando a área clicável e ajuda leitores de tela.
    OBS.: o FOR deve ser igual ao ID do input.
                    Exp.:
                        <label for="email"> E-mail </label>
                        <input id="email" type="email">
                
### list=" "
        `--->> serve para vincular um campo de entrada <input> a um <datalist>. O valor dentro das aspas deve ser igual ao "id" do "<datalist>".

### maxlength=" " (máximo de caracteres aceitos)
        `--->> geralmente usado em <textarea> ou <input>, estipula a quantidade máxima de caracteres aceitos naquele input, impossibilitando digitar mais números.
                    Exp.:
                        <input type="password" maxlength="10">
                                    `--->> indica que a senha não poderá receber mais que 10 caracteres.

### method=" "
        `--->> define qual método será utilizado para enviar os dados de um formulário para o servidor. Usado dentro da TAG <form>, os dois tipos são:
            - GET
                `--->> envia os dados pela URL, onde os dados ficam visíveis na barra de endereço. É o metodo mais veloz, porém, menos seguro, pois os dados ficam expostos.
                        Exp.:
                            <form method="GET">
                                Exemplo de Site: Google
                DICA: para campos simples, como simples buscar, utilizar o "GET".
            - POST
                `--->> envia os dados no corpo da requisição, sem colocá-lo diretamente na URL. É o metodo um pouco mais lento, porém, mais seguro, pois os dados não ficam expostos.
                        Exp.:
                            <form method="POST">
            DICA: para formulários mais complexos, e que pedem informações como senhas ou números de cartões de créditos, utilizar o "POST".
        OBS.: o "mais seguro" do POST quer dizer apenas que ele é mais seguro que o "GET", mas não que ele seja totalmente seguro, pois não inclui requisitos importantes, como criptografia, precisando de protocolos de segurança mais poderosos.

### min=" "
        `--->> mínimo valor que precisará informar.

### max=" "
        `--->> máximo valor que precisará informar.

### name=" "
        `--->> indentifica o campo quando os dados de um formulário são enviados, definindo o nome da informação que será enviada ao servidor.
                    Exp.:
                        <input type="text" name="nome">
                                        `--->> quando escrever "João" será enviado para o servidor "nome=João".

### placeholder=" "
        `--->> geralmente usado em <textarea> ou <input>, ele mostra um texto de dica dentro do campo, antes do usuário digitar algo. Quando o usuário começa a digitar, este texto some. Serve para dar uma sugestão rápida do que deve ser escrito naquele local.

### readonly
        `--->> impede que o usuário modifique o conteúdo do campo de texto, mas permite que ele visualize, e até selecione e copie o texto.
                    Exp.:
                        <textarea readonly>
                            Este texto não pode ser alterado.
                        </textarea>

### required
        `--->> torna o preenchimento desse campo obrigatório antes do envio do formulário.
                    Exp.:
                        <textarea required></textarea>

### rows=" "
        `--->> defina a quantidade de linhas visíveis inicialmente dentro do campo de texto.
                    Exp.:
                        <textarea rows="5"></textarea>
                                    `--->> sinaliza espaço de 5 linhas amostra.

### selected
        `--->> geralmente usado em uma opção de <select>, é colocado na <option> que deseja que venha selecionado por sugestão inicial, padrão ou opção comumente mais escolhida, mas que não impede o usuário de fazer outra escolha de marcação.
                    Exp.:
                        <option selected>

### size=" " (máximo de caracteres vivíveis)
        `--->> geralmente usado em <textarea> ou <input>, estipula um tamanho para a caixa onde será digitado as informações, que ficará a mostra, não impossibilitando digitar mais que o indicado.
                    Exp.:
                        <input type="text" size="20">
                                    `--->> indica que receberá um nome e o máximo de caracteres que aparecerá por vez é 20.

### step=" "
        `--->> define um intervalo entre valores permitidos em um campo numérico em um <input> de type "number" ou "range", permitindo que o usuário insira apenas valores que avancem de acordo com o número informado. Por boa prática, deve-se informar um valor mínimo e um valor máximo.
                    Exp.:
                        <input type="range" min="0" max="10" step="2">
                                                `--->> permite que deslize de 2 em 2 valores.

### type=" "
        `--->> mais usado em input, define o tipo/comportamento de um elemento, ou seja, identifica que tipo de informação será informada naquele local, podendo ser:
            - text
                `--->> texto.
            - number
                `--->> números.
            - date
                `--->> datas.
            - email
                `--->> entende que aquilo é um e-mail, e pode até validar automaticamente.
            - password
                `--->> sinaliza que será um local de informar senha, e esconde os caracteres.
            - button
                `--->> botão.
            - submit
                `--->> aquele local servirá para envio de formulários. Quando o usuário clica no botão, o formulário é enviado e os dados vão para o ACTION do <form>. O navegador pega os inputs, coleta os valores e envia para o backend.
                    Exp.:
                        <form action="/login" method="POST">
                            <input type="email" name="email">
                            <input type="password" name="senha">

                            <input type="submit" value="Entrar">
                        </form>
                            `
                              `--->> informa que ao clicar o e-mail e a senha serão enviados para "/login" usando POST.
                DICA: hoje em dia, em projetos modernos, geralmente é usado <button type="submit"> porque é mais flexível que <input type="submit">.
            - file
                `--->> aquele local servirá para envio de arquivos. Quando o usuário clica no botão, o arquivo é enviado e os dados vão para o ACTION do <form>. O navegador pega os inputs, coleta os valores e envia para o backend.
            - checkbox
                `--->> é utilizado quando o usuário pode marcar várias opções ao mesmo tempo. Muito usado em "Aceitar Termos", selecionar interesses, filtros, multiplas escolhas...
                    Exp.:
                        <input type="checkbox"> Músicas
                        <input type="checkbox"> Filmes
                        <input type="checkbox"> Jogos
            - radio
                `--->> diferente do CHECKBOX, o usuário só pode escolher UMA das opções.
                    Exp.:
                        <input type="radio" name="pagamento">
                            Pix
                        <input type="radio" name="pagamento">
                            Cartão
                        <input type="radio" name="pagamento">
                            Boleto
                                `
                                  `--->> OU escolhe pix OU cartão OU boleto, nunca vários ao mesmo tempo.
                DICA: o segredo do RADIO é o atributo NAME. Se o NAME for o mesmo (Exp.: name="pagamento") para todos o navegador entende que eles competem entre si.
            - range
                `--->> cria um controle deslizante (slider) que permite ao usuário selecionar um valor dentro de um intervalo.
            - color
                `--->>  cria uma caixa seletora de cores que permite selecionar uma cor desejada.
            OBS.: você pode escolher a sugestão de cor inicial usando o value=" " e informando o valor hexadecimal da cor.
                            Exp.:
                                <input type="color" value="#ff0000">
                                                `--->> inicia com a cor vermelha.
            ATENÇÃO: colocar o nome, no type="color" não resolve, tem que ser FORMATO HEXADECIMAL.

### OBS.: informar o TYPE é importante pois muda o comportamento, validação, teclado no celular e acessibilidade. Por exemplo, no celular, informar TYPE como EMAIL já faz o teclado abrir com @, para facilitar.

### value=" "
        `--->> define o valor de um campo ou variável como uma string, a partir do valor informado entre aspas (ou não informado, caso não haja valor dentro de value=" ", atribuindo uma string vazia). Esse valor é atribuido inicialmente, mas pode ser mudado depois.
                    Exp.:
                        value=" "
                                `--->> inicia com o valor vazio.
                        value="Olá"
                                `--->> inicia com o valor Olá.
                        value="10"
                                `--->> inicia com o valor 10.
    OBS.: o "placeholder" tem uma finalidade parecida, mas ao clicar e começar a digitar o texto some, já no "value" o valor inicia lá e só será mudado se for apagado.

## MANIPULADORES DE EVENTOS
        `--->> é uma ocorrência ou ação que acontece durante a interação com a página ou com um elemento, ligado ao JavaScript. Ou seja, quando o usuário interage com a página e acionado alguma ação do JavaScript.

### on
        `--->>> chamada de execução atravéz de uma ação esperada. O que será chamado estará especificado entre " ", como por exemplo uma função.

### onblur

### onclick=" "
        `--->>> chamada em caso de click no local indicado.
                Exp.:
                    <img onclick="funcaoAcenderLuz()">

### onchange=" "
        `--->> define o que acontece quando o usuário altera o valor de um componente, permitindo detectar quando o usuário confirma que fez uma escolha ou modificou alguma informação. Ou seja, se o usuário alterar e confirmar a alteração do valor, o "onChange" é acionado.

### onfocus

### oninput=" "
        `--->> evento JavaScript que é executado sempre que o valor de um campo é alterado pelo usuário. Assim como o "onChange", porém não precisa de confirmação, apenas de alteração do valor. Ou seja, mesmo que o usuário apenas altere o valor, o "oninput" é acionado.
                    Exp.:
                        <input type="color" value="#ff0000" oninput="console.log(this.value)">
                                        `--->> ao alterar o valor da cor, o JavaScript vai chamar o "Console.log".

### onkeydown

### onkeyup

### onmousemove=" "
        `--->>> chamada em caso de movimentação do mouse sobre o local indicado.
                Exp.:
                    <img onmousemove="funcaoAcenderLuz()">

### onmouseout=" "
        `--->>> geralmente utilizado em conjunto com o "onmousemove", atribui outra ação caso o mouse seja retirado de cima do local indicado.
                Exp.:
                    <img onmouseout="funcaoApagarLuz()">

## -------------------------------------------- TAGS DE FORMULÁRIOS --------------------------------------------
Essas TAGs criam áreas onde o usuário pode inserir informações, selecionar opções e enviar dados para um sistema.

### <datalist></datalist>
            `--->> cria uma lista de sugestões para um campo <input>, colocando <option> dentro. Ele funciona como um autocomplete nativo do navegador, onde o usuário pode escrever livremente ou escolher uma das sugestões disponíveis.
                        Exp.:
                        <label for="cidade">Cidade:</label>
                        <input list="cidades" id="cidade" name="cidade">
                        <datalist id="cidades">
                            <option value="Fortaleza">
                            <option value="São Paulo">
                            <option value="Rio de Janeiro">
                            <option value="Salvador">
                        </datalist>

### <form></form>
            `--->> cria uma "caixa" para agrupar os campos que fazem parte de um formulário.

### <fieldset></fieldset>
            `--->> cria um "grupo" que junta os elementos de uma mesma espécie, em um formulário. Visualmente, o "<fieldset>" cria uma borda que engloba todo o grupo, mas pode ser trabalhada depois.
                        Exp.:
                            <form>
                                <fieldset>
                                    Dados Pessoais
                                        Nome:
                                        Idade:
                                        Sexo:
                                </fieldset>
                            </form>

### <legend></legend>
            `--->> define um título ou legenda para o grupo, ou seja, sinaliza o elemento que indicará a principal finalidade daquele local. Quando você sinaliza o que parte será o "<legend>", essa parte ficará evidenciada "em cima" da linha do "<fieldset>".
                        Exp.:
                            <form>
                                <fieldset>
                                    <legend>Dados Pessoais</legend>
                                        Nome:
                                        Idade:
                                        Sexo:
                                </fieldset>
                            </form>

### <input>
            `--->> usado para receber informações digitadas ou selecionadas pelo usuário numa página. A TAG <input> não possui uma TAG de fechamento, com seus atributos sendo informados na TAG de abertura.
                        Exp.:
                            <input type="text" placeholder="Digite seu nome">
    OBS.: é aconselhado que toda caixa de <input> tenha os atributos type=" ", name=" " e id=" ".

### <select></select>
            `--->> cria uma lista de opções, permitindo que o usuário escolha entre essas.

### <option></option>
            `--->> define as opções disponíveis dentro de uma lista de seleção (<select>).

### <optgroup></optgroup>
            `--->> agrupa opções relacionadas dentro de um <select>, permitindo organizar as opções em categorias, facilitando a escolha do usuário.
                        Exp.:
                            <label>Escolha um veículo:</label>
                                <select>
                                    <optgroup label="Carros">
                                        <option value="fiat">Fiat</option>
                                        <option value="ford">Ford</option>
                                    </optgroup>

                                    <optgroup label="Motos">
                                        <option value="honda">Honda</option>
                                        <option value="yamaha">Yamaha</option>
                                    </optgroup>
                                </select>

### <textarea></textarea>
            `--->> cria um campo de texto com múltiplas linhas, permitindo que o usuário digite textos maiores, como comentários, mensagens ou descrições.

## -------------------------------------------- TAGS SEMANTICAS -------------------------------------------- 
Essas TAGs deixam o html mais semântico, ou seja, mais organizado.

### <header></header>
            `--->> informa a parte do site equivalente ao CABEÇALHO.
    OBS.: o HEADER não obrigatoriamente precisa ser usado apenas uma vez. Ele pode ser usado também para sinalizar um cabeçalho de artigo, um cabeçalho de sessão...

### <main></main>
            `--->> informa a área principal do site, sinalizando a área mais importante.

### <section></section>
            `--->> informa a um agrupamento de sessão do site, colocando junto um conteúdo relacionado com outro. Pode haver mais de uma SECTION no código, e cada uma representa um assunto diferente.

### <aside></aside>
            `--->> informa a área do conteúdo secundário do site, geralmente usado para conteúdos laterais ou periféricos.

### <footer></footer>
            `--->> informa a área de rodapé do site.

### <figure></figure>
            `--->> agrupa elementos visuais como imagens, gráficos, trechos de códigos, ilustrações, tabelas.

### <nav></nav>
            `--->> sinaliza um menu de navegação

### <article></article>
            `--->> sinaliza a sessão de ARTIGO, que é onde fica especificações, artigos e notícias do site.

## -------------------------------------------- TAGS DE MULTIMÍDIA -------------------------------------------- 

### <audio></audio>
            `--->> adiciona ou reproduz arquivos de áudio diretamente em uma página web, como músicas, podcast, efeitos sonoros e gravações. Ela permite incorporar um reprodutor de áudio no seu site sem precisar utilizar JavasScript ou plugins externos.
                    Exp.:
                        <audio controls>
                            <source src="musica.mp3" type="audio/mpeg">
                        </audio>
    OBS.: o "controls" é um atributo da TAG <audio>, colocados dentro da TAG de abertura, como:
        - src
                `--->> define o caminho ou endereço do arquivo de áudio, podendo ser um arquivo interno (dentro da pasta do projeto) ou uma URL externa.
                            Exp.:
                                <audio src=" ">
        - controls
                `--->> adiciona os controles de reprodução, como:
                    - ícone de reproduzir e pausar
                    - controle de volume
                    - barra de progresso
                    - duração do áudio
                            Exp.:
                                <audio controls>  </audio>
        - autoplay
                `--->> tenta reproduzir automaticamente.
                            Exp.:
                                <audio autoplay>  </audio>
        - loop
                `--->> reproduz continuamente.
                            Exp.:
                                <audio loop>  </audio>
        - muted
                `--->> inicia sem som.
                            Exp.:
                                <audio muted>  </audio>
        - preload
                `--->> define quanto do áudio será carregado antecipadamente, antes do usuário clicar para reproduzir. Muito útil para controlar o consumo de internet, melhorar o desempenho da página e proporcionar uma experiência melhor ao usuário.
                Ele possui três valores principais:
                    - none
                            `--->> indica ao navegador que ele não deve carregar o áudio antecipadamente. Bem útil para quando o site tem muitos áudios e o usuário provavelmente não terá interesse de ouvir todos.
                                    Exp.:
                                        <audio preload="none">  </audio>
                    - metadata
                            `--->> indica que o navegador deve carregar apenas os metadados do áudio, sem precisar baixar antecipadamente o arquivo inteiro. Os metadados podem incluir duração do áudio, informações sobre as faixas e informações necessárias para identificar e preparar a mídia. Ótimo para saber quantos minutos tem um áudio sem precisar baixar o arquivo para descobrir.
                                    Exp.:
                                        <audio preload="metadado">  </audio>
                    - auto
                            `--->> indica que o navegador pode baixar o arquivo inteiro antecipadamente, mesmo que o usuário ainda não tenha clicado no play. Muito usado quando se tem certeza que aquele áudio será executado durante a visita.
                                    Exp.:
                                        <audio preload="none">  </audio>
        OBS.: o atributo "autoplay" tem prioridade sobre o "preload".

### <img src=" ">
            `--->> adiciona uma imagem. Entre " " será descrito a localização da imagem.
    OBS.: Essa TAG não possui fechamento.
                    Exp.:
                        <img src="pasta/imagem.png">
    OBS.: essa TAG serve para quando a imagem está salva na pasta do projeto, onde entre " " será colocado o percurso nas pastas que o site terá que percorrer para encontrar a imagem. Não esquecer de colocar a descrição do tipo de arquivo da imagem também. Caso a imagem seja tirada direto da internet, colocar entre " " link de endereço completo, copiando com um click com o botão direito do mouse e selecionando a opção "Copiar endereço da imagem".
                    Exp.:
                        <img src="https://example.com/imagem.png">

### <figcaption></figcaption>
            `--->> pode ser usada dentro de <figure> fornecendo uma legenda para a imagem.
                    Exp.:
                        <figure>
                            <img src="grafico.png" alt="Gráfico de vendas">
                            <figcaption>Vendas ao longo de 2025</figcaption>
                        </figure>

### <video></video>
            `--->> insere e reproduz vídeos diretamente em uma página web, sem precisar de plugins externos.
                    Exp.:
                        <video src="video.mp4" controls width="500">
                            Seu navegador não suporta vídeos.
                        </video>
        OBS.: o "controls" é um atributo da TAG <video>, colocados dentro da TAG de abertura, como:
        - src
                `--->> define o caminho ou endereço do arquivo de vídeo, podendo ser um arquivo interno (dentro da pasta do projeto) ou uma URL externa.
                            Exp.:
                                <video src=" ">
        - controls
                `--->> adiciona os controles de reprodução, como:
                    - ícone de reproduzir e pausar
                    - controle de volume
                    - barra de progresso
                    - duração do vídeo
                            Exp.:
                                <video controls>
        - autoplay
                `--->> tenta reproduzir automaticamente.
                            Exp.:
                                <video autoplay>
        - loop
                `--->> reproduz continuamente.
                            Exp.:
                                <video loop>
        - muted
                `--->> inicia sem som.
                            Exp.:
                                <video muted>
        - poster
                `--->> define uma imagem de capa antes da reprodução.
        - width
                `--->> define a largura do vídeo.
        - height
                `--->> define a altura do vídeo.

## -------------------------------------------- TAGS DE TABELA -------------------------------------------- 

### <table></table> 
            `--->> cria um local de tabela.
### <caption></caption>
            `--->> indica a legenda da tabela, ou seja, o título da tabela.
### <tr></tr>
            `--->> sinaliza uma linha da tabela, ou table rows.
### <td></td>
            `--->> sinaliza uma coluna da tabela, também conhecida por CÉLULA, ou seja, em quantas partes a linha da tabela é dividida. Ou table data.
    OBS.: utilizando a opção ROWSPAN na TAG de abertura de TD e especificando quantos espaços ele pegará verticalmente na tabela, você espande a quantidade de células que será ligadas a ele.
                    Exp.:
                        <td rowspan="2">Carro</td>
                                --------------------------          
                                |          -> Popular    |          ----------------------
                                |         /              |          |       | Popular    |
                                | Carro -                |          | Carro |------------|
                                |         \              |          |       | Utilitário |
                                |          -> Utilitário |          ----------------------
                                --------------------------   
    OBS.: utilizando a opção COLSPAN na TAG de abertuda de TD e especificando quantos espaços ele pegará horizontalmente na tabela, tomando o lugar das células.   
                    Exp.:
                        <td colspan="2"></td>
                                ---------------------------
                                |       Duas Rodas       |
                                --------------------------
                                | Bicicleta |   Monark   |
                                --------------------------
                                |   Moto    |   Honda    |
                                --------------------------
                                |       Quatro Rodas     |
                                --------------------------
                                |   Carro   | Chevrolet  |
                                --------------------------                    
                                | Caminhão  |  Mercedes  |
                                --------------------------


## -------------------------------------------- TAGS DE LISTAS -------------------------------------------- 

### <ul></ul>
            `--->> lista não ordenada, ou unordered lists

    OBS.: as listas não ordenadas tem 3 tipos diferentes de ordenação, quando colocada type=" " dentro da TAG de aberturta. Os tipos são:
            type="square"
                    `--->> transforma o caractere de ordenação em quadrado
            
            type="circle"
                    `--->> transforma o caractere de ordenação em círculo com a borda preta e o meio branco
                
            type="disc"
                    `--->> transforma o caractere de ordenação em bolinha toda preta

### <ol></ol>
            `--->> lista ordenada, ou ordered lists

    OBS.: as listas ordenadas tem 3 tipos diferentes de ordenação, quando colocada type=" " dentro da TAG de aberturta. Os tipos são:
            type="1"
                    `--->> ordenação numérica
                Exp.:
                    1.Thatianny
                    2.João
                    3.Lucas
                    4.Pedro
                    5.Guilherme

            type="a"
                    `--->> ordenação alfabética minúscula
                Exp.:
                    a.Thatianny
                    b.João
                    c.Lucas
                    d.Pedro
                    e.Guilherme

            type="A"
                    `--->> ordenação alfabética maiúcula
                Exp.:
                    A.Thatianny
                    B.João
                    C.Lucas
                    D.Pedro
                    E.Guilherme

            type="i"
                    `--->> ordenação alfabética romana minúscula
                Exp.:
                    i.Thatianny
                    ii.João
                    iii.Lucas
                    iv.Pedro
                    v.Guilherme

            type="I"
                    `--->> ordenação alfabética romana maiúscula
                Exp.:
                    I.Thatianny
                    II.João
                    III.Lucas
                    IV.Pedro
                    V.Guilherme

    OBS.: caso coloque um typo diferente, ou não especifique nenhum tipo, a lista tomará por padrão a ordenação numérica.

    DICA: há a opção de escolher onde a lista começará utilizando START logo após o TYPE e especificando em qual posição ele irá começar.
        Exp.:
            <ol type="A" start="3">
                =>  C.Pedro
                    D.Guilherme
                    E.Martins
    OBS.: o START recebe apenas números, sinalizando a coloção que irá iniciar, ou seja 3 = terceira colocação = letra C.

### <li></li>
            `--->> itens da lista, ou list items

    OBS.: você pode colocar uma lista dentro de outra lista:
        Exp.:
            <ol>
                <li>Carros</li>
                <li>Motos</li>
                    <ol>
                        <li>Titan</li>
                        <li>Yamaha</li>
                    </ol>
                <li>Bicicleta</li>
                <li>Avião</li>
            </ol>

## -------------------------------------------- TAGS DE TEXTO -------------------------------------------- 

### <h> - TÍTULOS

    <h1></h1>-----
    <h2></h2>     |
    <h3></h3>     |----->> HIERARQUIA DE TÍTULOS
    <h4></h4>     |
    <h5></h5>     |
    <h6></h6>-----
### <hgroup></hgroup>
            `--->> faz um agrupamento de títulos
        Exp.:
            <hgroup>
                <h1></h1>
                <h2></h2>
            </hgroup>

### <p></p>
            ` --->> PARÁGRAFO

### <br>
            `--->> quebra de linha. A cada <br> colocado, uma linha é pulada. Você pode dar vários ENTERs, mas o html não reconhecerá nenhum.
    OBS.: essa TAG não possui fechamento mas, caso aplique uma abertura e fechamento, pode-se especificar um texto entre eles.

### &nbsp;
            `--->> aplica um espaçamento extra no local. A cada &nbsp; colocado, um espaçamento extra é colocado. Você pode dar vários espaçamentos, mas o html só reconhecerá um.
    OBS.: essa TAG não possui fechamento e nem < >.

### <wbr>
            `--->> aplica uma quebra em palavras grandes, para melhorar a formatação de texto.
        Exp.:
            super-humano
                => super-<wbr>humano
                    => super-
                       humano
    OBS.: Em palavras grandes, sem hífem, o WBR quebra a palavra mas não acrescenta hífem, como o correto pela língua portuguesa.

    DICA: se quiser quebrar um endereço de e-mail ou site, use WBR. Se quiser quebrar palavras, use &SHY;.

### &shy;
            `--->> aplica a quebra da palavra, assim como o WBR, mas aplica o hífem, como manda a língua portuguesa.
        Exp.:
            vídeoconferência
                wbr = vídeocon
                      ferêmcia
                &shy; = vídeocon-
                        ferência

### <hr>
            `--->> aplica uma quebra horizontal com uma linha de uma ponta a outra do container.

### <b></b>
            `--->> negrito (bold).
        
### <i></i>
            `--->> itálico.

### <em></em>
            `--->> além de colocar a letra em itálico, sinaliza para o html que você quer dar uma ênfase semântica na palavra.

### <del></del>
            `--->> passa um risco no meio da palavra. Antes utilizada na TAG <s></s>.

### <sub></sub>
            `--->> cria uma formatação de "subescrito"

### <sup></sup>
            `--->> cria uma formatação de "sobrescrito"

### <iostream></iostream>
            `--->> sinaliza que aquele trecho deve ser apresentado como formatação web, não como texto normal. Ou seja, se ele for escrito como um código ou TAG, não será acionado a função do código.

### <code></code>
            `--->> sinaliza que aquele trecho deve ser apresentado como código, não como texto normal. Ou seja, se ele for escrito como um código, não será acionado a função do código.

### <pre></pre>
            `--->> em conjunto com a <code>, sinaliza um local préformatado, e diz que deve ser exibido igual foi escrito.
            
### SÍMBOLOS ESPECIAIS
        Alguns caracteres especiais podem ser encontrados no teclado, mas alguns não conseguem ser escritos no site a menos que use códigos.
            
#### Símbolos de Moedas:
            &pound;
                `--->> símbolo da moeda de Libra
            &yen;
                `--->> símbolo da moeda de Yene, do Japão
            &euro;
                `--->> símbolo da moeda de Euro
            &copy;
                `--->> símbolo de Copyright
            &reg;
                `--->> símbolo de Marca Registrada, ou Referência
            &trade;
                `--->> símbolo de Trade Marc
#### Símbolos Aritméticos:
            &lt;
                `--->> menor que
            &gt;
                `--->> maior que
            &le;
                `--->> menor ou igual a
            &ge;
                `--->> maior ou igual a        
            &permil;
                `--->> símbolo do permil, ou seja dividido por mil (assim como porcento é dividio por cem)
            &sum;
                `--->> símbolo de soma, ou Sigma Maiúsculo
            &infin;
                `--->> símbolo de infinito
            &times;
                `--->> símbolo de multiplicação
            &plusmn;
                `--->> símbolo de mais ou menos
            &oplus;
                `--->> símbolo de mais dentro de uma circunferência
            &radic;
                `---> símbolo de radiciação, ou raiz quadrada
            &ne;
                `--->> símbolo de diferente de
#### Letras Gregas:
            &delta;
                `--->> letra Delta minúscula
            &Delta;
                `--->> letra Delta maiúscula
            &lambda;
                `--->> letra Lambda minúscula
            &Lambda;
                `--->> letra Lambda maiúscula
            &omega;
                `--->> letra Ômega minúscula
            &Omega;
                `--->> letra Ômega maiúscula
            &phi;
                `--->> letra Phi minúscula
            &Phi;
                `--->> letra Phi maiúscula
            &sum;
                `--->> letra Sigma maiúsculo
#### Setas:
            &larr;
                `---> seta para a esquerda, ou left arrow
            &rarr;
                `---> seta para a direita, ou right arrow
            &Rarr;
                `---> seta ESPECIAL para a direita
            &uarr;
                `---> seta para cima, ou up arrow
            &darr;
                `---> seta para baixo, ou down arrow
            &harr;
                `---> seta para esquerda e direita, ao mesmo tempo
#### Naipes de Cartas:
            &spades;
                `--->> Naipe de Espadas
            &clubs;
                `--->> Naipe de Paus
            &hearts;
                `--->> Naipe de Copas
            &diams;
                `--->> Naipe de Ouros

# *CSS*

## SELETORES
            `--->> indicador de qual área será modificada.
### Seletor de TAG
            `--->> usado para modificar elementos de um mesmo grupo de TAGs.
                Exp.:
                    p {

                    }
                    `--->> vai modificar todas as TAGs <p>.
### Seletor de Classe
            `--->> usado para modificar apenas elementos com mesma CLASSE, usando um "." antes do nome da classe escolhida.
                Exp.:
                    .classe {

                    }
                    `--->> vai modificar todos elementos com class="classe".
### Seletor de Id
            `--->> usado para modificar apenas elementos com o ID (identificador) informado, usando "#" antes do ID escolhido.
                Exp.:
                    #idEscolhido {

                    }
                    `--->> vai modificar o elemento com id="idEscolhido".
            ATENÇÃO: o ID é algo único, apenas UM elemento pode possuir um id escolhido, diferente da CLASSE que pode ser atribuída à vários elementos.
### Seletor Universal
            `--->> usado no começo do CSS, é usado para aplicar modificação À TUDO na página, exceto ao que for criado modificações especificas logo depois, sendo utilizado apenas o "*" como seletor. Geralmente chamado de RESET DAS CONFIGURAÇÕES DOS NAVEGADORES, onde vai aplicar aquelas modificações ao seu site, independente do navegador que o usuário for usar.
                Exp.:
                    * {

                    }
### Seletor Descendente
            `--->> usado para modificar o elemento informando a localização indicada.
                Exp.:
                    ul li {

                    }
                    `--->> vai aplicar a modificação nos itens da lista.
### Seletor Múltiplo
            `--->> usado para aplicar as modificações indicadas à mais de um grupo de elemento, informando os seletores separados por um espaço.
                Exp.:
                    p h1 {

                    }
                    `--->> vai modificar todas as TAGs <p> e <h1> com as mesmas modificações informadas.

### Pseudo-Elemento
            `--->> permite estilizar uma parte específica de um elemento HTML ou adicionar conteúdo visual sem precisar criar uma nova TAG no HTML. Para isso, usa-se "::" no local desejado. Existem inúmeros tipos, como:
#### ::after
            `--->> adiciona conteúdo depois do conteúdo do elemento.
                    Exp.:
                        h1::after{
                            content: "!"
                        }
                                `--->> vai acrescentar esse ponto de exclamação depois do conteúdo do "h1".
#### ::before
            `--->> adiciona conteúdo antes do conteúdo do elemento.
#### ::first-letter
            `--->> estiliza a primeira letra de um texto.
#### ::first-line
            `--->> estiliza a primeira linha de um texto.
#### ::placeholder
            `--->> estiliza o texto de exemplo de um "input".
#### ::selection
            `--->> estiliza o texto quando o usuário seleciona alguma parte dele.
#### ::-webkit-scrollbar
            `--->> personaliza a aparência da barra de rolagem de um elemento.
##### ::-webkit-scrollbar-track
            `--->> personaliza o fundo por onde a barra desliza.
##### ::-webkit-scrollbar-thumb
            `--->> personaliza a parte que você arrasta.
##### ::-webkit-scrollbar-thumb:hover
            `--->> personaliza a barra quando o mouse passa por cima.
##### ::-webkit-scrollbar-corner
            `--->> personaliza o canto entre as barras horizontal e vertical.


## PROPRIEDADE
        `--->> é o que será mudado, como cor, tamanho...

### color: 
            `--->> especifica a cor da letra
        Exp.:
            color: blue;
    OBS.: outra opção de especificação da cor é:
        o hexadecimal, onde será colocado #, como #a1d3ef, onde:
                    a1 -> sinaliza a quantidade de vermelho
                    d3 -> sinaliza a quantidade de verde
                    ef -> sinaliza a quantidade de azul
        o rgb, como rgb (35, 124, 135), onde:
                    35 -> sinaliza a quantidade de vermelho
                    124 -> sinaliza a quantidade de verde
                    135 -> sinaliza a quantidade de azul
        o rgba, como rgb (35, 124, 135, 0.5), que além do mesmo padrão rgb, o "a" define a opacidade:
                    35 -> sinaliza a quantidade de vermelho
                    124 -> sinaliza a quantidade de verde
                    135 -> sinaliza a quantidade de azul
                    0.5 -> sinaliza a opacidade, indo de 0 a 1, sendo 0 totalmente transparente e 1 totalmente sem opacidade.
     
### DICA: APLICAÇÃO DE ATRIBUIÇÕES E VALORES NOS ARREDORES - quando trabalhar com especificações lembrar que elas seguem os números informados da seguinte maneira:
    Exp.: 
        margin: 20px 10px;

    - 20px; => um valor informado
            `--->> aplica o valor aos quatro lados.
                Exp.:
                    topo (top) = 20px
                    direita (right) = 20px
                    baixo (bottom) = 20px
                    esquerda (left) = 20px

    - 20px 10px; => dois valores informados
            `--->> aplica o primeiro valor para cima e baixo e o segundo valor aos lados.
                Exp.:
                    topo = 20px
                    direita = 10px
                    baixo = 20px
                    esquerda = 10px

    - 20px 10px 5px; => três valores informados
            `--->> aplica o primeiro valor para cimam, o segundo valor aos lados e o terceiro valor para baixo.
                Exp.:
                    topo = 20px
                    direita = 10px
                    baixo = 5px
                    esquerda = 10px

    - 20px 10px 5px 1px; => quatro valores informados
            `--->> aplica o primeiro valor para cimam, o segundo valor ao lado direito, o terceiro valor para baixo e o quarto valor para o lado esquerdo.
                Exp.:
                    topo = 20px
                    direita = 10px
                    baixo = 5px
                    esquerda = 1px

    - auto; => substituir o valor por auto
            `--->> aplica um ajuste automático na tela, de acordo com que a tela for sendo diminuída.
                Exp.:
                    20px auto 5px auto;
                        topo = 20px
                        lados = ajuste automático
                        baixo = 5px         

### DICA: TIPOS DE UNIDADES DE TAMANHOS - quando for especificar o tamanho, pode-se trabalhar com tipos diferentes, como:
#### Unidades ABSOLUTAS
            `--->> representam medidas com um tamanho definido. São unidades que não dependem diretamente de outro elemento do CSS. Porém, isso não significa que todas terão o mesmo tamanho físico em qualquer tela: o navegador pode mapear essas medidas de acordo com o dispositivo.
        - px (pixel)
                `--->> trabalha em pixels, serve para definir fontes, bordas, espaçamentos, larguras e alturas. Muito utilizado em desenvolvimento Web. Utilizar em bordas finas, sombras, pequenos detalhes e tamanhos que você quer controlar diretamente.
                        Exp.:
                            .caixa{
                                width: 300px;
                                padding: 20px;
                            }
        - pt (ponto tipográfico)
                `--->> é uma unidade tradicional da tipografia. Um ponto (pt) corresponde a 1/72 de uma polegada. Utilizar principalmente em documentos e contextos de impressão. Para interfaces de sites, geralmente é mais conveniente usar "rem" ou "px".
                        Exp.:
                            p{
                                font-size: 12pt;
                            }
        - in (polegada)
                `--->> trabalha em polegadas. Uma polegada equivale a 2,54 centímetros. Utilizar em layouts voltados à impressão ou quando a medida física for relevante.
                        Exp.:
                            .folha{
                                width: 8.5in;
                            }
        - cm (centímetros)
                `--->> trabalha em centímetros, principalmente utilizado em impressão e documentos com dimensões físicas definidas.
                        Exp.:
                            .folha{
                                width: 21cm;
                            }
        - mm (milímetro)
                `--->> trabalhado em milímetros. Um milímetro corresponde a 1/10 de um centímetro. Utilizar em impressões e medidas físicas pequenas.
                        Exp.:
                            .margem{
                                margin: 5mm;
                            }
        - pc (pica tipográfica)
                `--->> uma pica equivale à 12 pontos tipográficos (pt). Utilizar em contextos tipográficos especializados. É pouco comum no CSS do dia a dia.
                        Exp.:
                            p{
                                margin-bottom: 1pc;
                            }
    POR PADRÃO, A RELAÇAO ENTRE AS UNIDADES É:
            - 1 in = 96 px
            - 1 in = 72 pt
            - 1 pt = 1,333... px
            - 1 pc = 16 px
#### Unidades RELATIVAS
            `--->> essas são especialmente importantes para criar sites responsivos, ou seja, sites que se adaptam a celulares, tablets e computadores. Leva em conta a medida do contêiner onde está localizado.
        - % (porcentagem)
                `--->> trabalha em porcentagem, representando uma proporção em relação a uma referência definida pelo contexto da propriedade. Utilizar em larguras proporcionais, imagens fluidas e elementos que precisam acompanhar o tamanho do contêiner.
                        Exp.:
                            .pai{
                                width: 400px;
                            }
                            .filho{
                                width: 50%;
                            }   
                                    `--->> nesse exemplo, a largura de ".filho" será de 200px, pois corresponde à 50% da largura do ".pai".
            ATENÇÃO: a referência do % muda conforme a propriedade. Por exemplo, "width: 50%" normalmente considera a largura do contêiner, enquanto "height: 50%" depende de uma altura de referência definida adequadamente.
        - em (relativa ao tamanho da fonte)
                `--->> o "em" depende do tamanho da fonte do elemento ou do contexto de tipografia aplicável à propriedade. Utilizado para espaçamentos e tamanhos que devem acompanhar a tipografia de um componente.
                        Exp.:
                            .pai{
                                font-size: 20px;
                            }
                            .filho{
                                font-size: 1.5em;
                                margin-bottom: 1em;
                            }
                                    `--->> nesse caso, o ".pai" tem fonte de "20px", e a fonte do ".filho" será de "30px" (1.5 x 20px, do ".pai"). A margem inferior do ".filho" será de "30px", pois o "1em" dessa margem considera o tamanho da fonte do próprio ".filho".
            ATENÇÃO: quando você define "font-size" com "em" em elementos aninhados, os valores podem se acumular. Isso pode tornar o tamanho final menos previsível.
        - rem (relativa à fonte raiz)
                `--->> o "rem" é semelhante ao "em", mas utiliza como referência o tamanho da fonte do elemento raiz do documento, normalmente o "<html>". É uma excelente escolha fontes, margens, paddings e dimensões de interfaces. Também facilita ampliar a interface de maneira concistente.
                        Exp.:
                            html{
                                font-size: 16px;
                            }
                            h1{
                                font-size: 2rem;
                            }
                            p{
                                font-size: 1rem;
                            }
                                        `--->> nesse exemplo, o "h1" será "32px" (2 x tamanho da font do html) e "p" será "16px".
            DICA: normalmente, o tamanho inicial da fonte raiz é de "16px", mas ele pode ser alterado pelo CSS ou pelas preferências do navegador.
        - vw (viewport width)
                `--->> representa 1% da largura da área visível da página, chamada viewport. Utilizar com elementos que precisam variar de acordo com a largura da tela.
                        Exp.:
                            .banner{
                                width: 80vw;
                            }
                                    `--->> se a viewport tiver 1000px de largura, o ".banner" terá 800px.
        - vh (viewport height)
                `--->> representa 1% da altura da viewport. Utilizar com seções que ocupam a tela inteira, como páginas de apresentação e telas inicias.
                        Exp.:
                            .secao{
                                height: 100vh;
                            }   
                                    `--->> se a viewport tiver 800px de altura, a ".secao" terá 800px.
    ATENÇÃO: NO CELULAR, a interface do navegador pode alterar a área visível disponível. Por isso, para seções que precisam acompanhar melhor a altura visível em dispositivos móveis, também existem "svh", "lvh" e "dvh".
                - vmin
                        `--->> calculado com base nas dimensões da viewport, 1% da menor dimensão entre largura e altura. Utilizar em elementos que precisam considerar as proporções gerais da tela, independentemente de ela estar na horizontal ou na vertical.
                - vmax
                        `--->> calculado com base nas dimensões da viewport, 1% da maior dimensão entre largura e altura. Utilizar em elementos que precisam considerar as proporções gerais da tela, independentemente de ela estar na horizontal ou na vertical.
                                Exp.:
                                    .quadrado{
                                        width: 50vmin;
                                        height: 50vmin;
                                    }
                - svh e svw
                        `--->> usam a viewport pequena. Muito utilizadas para ajudar a lidar com barras do navegador, principalmente em celulares.
                - lvh e lvw
                        `--->> usam a viewport grande. Muito utilizadas para ajudar a lidar com barras do navegador, principalmente em celulares.
                - dvh e dvw
                        `--->> acompanham a viewport dinâmica, que pode mudar conforme a interface do navegador aparece ou desaparece. Utilizada em layouts que precisam acompanhar a área visível do navegador, especialmente em dispositivos móveis.
                                Exp.:
                                    .hero{
                                        min-height: 100dvh;
                                    }
        - ch
                `--->> relativo à largura do caractere 0 da fonte utilizada, muito útil para limitar a largura de um texto.
                        Exp.:
                            .caixa{
                                max-width: 50ch;
                            }
        - ex
                `--->> relativa à altura-x da fonte, quando disponível. Utilizada em ajustes tipográficos.
        - cap
                `--->> relativa à altura das letras maiúsculas da fonte. Utilizado em alinhamento tipográfico.
        - ic    
                `--->> relativa à largura do caractere ideográfico de referência. Utilizado em textos em idiomas como chinês e japonês.
        - lh    
                `--->> relativa à altura da linha do próprio elemento. Utilizada em espaçamentos relacionados às linhas de texto.
        - rlh
                `--->> relativa à altura da linha do elemento raiz. Utilizado em espaçamentos globais ligados à tipografia.
##### Unidades de CONTÊINER
            `--->> algumas unidades permitem dimensionar elementos em função de um contêiner específico, em vez de considerar a tela inteira. São utilizados em componentes reutilizáveis, cards e layouts em que um elemento precisa se adaptar ao espaço disponível dentro de outro elemento.
                - cqw
                    `--->> 1% da largura do contêiner de referência.
                - cqh
                    `--->> 1% da altura do contêiner de referência.
                - cqi
                    `--->> 1% do tamanho do contêiner no eixo em linha.
                            Exp.:
                                .card-container{
                                    container-type: inline-size;
                                }
                                .card h2{
                                    font-size: 5cqi;
                                }
                                        `--->> nesse exemplo, o tamanho do título pode acompanhar a largura do contêiner da própria card, em vez de acompanhar a largura da tela.
                - cqb
                    `--->> 1% do tamanho do contêiner no eixo em bloco.
                - cqmin
                    `--->> 1% da menor da dimensão relevante do contêiner.
                - cqmax
                    `--->> 1% da maior dimensão relevante do contêiner.

### align-items: (alinhamento dos itens)
            `--->> utilizada no FLEXBOX, controla o alinhamento dos elementos no eixo tranversal do contêiner, ou seja, ele determina como os elementos ficam posicionados no sentindo contrário ao definido pelo "flex-direction".
        - stretch;
                `--->> faz com que os elementos ocupem todo o espaço disponível no eixo transversal, desde que não tenham uma dimensão definida que impeça esse comportamento.
        - flex-start;
                `--->> alinha os itens no início do eixo transversal.
        - flex-end;
                `--->> alinha os itens no final do eixo transversal.
        - center;
                `--->> centraliza os elementos no eixo transversal.
        - baseline;
                `--->> alinha os elementos de acordo com a linha de base do texto (baseline). É útil quando você tem elementos com tamanhos de fontes diferentes e quer que os textos fiquem alinhados.
    OBS.: o "align-items" depende diretamente do "flex-direction" para ser ajustado, por exemplo, se o "flex-direction" for organizado como "row"(horizontalmente, da esquerda para a direita) o "align-items" irá organizar verticalmente, e se for "column"(forma de coluna, de cima para baixo) o "align-items" organizará horizontalmente.

### background:
            `--->> trabalha com o fundo da página.
#### background-color:
            `--->> especificações ligadas à cor de fundo da página.
                    Exp.:
                        background-color: blue;
                                `--->> preenche de azul todo o fundo da página.
#### background-image:
            `--->> atribui uma imagem ao fundo da página.
        - url (" ");
                    `--->> usando "url (" ");" você identifica o endereço de origem sendo ele a pasta que a imagem se localiza ou o endereço url, direto do site que a imagem se encontra.
        - linear-gradient( , );
                    `--->> define um degradê como fundo.
                            Exp.:
                                background-image: linear-gradient(red, blue);
                                            `--->> cria um degradê do vermelho para o azul.
#### background-size:
            `--->> regula o tamanho da imagem de fundo.
        - cover;
                `--->> cobre toda a área, podendo cortar partes da imagem.
        - contain;
                `--->> mostra a imagem inteira, podendo deixar espaços vazios.
        - auto;
                `--->> mantém o tamanho original da imagem.
        - 100% 100%;
                `--->> estica a imagem para preencher toda a área.
#### background-position:
            `--->> define onde fica posicionada a imagem.
        - center;
                `--->> centro.
        - top;
                `--->> cima.
        - bottom;
                `--->> baixo.
        - left;
                `--->> à esquerda.
        - right;
                `--->> à direita.
        - 20px 50px;
                `--->> atribui coordenadas.
#### background-repeat:
            `--->> define se a imagem de fundo se repete.
        - no-repeat;
                `--->> não repete.
        - repeat;
                `--->> repete horizontal e verticalmente.
        - repeat-x;
                `--->> repete apenas na horizontal.
        - repeat-y;
                `--->> repete apenas na vertical.
#### background-attachment:
            `--->> define como a imagem de fundo se comportará em relação à rolagem.
        - fixed;
                `--->> fica fixa em relação a janela de vizualização, nos contextos em que esse comportamento é suportado.
        - scroll;
                `--->> acompanha a rolagem normal do elemento.
        - local;
                `--->> acompanha a rolagem do conteúdo do próprio elemento.
#### background-clip:
            `--->> define até onde o fundo pode ser desenhado, ou seja, os limites do fundo.
        - border-box;
                `--->> inclui a área da borda.
        - padding-box;
                `--->> vai até a borda interna, sem pintar a área da borda.
        - content-box;
                `--->> limita o fundo à área do conteúdo.
#### background-origin:
            `--->> define a área usada como referência para posicionar a imagem.
#### background-blend-mode:
            `--->> controla como as camadas do fundo se misturam.

### border:
            `--->> estiliza a borda ao redor de um elemento HTML, podendo definir espessura, estilo e cor.
                    Exp.:
                        border: 2px solid red;
                                 \     \    \________ cor da borda.
                                  \     \____________ estilo da borda.
                                   \_________________ espessura da borda.
    OBS.: os estilos de borda podem variar:
        - solid;
                `--->> borda contínua.
        - dashed;
                `--->> borda tracejada.
        - dotted;
                `--->> borda pontilhada.
        - double;
                `--->> borda dupla.
        - none;
                `--->> sem borda.
    OBS.: pode-se escolher estilizar apenas um lado da borda de um contêiner.
        - border-top:
                `--->> cima
        - border-bottom:
                `--->> baixo
        - border-left:
                `--->> esquerda
        - border-right:
                `--->> direita
#### border-radius:
            `--->> arrendonda os cantos das bordas.
                    Exp.:
                        border-radius: 15px;
#### border-spacing:
            `--->> define o espaçamento entre as bordas das células de uma tabela.
#### border-collapse:
            `--->> define se o espaçamento entre as bordas de uma tabela ficam juntas ou separadas.
#### border-image:
            `--->> usa uma imagem como borda.
##### border-image-source:
            `--->> define a imagem utilizada na borda.
##### border-image-slice:
            `--->> define como a imagem será dividida.
##### border-image-width:
            `--->> define a largura da borda com imagem.
##### border-image-repeat:
            `--->> define como a imagem será repetida.        

### box-shadow: (sombra)
            `--->> adiciona uma sombra ao redor de de um elemento, como um <div>, um botão, imagem ou caixa. Deve-se informar o valor do deslocamento horizontal da sombra, deslocamento vertical, nível de desfoque, tamanho (expansão) da sombra e por último a cor, respectivamente.
                        Exp.:
                            box-shadow: 5px 5px 10px 2px gray;
                                          \   \   \   \    \____________> cor
                                           \   \   \   \________________> tamanho
                                            \   \   \___________________> blur
                                             \   \______________________> vertical
                                              \_________________________> horizontal
    OBS.: você pode usar o "inset" antes das especificações para sinalizar que quer que a sombra fique para dentro do elemento.
                        Exp.:
                            box-shadow: inset 5px 5px 10px gray;
                            
### box-sizing:
            `--->> define como o navegador calcula altura (HEIGHT) e largura (WIDHT) de um elemento. Ou seja, o tamanho que o elemento vai poder ocupar na página.
        - content-box;
                    `--->> nesse modo (PADRÃO), o "widht" define apenas a largura do conteúdo. O "padding" e a "border" são somados ao tamanho final.
        - border-box;
                    `--->> nesse modo, o "width" já inclui o conteúdo, o "padding" e o "border".

### clear:
            `--->> impede que um elemento fique ao lado de um elemento que possuam "float", forçando o elemento a começar abaixo de elementos flutuantes, em vez de permitir que ele fique ao lado deles. Ela possui quatro valores principais:
        - none;
                `--->> permite que elementos fiquem ao lado de elementos com "float" (padrão).
        - left;
                `--->> impede que o elemento fique ao lado de elementos com "float: left;".
        - right;
                `--->> impede que o elemento fique ao lado de elementos com "float: right;".
        - both;
                `--->> impede que o elemento fique ao lado de elementos com "float:" à esquerda ou à direita.

### display:
            `--->> modifica a configuração de disposição dos itens na caixa em questão. Define como um elemento aparece na página e como ele ocupa espaço em relação aos outros elementos.
        - inline;
                `--->> o elemento ocupa apenas o espaço necessário para o seu conteúdo e fica na mesma linha que os outros elementos, se houver espaço, dispondo os itens em uma única linha, um do lado da outra.
        - block;
                `--->> o elemento ocupa uma linha inteira por padrão, mesmo que seu conteúdo seja pequeno. Dispõe os itens em blocos flutuantes e esse blocos ficam cada um em uma linha diferente.
        - inline-block;
                `--->> combina característica dos dois anteriores, ficando na mesma linha como o "inline" e permite definir altura e largura como o "block". Se esses elementos recebem "inline-block", poderão ficar um do lado do outro e ter dimensões definidas.
        - none;
                `--->> dispõe os itens de forma oculta. O elemento desaparece da página e não ocupa espaço no layout. O elemento continua existindo no HTML, mas não aparece na página.
        - grid;
                `--->> permite organizar os elementos em linhas E colunas, como uma grade ou tabela.
        - flex;
                `--->> permite organizar os elementos filhos de um contêiner com facilidade, geralmente em uma linha OU coluna.
            
### flex-direction:
            `--->> usado em um contêiner de "display: flex;", define a direção em que os elementos serão organizados.
        - row;
                `--->> organiza horizontalmente, da esquerda para a direita.
        - row-reverse;
                `--->> organiza horizontalmente, mas inverte a ordem dos elementos.
        - column;
                `--->> organiza verticalmente, de cima para baixo.
        - column-reverse;
                `--->> organiza verticalmente, mas inverte a ordem dos elementos.

### flex-wrap:
            `--->> propriedade do FLEXBOX, controla se os elementos do contêiner podem ou não quebrar para uma nova linha (ou coluna) quando não existe espaço suficiente no contêiner.
        - nowrap;
                `--->> não permite que os elementos quebrem para outra linha. Todos tentam se manter na mesma linha, mesmo que precisem diminuir ou ultrapassar o espaço disponível (padrão).
        - wrap;
                `--->> permite que os elementos que não couberem na mesma linha passem para a próxima linha, quando necessário.
        - wrap-reverse;
                `--->> permite a quebra de linha, mas inverte a direção das linhas.
                            
### font-family: 
            `--->> estilo de fonte
        Exp.:
            font-family: arial;
    OBS.: existem mais dois jeitos de mudar a fonte.
            - @font-face { }
                    `--->> escolhe uma fonte que você tenha salvo na sua pasta de criação do site, evidenciando o local e o arquivo baixado.
                        Exp.:
                            @font-face {
                                font-family: 'FonteLogo';
                                src: url("pasta/fonte.otf")
                            }
                        OBS.: 'FonteLogo' vai ser o nome que foi estipulado para a fonte carregada, mas que você pode mudar para outro do seu agrado. Esse nome vai ser colocado no "font-family" de onde você quer mudar a fonte.
                            Exp.:
                                .h1 {
                                    font-family: 'FonteLogo', sans-serif;
                                }
            - <link href=" "> (Linkado no head do HTML)
                    `--->> busca uma fonte em um site externo, como o GOOGLE FONTS. Você salva a referência linkando no seu HTML e importando (@import) no CSS. Depois, é só mudar o "font-family" para o nome da fonte.

### font-size: 
            `--->> define o tamanho da fonte.
        Exp.:
            font-size: 30pt;

### font-weight:
            `--->> define a espessura (grossura) da fonte, podendo ser usada valores numéricos ou palavras-chaves:
                        Exp.:
                            font-weight: 700;
                                ou
                            font-weight: bold;
        - thin;
                `--->> equivalente a 100, é uma letra extremamente fina.
        - light;
                `--->> equivalente a 300, é uma letra fina.
        - normal;
                `--->> equivalente a 400.
        - medium;
                `--->> equivalente a 500, é uma letra de média espessura.
        - bold;
                `--->> equivalente a 700, é uma letra em negrito.
        - black;
                `--->> equivalente a 900, é uma letra extremamente grossa.
        - lighter;
                `--->> define um peso relativamente mais leve que o elemento pai, ou seja, mais fino que a grossura especificada para a letra normal, mesmo sem informar um número específico.
        - bolder;
                `--->> define um peso relativamente mais pesado que o elemento pai, ou seja, mais grosso que a grossura especificada para a letra normal, mesmo sem informar um número específico.
    OBS.: nem todas as fontes possuem todas as espessuras, ficando a cargo do navegador escolher um peso disponível ou sintetizar uma aparência mais próxima.

### float: 
            `--->> posiciona um elemento à esquera ou à direita dentro do seu contêiner, permitindo que outros elementos, principalmente textos, ocupem o espaço ao redor dele. Muito utilizado para fazer textos contornarem imagens. Muito utilizado em "display: block;".
                    Exp.:
                            - Agenda
                            - Fotos
                            - Vídeos
                        float: left;
                            - Agenda - Fotos - Vídeos
                                        `--->> aplicar o "float:" no exemplo a cima fez eles flutuarem um ao lado do outro, ao invés de um em cima do outro.
        - left;
                `--->> posiciona os elementos à esquerda.
        - right;
                `--->> posiciona os elementos à direita.
        - none;
                `--->> remove o efeito de flutuação (valor padrão).
        - inherit;
                `--->> herda o valor do elemento pai. 
            
### gap: (espaçamento entre itens)
            `--->> aplica espaçamentro entre os elementos de um contêiner, criando uma distância entre todos eles ao mesmo tempo.
    OBS.: você também pode aplicar valores diferentes para linhas e colunas, informando dois valores, ou específicar com uma propriedade isolada.
                Exp.:
                    gap: 10px 20px;
                                `--->> onde o 10px será o espaçamento entre as linhas e o 20px o espaçamento entre as colunas.
                        ou
                    row-gap: 10px;
                    column-gap: 20px;
#### row-gap:
            `--->> define, especificamente, o espaçamento entre as linhas.
#### column-gap:
            `--->> define, especificamente, o espaçamento entre as colunas.

### height: (altura)
            `--->> define a altura do elemento.
                    Exp.:
                        height: 100px;

### justify-content:
            `--->> usada para distribuir e posicionar elementos dentro de um contêiner ao longo do eixo principal. Muito usada no "display: flex;" e "display: grid;".
        - flex-start;
                `--->> os elementos ficam agrupados no início de eixo principal.
        - center;
                `--->> os elementos ficam agrupados no centro do eixo principal.
        - flex-end;
                `--->> os elementos ficam agrupados no final do eixo principal.
        - space-between;
                `--->> o primeiro elemento fica no início, o último no final, e o restante é distribuído entre eles.
        - space-around;
                `--->> cada elemento recebe espaços ao seu redor. Os espaços nas extremidades ficam menores que os espaços entre os elementos.
        - space-evenly;
                `--->> os espaços entre os elementos e nas duas extremidades são iguais.

### line-height: (epsçamento entre linhas do texto)
            `--->> controla a altura da linha do texto, ou seja, o espaçamento vertical entre uma linha e outra.
                        Exp.:
                            p{
                                line-height: 1.5;
                            }
                                            \_______________> isso faz com que a linha seja 1,5 vez o   tamanho da fonte, que geralmente é a melhor escolha para textos comuns, pois facilita a leitura.
    OBS.: as principais escolhas de valores que você também pode usar são:
        - px (pixel)
                Exp.:
                    line-height: 20px;
        - números de vezes em relação ao tamanho da fonte
                Exp.:
                    line-height: 1.3;
        - % (porcentagem)
                Exp.:
                    line-height: 150%;
        - normal (padrão)
                Exp.:
                    line-height: normal;

### list-style: (personalização de listas)
            `--->> serve para trabalhar os marcadores de um lista, ordenada ou não ordenada. Permite controlar o tipo de marcador, sua posição e até utilizar uma imagem como marcador.
                    Exp.:
                        list-style: none;
                                    `--->> faz os marcadores desaparecer, ficando apenas os nomes da lista.
        OBS.: você pode escrever tudo de uma vezz, ou optar por especificar de um por um.
                    Exp.:
                        ul{
                            list-style: disc inside none;
                        }
                    ou
                        ul{
                            list-style-type: disc;
                            list-style-position: inside;
                            list-style-image: none;
                        }
#### liste-style-type:
            `--->> modifica o tipo de desenho dos marcadores.
        - disc;
                `--->> bola pequena preenchida.
        - circle;
                `--->> bola maior oca.
        - square;
                `--->> quadrado pequeno preenchido.
        - none;
                `--->> sem marcadores, ou seja, desaparece com qualquer marcador existente.
        - decimal;
                `--->> numeração.
#### list-style-position:
            `--->> controla onde o marcador aparece.
        - inside;
                `--->> o marcador fica dentro do bloco de conteúdo.
        - outside;
                `--->> o marcador fica fora do bloco de conteúdo (valor padrão).
#### list-style-image:
            `--->> permite substituir os marcadores padrões de uma lista por uma imagem personalizada.
                    Exp.:
                        list-style-image: url("icone.png");
        OBS.: o "list-style-image:" não permite controlar diretamente o tamanho da imagem, então, se você quiser personalizar o tamanho, alinhamento e espaçamento do ícone, uma alternativa é usar "li::before{ }" no lugar.

### margin: (espaçamento externo ao redor)
            `--->> cria espaço EXTERNO ao redor de um elemento, afastando-o de outros elementos.
        Exp.:
            margin: 20px;
    - margin-top:
                `--->> trabalha apenas com a margem de cima do elemento.
    - margin-right:
                `--->> trabalha apenas com a margem da direita do elemento.
    - margin-bottom:
                `--->> trabalha apenas com a margem de baixo do elemento.
    - margin-left:
                `--->> trabalha apenas com a margem da esquerda do elemento.

### object-fit: (ajuste de tamanho de imagem dentro do contêiner)
            `--->> controla como uma imagem ou vídeo se ajusta dentro das dimensões de um elemento, ou seja, determina como o conteúdo vai ocupar os espaço disponível sem necessariamente alterar as dimensões do próprio elemento. Muito utilizada em imagens de produtos, fotos de perfil, banners, galerias e vídeos.
        - fill;
                `--->> faz a imagem ocupar todo o espaço disponível, mesmo que precise distorcer suas proporções, como deixando cortada apenas o referente ao espaço disponível.
        - contain;
                `--->> mantém a proporção original da imagem e faz com que ela caiba completamente dentro do espaço disponível, podendo deixar espaços vazios nas laterais ou na parte superior e inferior.
        - cover;
                `--->> mantém a proporção original, preenchendo todo o espaço disponível. Se necessário, a imagem será cortada nas partes que ultapassem o contêiner.
        - none;
                `--->> não redimenciona a imagem para caber no contêiner, mantendo seu tamanho intríseco e pode ultrapassar os limites do espaço disponível, sendo cortada pelo contêiner caso haja "overflow: hidden;".
        - scale-down;
                `--->> compara o comportamento entre "none;" e "contain;" e escolhe o que resultar na menor dimensão final. Ou seja, se a imagem já couber no espaço não precisa aumentá-la, se for maior que o espaço ela será reduzida para caber completamente. A imagem é reduzida quando necessário, mas não ampliada além do tamanho original.

### object-position: (posição da imagem dentro do local de exibição) 
            `--->> define qual parte da imagem ou vídeo será exibida dentro do espaço do elemento disponível para visualização, controlando o posicionamento da imagem dentro desse espaço. Geralmente usada junto com "object-fit: cover;" ou "object-fit: contain;".
        - center;
                `--->> prioriza que a parte do centro da imagem seja exibida, centralizando a imagem (padrão).
        - top;
                `--->> prioriza que a parte superior da imagem seja exibida.
        - bottom;
                `--->> prioriza que a parte inferior da imagem seja exibida.
    OBS.: você também pode personalizar essa exibição informando a porcentagem horizontal e vertical, respectivamente, que quer que a imagem exiba.
                    Exp.:
                        object-position: 50% 30%;
                                    `--->> onde 50% será horizontalmente e 30% verticalmente.

### opacity: (transparência)
            `--->> controla a opacidade do elemento, ou seja, o quanto ele é transparente ou não. É utilizados valores entre "0;" para totalmente transparente e "1;" para totalmente visível.
                        Exp.:
                            opacity: 0.8;
                                        \____> indica que será 80% visível.

### overflow:
            `--->> controla o que acontece quando o conteúdo de um elemento é maior que o espaço disponível dentro dele.
        - visible;
                `--->> o conteúdo que ultrapassa os limites da caixa continua aparecendo.
        - hidden;
                `--->> esconde tudo que ultrapassar os limites da caixa.
        - scroll;
                `--->> adiciona barras de rolagem, mesmo quando não são necessárias.
        - auto;
                `--->> adiciona barras de rolagem, mas apenas quando são necessárias.
#### overflow-x:
            `--->> controla o conteúdo que ultrapassa horizontalmente.
#### overflow-y:
            `--->> controla o conteúdo que ultrapassa verticalmente.

### padding:
        `--->>> define o espaçamento de dentro da caixa, afastando o conteúdo de dentro e as bordas da caixa.
                Exp.: 
                    padding: 20px;    
    OBS.: padding também pode ser personalizado individualmente a partir da escolha e especificação do local, como "-top", "-bottom", "-left" e "-right".
                Exp.:
                    padding-top: 20px;
                                `--->> aplica espaçamento na parte de cima.
    OBS.: o padding também pode aplicar diferentes distanciamentos para cada lado.
                Exp.:
                    padding: padding: 10px 20px 30px 40px;
                                `--->> Superior, direita, inferior e esquerda, nessa ordem.

### position:
            `--->> define como um elemento vai ser posicionado na página, podendo ficar na posição normal do documento, se pode ser deslocado ou se fica fixo em algum lugar da tela.
        - absolute;
                `--->> posiciona-se em relação a uma referência, permitindo posicionar o elemento usando referências como "top:", "bottom:", "left:" e "right:", logo depois do "position:", e informando os valores que deverá ser assumido. Normalmente ele se posiciona em relação ao ancestral mais próximo que tenha "position", diferente de "static". Esse sai do fluxo normal da página, ou seja, não reserva seu espaço original. O elemento pode ficar sobre outros elementos e ser posicionado dentro de um contêiner de referência.
                        Exp.:
                            .div{
                                position: absolute;
                                top: 0;
                                right: 0;
                            }
        - relative;
                `--->> desloca-se a partir da posição original, movendo o elemento em relação a sua posição inicial. O espaço original dele continua reservado na página.
                        Exp.:
                            .div{
                                position: relative;
                                top: 20px;
                                left: 10px;
                            }
                                    `--->> nesse exemplo, ele se desloca 20 pixel para baixo e 10 para a direita.
        - static; 
                `--->> POSIÇÃO PADRÃO, onde o elemento segue o fluxo normal da página. As propriedades "top", "left", "bottom" e "right" não funcionam nele.
                        Exp.:
                            .div{
                                position: static;
                            }
        - fixed;
                `--->> posição fixa na tela. Ele continua no mesmo lugar da tela enquanto você rola a página. Mais usado em botões flutuantes e barras fixas.
                        Exp.:
                            .div{
                                position: fixed;
                                bottom: 0;
                                left: 0;
                            }
        - sticky;
                `--->> posição aderente, aderindo à um limite durante a rolagem, onde o elemento se comporta normalmente até atingir o limite definido. Depois, fica preso nessa posição durante a rolagem, dentro dos limites do seu contêiner. Bastante usado em cabeçalhos de tabelas e menus.
                        Exp.:
                            h2{
                                position: sticky;
                                top: 0;
                            }
    OBS.: as propriedades "top", "left", "right" e "bottom" indicam a distância ou o deslocamento em relação à referência de posicionamento. Quando você coloca uma propriedade dessa, sigfica que quer que se desloque em relação à ela, ou seja:
            - "top" (cima)
                    `--->> sinaliza que será deslocada em relação à parte de cima, INDO PARA BAIXO.
            - "bottom" (baixo)
                    `--->> sinaliza que será deslocada em relação à parte de baixo, INDO PARA CIMA.
            - "left" (esquerda)
                    `--->> sinaliza que será deslocada em relação à parte da esquerda, INDO PARA DIREITA.
            - "right" (direita)
                    `--->> sinaliza que será deslocada em relação à parte da direita, INDO PARA ESQUERDA.

### text-align:
            `--->> faz o alinhamento horizontal do texto em relação à caixa.
            - center;
                    `--->> alinha o texto ao centro.
            - left;
                    `--->> alinha o texto à esquerda.
            - right;
                    `--->> alinha o texto à direita.
            - justify;
                    `--->> justifica o texto, alinhando as duas margens.

### text-indent:
            `--->> usado para definir um recuo na primeira linha de um texto, ou seja, criar aquele espaço na primeira linha de um parágrafo, como nos livros.

### text-shadow: (sombra para texto)
            `--->> adiciona uma sobra ao texto, criando efeito de profundidade, destaque ou brilho. Você pode informar paramentros diferente para o deslocamento horizontal para a direita, para o deslocamento vertical para baixo, grau de desfoque e cor da sombra, respectivamente.
                        Exp.:
                            text-shadow: 2px 3px 5px black;
                                          \   \    \     \______> cor da sombra
                                           \   \    \___________> desfoque
                                            \   \_______________> vertical
                                             \__________________> horizontal
    OBS.: você pode adicionar mais de uma sombra no mesmo elemento, basta separá-las por vígurla (",").
                Exp.:
                    text-shadow:
                        2px 2px 3px black,
                        0 0 10px blue;   \______> sobra forte preta
                                    \___________> brilho leve azul

### width: (largura)
            `--->> define a largura de um elemento, ou a largura que ele irá ocupar.
                    Exp.: 
                        width: 100px;




--------------------------------------------------------------------------------------------------------

### vertical-align:
            `--->> faz o alinhamento vertical do texto.
                    - top;
                           `--->> alinha o texto mais para cima.
                    - middle;
                            `--->> alinha o texto ao meio.
                    - bottom;
                            `---> alinha o texto mais para baixo.

### text-decoration:
            `--->> aplica modificações no texto, como:
                    - underline;
                            `--->> sublinhado
                    - overline;
                            `--->> linha em cima da palavra
                    - line-through;
                            `--->> linha riscando no meio da palavra
                    - none;
                            `--->> palavra sem decoração nenhuma.

### text-transform:
            `--->> transforma o texto do local indicado.
                    - uppercase;
                            `--->> transforma todo o texto em LETRAS MAIÚSCULAS.

### transition:
            `--->> trabalha com a transição de efeitos.
                Exp.:
                    transition: background-color 1s;
                            `--->> sinaliza que quando houver uma mudança na cor do fundo, essa transição levará 1 segundo para acontecer.

-webkit-transform: scale();

# *JAVASCRIPT*

## alert();
        `--->>> exibe na barra de navegação do navegador uma mensagem, como um alerta.
                Exp.:
                    alert("Olá Mundo!");

## document
        `--->>> como é feita a interação entre JAVASCRIPT e HTML. Para o JS, o html é conhecido como "document", então quando ele quer dizer algo do tipo "vá até o html e faça..." será utilizado "document." para indicar isso.
### document.write();
        `--->>> esse método dá um comando para escrever algo diretamente na página html, no corpo do navegador.
                Exp.:
                    document.write("Olá Mundo!");
### document.getElementById();
        `--->>> esse método dá um comando para buscar um elemento pelo seu Id.
                Exp.:
                    document.getElementById("luz")
    OBS.: após buscar o elemento, você pode trabalhar com alterações nele.
#### document.getElementById().src=" "
        `--->>> faz alterações no src do elemento, como trocar a imagem dando a ela um novo endereço de imagem, que será especificado entre " ".
                Exp.:
                    document.getElementById("luz").src="imagem/foto2.jpg";

## FUNÇÕES PRÉ-DEFINIDAS
### Date()
        `--->>> trabalha com a data atual.
                Exp.
                    document.write(Date());
                            `--->>> mostraria no html a data atual.

# *TYPESCRIPT*

# *JAVA*

## System.out
        `--->>> comando de saída, que indica o que vai ser mostrado na tela.
### System.out.print()
        `--->>> comando de saída. Diz que será informado algo e colocado na tela.
### System.out.println()
        `--->>> comando de saída com quebra de linha. Além de informar algo na tela, ele pula uma linha.
OBS.: a diferença entre PRINT e PRINTLN pode ser diferenciada com um \n.
    Exp.:
        System.out.println("Essa frase vai na primeira linha \n" + "e essa vai ficar na segunda linha.");
### System.out.printf
        `--->> comando de saída que permite intercalar argumentos através do %s. Consegue informar texto e variáveis juntas, cocatenando os resultados que aplicar %s, apenas informando as variáveis (argumentos) em respectivas posições que serão apresentadas, no final do informe.
            Exp.:
                System.out.printf("%s, %s anos é uma idade muito boa!", nome, idade);
        OBS.: assim como o PRINT simples, o PRINTF não quebra linha. Então, caso vá usá-lo e deseje pular uma linha, aplicar o \n no final.
            Exp.:
                System.out.printf("%s, %s anos é uma idade muito boa!\n", nome, idade);

## OffsetDateTime
        `--->>> classe que trabalha com tempo, utilizando os dados reais e sendo atualizado automaticamente, por conta própria.
### OffserDateTime.now()
        `--->>> sinaliza que será trabalhado com os dados reais de AGORA.
#### OffsetDateTime.now().getYear()
        `--->>> sinaliza que será pego o ANO ATUAL para ser trabalhado com ele.

## IgnoreCase();
        `--->>> sinaliza que deve ser ignorado a diferença entre maiúscula e minúscula.
            Exp.:
                scanner.next().equalsIgnoreCase("sim");
                        `--->>> ou seja, mesmo que o usuário informe "SIM", com letra maiúscula, o código reconhecerá como igual.

## .toUpperCase();
        `--->>> transforma todas as letras para maiúcula.

## .trim();
        `--->>> remove os espaços do começo e do final, do conteúdo informado pelo usuário.

## .isEmpty()
        `--->>> sinaliza que algo irá acontecer se o local estiver vazio.

# *C*

## BIBLIOTECAS
### #include <stdio.h> (Standard Input/Output)
        `--->>> inclusão de biblioteca. Inclui a biblioteca padrão de ENTRADA e SAÍDA, necessária para usar a função "printf" e "scanf".
#### printf();
        `--->>> saída de dados. Imprime uma mensagem na tela.
##### \n
        `--->>> adiciona uma nova linha no final de uma mensagem.
            Exp.:
                printf("Olá mundo!\n);
                        `--->>> vai escrever "Olá mundo!" e pular para a linha de baixo.
#### scanf();
        `--->>> entrada de dados Usado para capturar o valor informado.
#### sprintf()
        `--->>> função para ler valores e armazená-la em uma string (cadeia de caracteres) quando ela irá armazenar mais que um tipo de atribuição. Em C, o "scanf()" serve para todos os tipos de recebimento de dados, incluindo string. Porém, caso precise atribuir o valor de alguma variável + alguma cadeia de caractere, pode-se usar "sprintf()", colocando o nome da string onde será feita a atribuição + o informe da variável que será associada.
            Exp.:
                Se quer que seja atribuída à string a letra "B" + o valor de uma variável:
                    \______ sprintf(cadeira, "B%d", variavelNumeroCadeira);
                                    `--->>> supondo que cadeira tem o valor 5
                                                \________ valor será = "B5".

### #include <stdlib.h>
        `--->>> biblioteca de utilidades gerais, como "malloc()", "free()", "rand()"...
#### rand()
        `--->>> inclui a função de randonização, que é a geração de número aleatório.

### #include <string.h>
        `--->>> biblioteca que trabalha com textos, como "strlen()", "strcpy()"...
#### strcpy()
        `--->>> função usada para substituir o valor de uma string. Em C, os valores atribuídos de uma string (cadeia de caracteres), não podem ser trocados apenas por "=", para isso pode ser usado "strcpy()".
#### strcmp()
        `--->>> função usada para comparar valores de uma string. Em C, os valores atribuídos de uma string, não podem ser comparados apenas com "==", pra isso pode ser usado "strcmp()".

### #include <math.h>
        `--->>> biblioteca que trabalha com matemática, como "sqrt()", "pow()"...

### #include <time.h>
        `--->>> biblioteca que trabalha com data e hora, como "time()"...

### #include <ctype.h>
        `--->>> biblioteca que manipula caracteres, como "toupper()", "isdigit()"...
#### toupper()
        `--->>> função que converte o conteúdo para letra maiúscula.
                    OBS.: também pode ser adicionado "(unsigned char)" que evita problemas com valores negativos ao passar os caracteres para "toupper()".
                        Exp.: 
                            toupper((unsigned char) string[])
                    ATENÇÃO: o "toupper" não consegue converter as letras acentuadas ou cedilhas, como "á", "ç"...

## int main(){}
        `--->>> abertura da função principal e inicialização do programa. Todo programa em C ocorre dentro de uma classe MAIN.

## return 0;
        `--->>> finalização do programa. Informa que o programa terminou com sucesso.

## VARIÁVEIS
    tipo NOME = valor;

### TIPO DE VARIÁVEL
    - int (Números Inteiros)
        Exp.:
            int idade = 25;
    - float (Números Decimais)
        Exp.:
            float altura = 1.75;
    - double (Números Decimais - Mais Casas Decimais)
        Exp.:
            double peso = 90.3;
    - char (Letra/Caracteres)
        Exp.:
            char letra = 'A';
        OBS.: sempre colocar o valor entre ASPAS SIMPLES (' ')
    - char [] (Nome/String/Array)
        Exp.:
            char nome[20] = "Pedro";
        OBS.: Sempre expecificar a quantidade de caracteres que terá na string ([20]) e no valor colocar entre ASPAS DUPLAS (" ")

## ENTRADA E SAÍDA DE DADOS

### OUTRAS FUNÇÕES DE ENTRADA (Para Interação Com Usuários)
#### putc
#### puts
#### fputs
#### putchar

### OUTRAS FUNÇÕES DE ESCRITA (Para Manipulação de Arquivos)
#### fprintf
#### fputs

### OUTRAS FUNÇÕES DE ENTRADA (Para Interação Com Usuários)
#### gets
#### fgets
#### getc
#### getch

### OUTRAS FUNÇÕES DE LEITURA (Para Manipulação de Arquivos)
#### fscanf
#### fgets


# *BANCO DE DADOS*

# *GIT*

## clear (Ctrl + L)
    Comando dado no terminal para limpar a tela.

## apertar tecla da seta para cima
    Copia o comando dado acima.

## CONFIGURAÇÕES INICIAIS
Abrir o Git Bash apertando com o botão direito em alguma pasta.

### git config --list
    Comando dado no Git Bash que mostra todas as configurações da ferramenta.

### git config --global
    Comando dado no Git Bash que configura o servidor geral.
#### git config --global user.name "Pedro Guilherme Martins"
    Comando para cadastrar o nome do usuário geral, que será atribuído à TODOS os commits feitos, onde será nomeado com o nome que for cadastrado entre " ".
#### git config --global user.email pedroguilherme_ms@yahoo.com.br
    Comando para cadastrar o e-mail do usuário geral, que será atribuídos à TODOS os commits feitos, onde será informado após o comando 'USER.EMAIL'. 
      
### git config user.name
    Comando que mostra o nome de usuário cadastrado.

### git config user.email
    Comando que mostra o e-mail de usuário cadastrado.

### git config init.defaultBranch
    Comando que mostra a Branch padrão.
#### git config init.defaultBranch main
    Comando que muda o nome da Branch padrão, onde o novo nome será o informado após o comando 'defaultBranch'.
#### git config --global init.defaultBranch main
    Comando que muda o nome da Branch padrão a nível geral.

## git init
    Cria um novo repositório local.
ATENÇÃO: Se não especificar a pasta antes de criar um repositório, pode criar um repositório na USER do PC que irá classificar como "conteúdo do repositório" TUDO o que estiver no computador.
### rm -rf .git
    Caso você tenha criado um repositório na pasta errada, você pode estar usando esse comando para apagar o repositório.

## git clone
    Comando dado no terminal para COPIAR um repositório do GitHub. Para clonar o repositório, você deve ir no GitHub, escolher o repositório e copiar o URL e colar no final do comando.
        Exp.: 
            git clone URL-escolhido
    OBS.: Caso o repositório seja um repositório público: PRONTO! CLONE FEITO. Mas, caso o repositório seja privado, precisa:
        - se for seu:
            > informar seu usuário
            > ir em 'Configurações' (Settings), depois no final da página no menu lateral em 'Configurações do Desenvolvedor' (Developer Settings), 'Tokens de Acesso Pessoal' (Personal Access Tokens) também no menu lateral, depois em 'Fichas (clássicas)' (Tokens (classic)), depois 'Gerar Novo Token' (Generete New Token), onde você escolherá 'Gerar Novo Token (clássico)' (Generate New Token (Classic)), que após utilizar sua senha pra validar, será gerado um token que servirá como senha de autorização para copiar o repositório privado.
        - se for de outra pessoa:
            > essa pessoa precisa ir no repositório dela e lhe cadastrar como 'Colaborador'.
            > seguir o processo de informar usuário do repositório e gerar o token.
    ATENÇÃO: Uma vez clonado o repositório, não precisa mais ser clonado na mesma máquina. Caso você volte a trabalhar com aquele repositório, basta utilizar o 'git pull' para puxar as atualizações que não tem na sua máquina. CASO SEJA CLONADO MAIS DE UMA VEZ O MESMO REPOSITÓRIO, A PASTA SERÁ DUPLICADA.
OBS.: outra forma de autenticação é atravéz da chave SSH, que cria uma "chave" e uma "fechadura" oficial, onde a fechadura será o GitHub e a chave será "deixada" no seu computador, logo, toda vez que precisar fazer um clone daquele GitHub (fechadura) por aquele computador (chave) já estará permitido. Para criar essa chave, você deve:
    1: acessar o 'Configurações' (Settings) do GitHub;
    2: procurar no menu lateral a parte de 'Acesso' (Access);
    3: em 'Acesso', selecionar 'Chaves SSh e GPG';
DICA: você pode conferir se no seu computador já possui chaves SSH, indo em Chave SSH, e procurando por 'generating SSH keys' (conectar-se ao GitHub usando chaves SSH) abaixo do nome, selecionando, e procurando por 'Verificar se há chaves SSH'. Após seguir todo o procedimento nna documentação, caso não tenha nenhuma chave cadastrada, você pode gerar uma nova.
    4: em 'Gerando uma nova chave SSH', ainda no 'Conectar-se ao GitHub usando chaves SSH' e seguindo toda a documentação, você cria e utiliza a chave.
    5: após todo o processo de geração e cadastro da chave SSH, quando for clonar o repositório, não copiar mais por HTTP, e sim pela aba de SSH.
DICA: caso você queira mudar o nome do repositório que está clonando, é só, após o comando, informar o novo nome que gostaria de dar.
    Exp.:   
        git clone http://github.com/pedrogmsdev/hello-world.git novo-nome

## DIRECIONANDO PARA A PASTA DESEJADA
    Caso o terminal não esteja na pasta que você quer trabalhar, você pode:
        - ir na pasta que deseja trabalhar, selecionar a pasta que deseja trabalhar ou criar o novo repositório, ou criar a nova pasta, e dentro dela clicar com o botão direito e escolher "Abrir Git Bash Aqui".
        - ou...
### cd ~
    Usar o comando CD, direcionando para a pasta que você deseja trabalhar.
        Exp.:
            cd ~/Desktop/DEV/PROJETOS/meu-projeto

## git log
    Comando dado no Terminal (log = registro) que mostra todos os commits registrados no repositório.
### git log --stat
    Comando dado no Terminal que, além de mostrar todos os commits registrados no repositório, também mostra o que foi feito nele.
### git log --oneline
    Comando dado no Terminal que mostra todos os commits registrados no repositório, mas de uma forma mais simplificada, monstrando quase que apenas o identificador do commit e o nome do commit.
### git reflog
    Mostra um relatório mais detalhados dos commits do repositório, mostrando os feitos, os apagados...

## git status
    Comando dado no Terminal que vai mostrar a comparação de tudo o que tinha antes, no status inicial, e o depois das modificações feitas no momento atual.

__ESTÁGIOS DOS STATUS__
    - Modified (modificado):
        Quando um arquivo que já faz parte do repositório apresentou uma modificação, ainda não salva.
    - Staged (está em área de preparo):
        Quando você quer escolher e sinalizar um arquivo específico dentre os modificados para que apenas ele seja salvo posteriormente.
            [Exp.:
            [   Quando você dá continuidade em um projeto ou está debugando, e faz muitas modificações no respositário todo, mas ao final percebeu que o problema era apenas em um arquivo específico, você usa o staged para sinalizar que apenas as alterações feitas naquele arquivo que deverão ser salvas, sem mexer no outro. Você adiciona esse arquivo ao STAGED com o comando GIT ADD. Apenas os arquivos que estão no STAGED serão salvos no commit.
    - Commit (salvamento):
        Quando tiverem sido feitas todas as alterações desejadas e quiser salvar o progresso.
    - Untracked (sem modificações):
        Quando os arquivos do repositório não tiverem nenhuma alteração, nem sinalização de reserva para staged.

## .gitignore
    Arquivo criado dentro da raiz do projeto, ou seja, na pasta inicial do projeto, onde serão colocados todos os arquivos que não haverá necessidade de serem salvos. Exemplos muito comuns são os arquivos criados pelo NODE.js e Next.js, ao quais podem ser baixados toda vez atravez do comando "npm install" ou até "npm ci".

## git add
    Comando dado no Terminal que vai fazer o arquivo informado subir para o status "Staged", sinalizando que aquele arquivo deverá ser salvo. Para sinalizar o arquivo desejado você coloca o nome dele após o comando, antes de confirmar,
            [Exp:
            [   git add .gitignore
            [       Ao dar o ENTER confirmando o comando, o arquivo .gitignore subirá para o status de  "Changes to be committed", que é o mesmo status Staged, esperando para ser salvo.

OBS.: você pode adicionar mais de um arquivo no mesmo comando, é só dar espaço e informar o segundo nome do próximo arquivo.
    [Exp.:
    [   git add package-lock.json package.json

## git commit
    Comando dado no Terminal que irá salvar as alterações feitas, NO REPOSITÓRIO LOCAL. Ao confirmar esse comando, abrirá uma tela no "Vim" (editor de texto natural do computador) para que você possar nomear esse commit, de preferência com informações do que foi feito nessa modificação, que ficará salvo e quando chamado o comando de status, aparecerá na listagem.

## git commit -m
    Comando dado no Terminal que irá salvar as alterações feitas, NO REPOSITÓRIO LOCAL, mas sem abrir a janela Vim para nomear o commit. Antes de confirmar o comando, você só precisa informar o nome do commit entre " " ou ' ' e confirmar.
        [Exp.:
        [   git commit -m "adicionar arquivo .nvmrc"

## git diff
    Comando dado no Terminal que pede para ser identificado a diferença (diff = diferença) entre o ponto inicial (último salvamento) e o ponto atual (depois das novas alterações), onde será sinalizado o arquivo que foi modificado e o conteúdo que foi alterado nele.

## git commit --amend
    Comando dado no Terminal que sinaliza que o conteúdo que estiver no status Staged será emendado (amend = emendar), ou melhor, adicionado, ao repositório criado antes deste. Esse comando é utilizado caso o usuário não queira criar um novo commit com a nova alteração, apenas ACRESCENTAR ao que já fez. Porém, ao fazer esse comando a nova modificação e o commit anterior se juntarão em um novo commit, ficando com o mesmo nome do commit anterior mas criando um novo identificador, sinalizando que o commit anterior não existe mais.

ATENÇÃO: usar esse comando com cuidado, de preferência apenas quando o conteúdo for uma alteração de acrescentar.

OBS.: 'origin/main' é como é chamado o início do projeto, que começa ao criar o repositório no GitHub. Ao fazer um PULL, esse repositório é salvo no seu computador como 'local/main', possibilitando que você trabalhe e modifique esse repositório como quiser. As configurações feitas nesse repositório local não contabilizará no repositório de origem, podendo ser descartado ou perdido caso não seja salvo. Ao consutar o status do seu repositório, seus commits locais salvos estarão com a mensagem "YOUR BRANCH IS AHEAD OF 'ORIGIN/MAIN' BY x COMMIT", que quer dizer que sua ramificação (branch = ramificação), ou seja, as mudanças que você fez na versão salva no repositório local, está diferente do arquivo original por x commits de diferença. Caso tenha interesse de salvar as alterações, até para utilizá-las fora do repositório local.

## git push
    Comando dado no Terminal que envia o conteúdo commitado e guardado (subindo) no repositório local para a nuvem (Repositório GitHub).

OBS.: o processo correto de salvamento e subida para a nuvem é seguir a ordem
        - git add (sobe o arquivo modificado para o status Staged e sinaliza que deverá ser salvo)
        - git commit (salva os arquivos que estão em Staged)
        - git push (sobe os commits feitos para a nuvem)

OBS.: um COMMIT é imutável. Quando você usa o AMEND em um commit, você NÃO está MODIFICANDO aquele commit, você está pegando ele e a alteração que você fez e JUNTANDO EM UM NOVO COMMIT ÚNICO, ao invés de criar um novo commit para a alteração e ficar com 2 commits.
    [Exp.:
    [   Situação inicial:
    [       - commit 1abc02
    [       - alteração desejada
    [           comando git commit
    [   Situação final:
    [       - commit 1abc02
    [       - commit 7oiu98
    [porém, se usar o "git commit --amend":
    [   Situação inicial:
    [       - commit 1abc02
    [       - alteração desejada
    [           comando git commit --amend
    [   Situação final:
    [       - commit 5ghj43
ATENÇÃO: É indicado que esse procedimento seja feito enquanto o commit ainda estiver apenas no repositório local, pois, se o commit que você deseja usar o "amend" já tiver sido subido para a nuvem, o "git push" não permitirá, pois, como UM COMMIT É IMUTÁVEL, aquele commit que está salvo no repositório GitHub não poderá mais ser mutável.

## git push -f OU git push --force
    Comando dado no Terminal para FORÇAR o push enviar o que tiver no seu repositório local, mesmo que o local esteja diferente do de origem, como na situação acima, obrigando ele a sobrepor a condição de origem.

ATENÇÃO: como o "push --force" obriga o GitHub à sobrepujar o repositório da nuvem pelo conteúdo do repositório local, caso o repositório nuvem tiver conteúdos que o local não tenha, esses conteúdos serão apagados permanentemente. Então, caso você esteja trabalhando em um projeto grande ou em conjunto com outras pessoas no mesmo repositório, você pode acabar apagando permanentemente todo o trabalho já feito.

## git pull
    Comando dado no Terminal para "puxar" as atualizações feitas no repositório origin que não está no seu reposiório local.

## git restore
    Caso você tenha feito alguma alteração não desejada, ou desista da que fez, você pode usar esse comando para restaurar para o último salvamento feito.
ATENÇÃO: tenha cuidado ao usar esse comando, pois ele ignora TODA mudança que você fez, ou seja, caso você quisesse aproveitar algo da modificação, não será possível.

## git reset
    Comando dado no Terminal que descarta o último commit feito.
    DICA: você pode informar quantos commits deseja descartar utilizando, após o comando, o  HEAD~ e informando quantos dos ultimos commits deseja descartar.
        Exp.:
            git reset HEAD~1 => remove o último commit
            git reset HEAD~2 => remove os dois últimos commits
    ou, você pode informar o hash ("chave" indicadora do commit).
ATENÇÃO: caso a chave do commit for a de 10 commits atrás, os 10 últimos commits serão removidos, então, CUIDADO.
### git reset --soft
    Remove os commits indicados, mantendo os arquivos em STAGING, prontos para um novo commit. O commit informado some, mas todas as mudanças ficam em STAGING, esperando serem commitadas.
### git reset --mixed
    Remove os commits indicados, mantendo os arquivos no local, mas ainda para que você escolha qual será subido para STAGING. O commit informado some, mas todas as munças ficam no ARQUIVO, esperando ser subido para STAGING, depois ser commitado.
### git reset --hard
    Remove os commits indicados POR COMPLETO. O commit informado some, e todos as mudanças são apagadas do disco, não sobrando nenhum resquício. CUIDADO!
OBS.: o comando "git reset" sem especificação, aciona por padrão o --mixed.
DICA: você pode informar no git reset apenas o ARQUIVO que quer remover do STAGING, informando apenas o nome do arquivo.
    Exp.:
        git reset arquivo-desejado.md

## BRANCHES
    Você pode criar BRANCHES (ramificações) do seu projeto (MAIN) para traballhar sem afetar o projeto. A Branch herda o conteúdo que o Main possui no momento da criação da Branch. Assim, você pode modificar a vontade sem medo de que a Main seja perdida.
### CRIANDO UMA BRANCH
#### git checkout -b
    Comando dado no Git Bash que informa que será trabalhado com uma nova Branch. Após o comando, você informa o nome da nova branch.
        Exp.:
            git checkout -b teste

### git branch
    Comando que lista todas as branches existentes.
#### git branch -v
    Comando que lista o último commit feito em cada uma das branches existentes.

### JUNTAR AS BRANCHES
#### git merge
    Comando que junta o conteúdo das branches, especificando de qual branch você deseja trazer as atualizações.
        Exp.:
            git merge teste

### EXCLUINDO UMA BRANCH
#### git branch -d
    Comando que apaga uma branch. Após o comando, deve-se informar o nome da branch que deseja excluir.
        Exp.:
            git branch -d teste

### COPIANDO APENAS UMA BRANCH
    Utilizando o comando "git clone", colocando o URL do repositório desejado, pode-se informar o que deseja copiar apenas uma branch colocando "--branch" e o nome da branch desejada e informar com "--single-branch" que apenas aquela branch deve ser clonada.
        Exp.: 
            git clone http://github.com... --branch teste --single-branch

## git fetch
    Comando parecido com o "git pull", mas o "fetch" apenas puxa as atualizações do remoto origin, sem salvar no local. Quando trabalhado com muitas pessoas, onde todos atualizam o código a qualquer momento, usar o FETCH pode lhe garantir que você veja as atualizações que foram feitas (utilizando o "git diff main origin/main" que vai informar o que tem de diferente entre os dois, ou seja entre o MAIN e o ORIGIN/MAIN), sem precisar correr o risco de perder o que atualizou. E então, depois de vizualizado, se optar por sobrepor, você pode usar o "git merge" para unir as atualizações.


# *DEPLOY*

OBS.: apesar de estarem ligados, DEPLOY e HOSPEDAGEM não são a mesma coisa. Podemos dizer que a hospedagem é como se fosse um terreno novo com uma casa e o deploy é a mudança que você faz para levar os seus móveis para o novo terreno.

OBS.: alguns sites gratuitos bem indicados para deploys iniciais, ou pelo menos durante estudo, são GITHUB PAGES ou VERCEL.

## Deploy com VERCEL
    Segue o passo a passo para um deploy com a VERCEL.
        Após fazer o cadastro no site da Vercel:
            1- acessar a minha página inicial da Vercel
            2- Procurar "Import Project" ou "Importar Projeto", que irá buscar o projeto direto do GitHub, e selecione "Import".
            3- Selecionar o repositório que deseja e clicar em "Import", ou procurar por "Missing Git repository? Adjust GitHub App Permissions →" e buscar um novo repositório.
            4- Clicar em "Deploy" no final da página.
        Após fazer o deploy, para vizualizar a página hospedada, você vai até a minha página inical,e (após dar umas atualizadas) procurar o projeto deployado, clicar e vai copiar o link "Domains" ou "Domínios", que será o link de envio para outras pessoa acessarem.

OBS.: Caso o conteúdo do repositório for estático, ou seja, sem frameworks, colocar o arquivo index direto na raiz do repositório (solto na pasta inicial) e não dentro de outras pastas.

ATENÇÃO: a Vercel procurará o arquivo "index.html" na pasta raiz para executar. Então, caso seu html principal esteja com outro nome, se subir assim dará erro "404 NOT FOUND", pois ele não encontrará o arquivo raiz. Sendo assim, SEMPRE nomear sempre o arquivo principal, que for subir, como INDEX.HTML!

# *HOSPEDAGEM*