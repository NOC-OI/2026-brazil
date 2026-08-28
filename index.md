---
layout: workshop # DON'T CHANGE THIS.
# More detailed instructions (including how to fill these variables for an
# online workshop) are available at
# [https://carpentries.github.io/workshop-template/customization/index.html](https://carpentries.github.io/workshop-template/customization/index.html)
venue: "Instituto Nacional de Pesquisas Oceânicas" # brief name of the institution that hosts the workshop without address (e.g., "Euphoric State University")
address: "R. Aloísio Teixeira, 278 - Cidade Universitária, Rio de Janeiro" # full street address of workshop (e.g., "Room A, 123 Forth Street, Blimingen, Euphoria"), videoconferencing URL, or 'online'
country: "br" # lowercase two-letter ISO country code such as "fr" (see https://en.wikipedia.org/wiki/ISO_3166-1#Current_codes) for the institution that hosts the workshop
language: "pt" # lowercase two-letter ISO language code such as "fr" (see https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) for the workshop
latitude: "-22.865114561680915" # decimal latitude of workshop venue (use https://www.latlong.net/)
longitude: "-43.218304437130094" # decimal longitude of the workshop venue (use https://www.latlong.net)
humandate: "01 a 03 de Setembro de 2026" # human-readable dates for the workshop (e.g., "Feb 17-18, 2020")
humantime: "9:00 - 17:30 UTC-3" # human-readable times for the workshop e.g., "9:00 am - 4:30 pm CEST (7:00 am - 2:30 pm UTC)"
startdate: 2026-09-01 # machine-readable start date for the workshop in YYYY-MM-DD format like 2015-01-01
enddate: 2026-09-03 # machine-readable end date for the workshop in YYYY-MM-DD format like 2015-01-02
instructor: ["Tobias Ferreira"] # boxed, comma-separated list of instructors' names as strings, like ["Kay McNulty", "Betty Jennings", "Betty Snyder"]
helper: ["Lívia Sancho", "Douglas Nehme"] # boxed, comma-separated list of helpers' names, like ["Marlyn Wescoff", "Fran Bilas", "Ruth Lichterman"]
helper_linkedin: ["https://www.linkedin.com/in/l%C3%ADvia-sancho-3ab9716b/", "https://www.linkedin.com/in/douglasnehme/"]
helper_lattes: ["http://lattes.cnpq.br/2758426810489622", "http://lattes.cnpq.br/4340007780086463"]
instructor_linkedin: ["https://www.linkedin.com/in/soutobias"]
instructor_orcid: ["https://orcid.org/0000-0002-0888-9751"]
instructor_github: ["https://github.com/soutobias"]
instructor_lattes: ["http://lattes.cnpq.br/5294568191987804"]
email: ["tobias.ferreira@noc.ac.uk"] # boxed, comma-separated list of contact email addresses for the host, lead instructor, or whoever else is handling questions, like ["marlyn.wescoff@example.org", "fran.bilas@example.org", "ruth.lichterman@example.org"]
collaborative_notes: # optional: URL for the workshop collaborative notes, e.g. an Etherpad or Google Docs document (e.g., https://pad.carpentries.org/2015-01-01-euphoria)
eventbrite: # optional: alphanumeric key for Eventbrite registration, e.g., "1234567890AB" (if Eventbrite is being used)
what3words: # optional: what3words (https://what3words.com) address of the workshop venue, without leading slashes e.g. "globe.lessening.computers"
---


{% comment %} See instructions in the comments below for how to edit specific sections of this workshop template. {% endcomment %}


{% comment %}
HEADER


Edit the values in the block above to be appropriate for your workshop.
If the value is not 'true', 'false', 'null', or a number, please use
double quotation marks around the value, unless specified otherwise.
And run 'make workshop-check' _before_ committing to make sure that changes are good.
{% endcomment %}


{% comment %}
Check DC curriculum
{% endcomment %}


{% if site.carpentry == "dc" %}
{% unless site.curriculum == "dc-astronomy" or site.curriculum == "dc-ecology" or site.curriculum == "dc-genomics" or site.curriculum == "dc-geospatial" or site.curriculum == "dc-image" or site.curriculum == "dc-socsci" %}


<div class="alert alert-warning">
It looks like you are setting up a website for a Data Carpentry curriculum but you haven't specified the curriculum type in the <code>_config.yml</code> file (current value in <code>_config.yml</code>: "<strong>{{ site.curriculum }}</strong>", possible values: <code>dc-image</code>, <code>dc-astronomy</code>, <code>dc-ecology</code>, <code>dc-genomics</code>, <code>dc-socsci</code>, or <code>dc-geospatial</code>). After editing this file, you need to run <code>make serve</code> again to see the changes reflected.
</div>
{% endunless %}
{% endif %}


{% comment %}
Check SWC curriculum
{% endcomment %}


{% if site.carpentry == "swc" %}
{% unless site.curriculum == "swc-inflammation" or site.curriculum == "swc-gapminder" %}


<div class="alert alert-warning">
It looks like you are setting up a website for a Software Carpentry curriculum but you haven't specified the curriculum type in the <code>_config.yml</code> file (current value in <code>_config.yml</code>: "<strong>{{ site.curriculum }}</strong>", possible values: <code>swc-inflammation</code>, or <code>swc-gapminder</code>). After editing this file, you need to run <code>make serve</code> again to see the changes reflected.
</div>
{% endunless %}
{% endif %}


<p id="about-this-workshop" style="color: red;">
  <strong>INSCRIÇÕES ENCERRADAS EM 3 DE JULHO.</strong>
</p>
<p id="about-this-workshop" style="color: red;">
  Os participantes foram selecionados com base na instituição, disponibilidade e perfil do candidato, buscando garantir diversidade, inclusão e melhor aproveitamento do curso. Os selecionados receberam um email de confirmação no dia 17 de julho.
</p>


<h1 id="general">Informações Gerais</h1>


{% comment %}
INTRODUCTION


Edit the general explanatory paragraph below if you want to change
the pitch.
{% endcomment %}

<h3 id="about-this-workshop">SOBRE O CURSO <strong>Arq-Cloud</strong></h3>
<p id="about-this-workshop">
  O curso <strong>Arq-Cloud</strong> aborda o workflow completo para modernização de dados científicos n-dimensionais utilizados em oceanografia, clima e meteorologia.
  Os participantes aprenderão como migrar dados de formatos tradicionais, como NetCDF, para formatos cloud-native como Zarr e VirtualiZarr,
  permitindo acesso eficiente e escalável a dados em escala de múltiplos terabytes.
  O curso cobre todo o pipeline de dados, incluindo estratégias de armazenamento em object storage,
  conversão de dados, processamento paralelo utilizando ferramentas como Dask,
  e acesso e visualização eficiente dos dados na nuvem.
  Ao final do curso, os participantes terão uma compreensão prática de como construir workflows modernos,
  escaláveis e reproduzíveis para análise de grandes volumes de dados ambientais.
</p>

<h3 id="course-notes">NOTAS DO CURSO</h3>
<p id="acourse-notes">
  O material do curso, incluindo exemplos e notebooks, estará disponível em página especialmente dedicada a este curso no repositório do projeto no GitHub. Os participantes receberão um link para acessar o material antes do início do curso.
</p>

<h3 id="who-can-attend">QUEM PODE PARTICIPAR</h3>
<p id="who-can-attend">
  Este curso é destinado a pesquisadores, cientistas de dados e engenheiros que trabalham com dados de oceanografia, clima, meteorologia ou outras áreas relacionadas.

É especialmente relevante para quem precisa lidar com grandes volumes de dados (gigabytes a terabytes) e deseja modernizar seus fluxos de trabalho utilizando tecnologias cloud-native.

O curso é aberto a participantes de diferentes instituições, sujeito à disponibilidade de vagas.


</p>


{% comment %}
LOCATION


This block displays the address and links to maps showing directions
if the latitude and longitude of the workshop have been set. You
can use [https://www.latlong.net/](https://www.latlong.net/) to find the lat/long of an
address.
{% endcomment %}
{% assign begin_address = page.address | slice: 0, 4 | downcase  %}
{% if page.address == "online" %}
{% assign online = "true_private" %}
{% elsif begin_address contains "http" %}
{% assign online = "true_public" %}
{% else %}
{% assign online = "false" %}
{% endif %}
{% if page.latitude and page.longitude and online == "false" %}


<h3 id="where">ONDE</h3>
<p id="where">
  <strong>Presencial:</strong>
  {{page.address}}.
  Siga as instruções a seguir para chegar ao local do curso:
  <a href="//www.openstreetmap.org/?mlat={{page.latitude}}&mlon={{page.longitude}}&zoom=16">OpenStreetMap</a>
  or
  <a href="//maps.google.com/maps?q={{page.latitude}},{{page.longitude}}">Google Maps</a>.
  {% if page.what3words %}
    What3Words location:
    <a href="https://what3words.com/{{page.what3words}}">///{{page.what3words}}</a>.
  {%endif %}
</p>
<p id="where">
  <strong>Participantes Online:</strong> Para os participantes online, será fornecido um link para a reunião virtual antes do início do curso.
</p>
{% endif %}


{% comment %}
DATE


This block displays the date and links to Google Calendar.
{% endcomment %}
{% if page.humandate %}


<h3 id="when">QUANDO</h3>
<p id="when">
  {{page.humandate}}; {{page.humantime}}
  {% include workshop_calendar.html %}
</p>
{% endif %}


{% comment %}
SPECIAL REQUIREMENTS


Modify the block below if there are any special requirements.
{% endcomment %}


<h3 id="requirements">PRÉ-REQUISITOS</h3>
<p id="requirements">
  Não é necessário conhecimento prévio em computação em nuvem ou formatos cloud-native.
  No entanto, o curso será ministrado em Python, sendo recomendado que os participantes tenham boa familiaridade com a linguagem (loops, funções, uso de bibliotecas NumPy e xarray). Os participantes também devem estar confortáveis com o uso de um terminal de linha de comando e ter experiência prévia com análise de dados científicos e formatos tradicionais como NetCDF ou GRIB.
</p>


<h3 id="requirements-presencial">REQUISITOS: PARTICIPANTES PRESENCIAIS</h3>

<div class="alert" style="background-color: #e7f3fe; border-color: #b3d9ff; color: #003366;">

  <p><strong>
    Os participantes devem trazer um laptop com acesso à internet.
    Toda a configuração necessária para o curso será feita em um ambiente de nuvem, portanto, não é necessário instalar software específico localmente.
  </strong></p>

  <p>Durante o curso, serão utilizados os serviços e recursos computacionais da <a href="https://www.jasmin.ac.uk/">JASMIN</a>. A JASMIN é o sistema do Reino Unido que fornece recursos computacionais para análise de dados para ciências ambientais.</p>

  <p><strong>CRIAÇÃO DE CONTA NA JASMIN:</strong> Você receberam em <strong>21 e em 24 de agosto</strong> instruções para criação de conta no sistema da JASMIN. É <strong>indispensável</strong> que vocês façam essa configuração antes do início do curso.</p>

  <p><strong>MATERIAL DE SETUP:</strong> Preparamos um material com instruções de setup para uso nas próprias máquinas de vocês após o curso: <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/</a>. Ele inclui instruções para o setup em Windows, Linux e macOS. É importante salientar que, durante o curso, os <strong>participantes presenciais deverão usar a JASMIN</strong>, pois isso facilitará o aprendizado e ajudará os instrutores a auxiliar vocês com possíveis problemas.</p>

  <p><strong>MATERIAL INTRODUTÓRIO:</strong> Nesse material de <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">setup</a>, também foram incluídos materiais introdutórios sobre:</p>
  <ul>
    <li>Introdução ao shell (para executar comandos simples no terminal);</li>
    <li>Versionamento com Git;</li>
    <li>Como trabalhar com arquivos multidimensionais em Python (usando xarray).</li>
  </ul>
  <p>É altamente recomendável que os participantes presenciais leiam esse material introdutório antes do curso, para alinhar os conhecimentos prévios e permitir um melhor aproveitamento de todos.</p>

  <p><strong>SESSÕES DE APOIO PARA O SETUP:</strong> Vamos realizar três sessões online para ajudar os participantes a configurar seus ambientes. Para os participantes presenciais, <strong>como eles utilizarão o JASMIN durante o curso, essas sessões terão como foco ajudá-los a configurar seus ambientes locais para trabalhar com o material do curso após o término do mesmo</strong>. Durante essas sessões, faremos uma breve introdução ao curso, demonstraremos o processo de instalação e estaremos disponíveis para ajudar a resolver quaisquer problemas. Consulte a seção <a href="#setup-support-sessions">SESSÕES DE APOIO PARA O SETUP</a>, na parte dos requisitos para participantes online, para mais informações.</p>

  <p><strong>QUESTIONÁRIO PRÉ-CURSO:</strong> Antes do workshop, gostaríamos de conhecer melhor o seu nível de familiaridade com os temas que serão abordados, de forma a adaptar o conteúdo e o tempo dedicado a cada tópico, tornando o workshop mais adequado às necessidades dos participantes. O questionário também inclui algumas questões práticas relacionadas à organização do curso, como possíveis restrições alimentares para os dias do evento e a autorização para registro de fotos e uso de imagem. Dessa forma, elaboramos este questionário: <a href="https://forms.gle/DJf1WaMkb1RaukpZ7">https://forms.gle/DJf1WaMkb1RaukpZ7</a>. Por favor, preencha o questionário até o dia <strong>21 de agosto</strong>.</p>


  <p><strong>INFORMAÇÕES PRÁTICAS:</strong> Preparamos um <a href="https://drive.google.com/file/d/1YkMUhLZBoijxyFzA2qSbfOVMA-YLdhXZ/view?usp=drive_link"><strong>documento de boas-vindas</strong></a> para todos os participantes presenciais, com informações sobre o curso, logística, transporte, alimentação, hotéis e outras orientações importantes. Por favor, leiam atentamente esse documento antes do início do curso.</p>
</div>

<h3 id="requirements-online">REQUISITOS: PARTICIPANTES ONLINE</h3>

<div class="alert" style="background-color: #e7f3fe; border-color: #b3d9ff; color: #003366;">
  <p>
    <strong>Os participantes online utilizarão seus próprios computadores durante todo o curso. Será necessário instalar previamente as ferramentas descritas no material de setup e garantir uma conexão estável com a internet.</strong>
  </p>
  <p><strong>CONFIGURAÇÕES MÍNIMAS:</strong> Para garantir uma boa experiência durante o curso, recomendamos que os participantes online utilizem um computador com, no mínimo, processador Intel Core i5 (ou equivalente) com 8 núcleos, 16 GB de memória RAM (32 GB recomendados para trabalhar com datasets maiores) e aproximadamente 35 GB de armazenamento disponível.</p>
  <p><strong>MATERIAL DE SETUP:</strong> O material de setup está disponível em <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/</a>. Ele contém instruções para Windows, Linux e macOS, incluindo a instalação do Python, download dos dados de exemplo e verificação da instalação. Vocês devem iniciar o curso (<strong>01 de setembro, às 9 horas da manhã</strong>) com o ambiente local configurado, testado e os dados de exemplo baixados.</p>

  <p><strong>MATERIAL INTRODUTÓRIO:</strong> O material de <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">setup</a> também inclui conteúdos introdutórios sobre:</p>

  <ul>
    <li>Introdução ao shell (para executar comandos simples no terminal);</li>
    <li>Versionamento com Git;</li>
    <li>Como trabalhar com arquivos multidimensionais em Python (usando xarray).</li>
  </ul>
  <p>É altamente recomendável que os participantes online leiam esse material introdutório antes do curso, para alinhar os conhecimentos prévios e permitir um melhor aproveitamento de todos.</p>

  <p id="setup-support-sessions"><strong>SESSÕES DE APOIO PARA O SETUP:</strong> Serão realizadas três sessões online para auxiliar os participantes na configuração do ambiente. Nessas sessões, será realizada uma breve apresentação do curso, além de uma demonstração do processo de instalação. Também estaremos disponíveis durante a sessão para eventuais problemas.</p>

  <ul>
    <li><strong>14 de agosto, das 10h às 11h</strong><br>
    <a href="https://drive.google.com/file/d/1a92qn-3YSoV2W9uMaXUyWqYyyo1qrl2Q/view?usp=sharing">LINK PARA GRAVAÇÃO</a><br>
    <a href="https://drive.google.com/file/d/13ocbEIGaGix7nXLsDhpsBbc60GrDBqg3/view?usp=sharing">LINK PARA OS SLIDES</a>
    </li>

    <li><strong>19 de agosto, das 13h às 14h</strong><br>
    <a href="https://drive.google.com/file/d/1tWUje4nac1ww-2BBve-LfNK2OYslmnJs/view?usp=sharing">LINK PARA GRAVAÇÃO</a><br>
    <a href="https://drive.google.com/file/d/13ocbEIGaGix7nXLsDhpsBbc60GrDBqg3/view?usp=sharing">LINK PARA OS SLIDES</a>
    </li>

    <li><strong>28 de agosto, das 9h às 10h</strong><br>
    <a href="https://drive.google.com/file/d/1WqK7OxzJpBbKKo0BvlLddyojdGJhlKcr/view?usp=sharing">LINK PARA GRAVAÇÃO</a><br>
    <a href="https://drive.google.com/file/d/13ocbEIGaGix7nXLsDhpsBbc60GrDBqg3/view?usp=sharing">LINK PARA OS SLIDES</a>
    </li>
  </ul>

  <p>As informações sobre Meeting ID e Passcode para essas seções já foram encaminhadas aos participantes. As sessões são opcionais e qualquer participante poderá participar daquela que for mais conveniente.</p>

  <p><strong>QUESTIONÁRIO PRÉ-CURSO:</strong> Antes do workshop, gostaríamos de conhecer melhor o seu nível de familiaridade com os temas que serão abordados, de forma a adaptar o conteúdo e o tempo dedicado a cada tópico, tornando o workshop mais adequado às necessidades dos participantes. O questionário também inclui algumas questões práticas relacionadas à organização do curso, como a autorização para registro de fotos e uso de imagem. Dessa forma, elaboramos este questionário: <a href="https://forms.gle/DJf1WaMkb1RaukpZ7">https://forms.gle/DJf1WaMkb1RaukpZ7</a>. Por favor, preencha o questionário até o dia <strong>21 de agosto</strong>.</p>

</div>


{% comment %}
CONTACT EMAIL ADDRESS


Display the contact email address set in the configuration file.
{% endcomment %}



<h3 id="setup-online">NOTA PARA PARTICIPANTES ONLINE</h3>
<p>
  Gostaríamos de ser transparentes quanto ao formato do curso.
  <br>
  Como as atividades presenciais envolverão bastante interação, exercícios e acompanhamento individual, infelizmente não conseguiremos oferecer o mesmo nível de suporte em tempo real para quem estiver participando remotamente.
  <br>
  Mesmo assim, faremos o possível para incluir os participantes online durante todas as atividades. Eu estarei realizando bastante live coding durante o curso, explicando cada etapa do desenvolvimento, e farei o máximo possível para responder perguntas ao vivo. Mas acredito que talvez não consiga responder a perguntas online durante o curso, especialmente se houver muitas dúvidas simultaneamente.
  <br>
  Cabe ressaltar que também estaremos disponíveis antes do curso, durante as sessões de configuração, e após o curso para ajudar os participantes online sempre que possível. Nosso objetivo é que todos consigam acompanhar o conteúdo e aproveitar ao máximo a experiência.
</p>


<h3 id="registration">INSCRIÇÕES</h3>
<p id="registration" style="color: red;">
  <strong>INSCRIÇÕES ENCERRADAS EM 3 DE JULHO.</strong>
</p>
<p id="registration" style="color: red;">
  Os participantes foram selecionados com base na instituição, disponibilidade e perfil do candidato, buscando garantir diversidade, inclusão e melhor aproveitamento do curso. Os selecionados receberam um email de confirmação no dia 17 de julho.
</p>



<h3 id="contact-email">CONTATO</h3>
<p id="contact">
  Por favor, envie um email para
  {% if page.email %}
  {% for email in page.email %}
  {% if forloop.last and page.email.size > 1 %}
  ou
  {% else %}
  {% unless forloop.first %}
  ,
  {% endunless %}
  {% endif %}
  <a href='mailto:{{email}}'>{{email}}</a>
  {% endfor %}
  {% else %}
  to-be-announced
  {% endif %}
  para mais informações.
</p>


<hr/>


{% comment %}
SCHEDULE


Show the workshop's schedule.


Small changes to the schedule can be made by modifying the
`schedule.html` found in the `_includes` folder for your
workshop type (`swc`, `lc`, or `dc`). Edit the items and
times in the table to match your plans. You may also want to
change 'Day 1' and 'Day 2' to be actual dates or days of the
week.


For larger changes, a blank template for a 4-day workshop
(useful for online teaching for instance) can be found in
`_includes/custom-schedule.html`. Add the times, and what
you will be teaching to this file. You may also want to add
rows to the table if you wish to break down the schedule
further. To use this custom schedule here, replace the block
of code below the Schedule `<h2>` header below with
`{% include custom-schedule.html %}`.
{% endcomment %}


<h2 id="schedule">CRONOGRAMA</h2>


{% if site.carpentry == "swc" %}
{% include swc/schedule.html %}
{% elsif site.carpentry == "dc" %}
{% include dc/schedule.html %}
{% elsif site.carpentry == "lc" %}
{% include lc/schedule.html %}
{% elsif site.carpentry == "incubator" %}
This workshop is teaching a lesson in
<a href="https://carpentries-incubator.org/">The Carpentries Incubator</a>. Please check <a href="{{site.incubator_lesson_site}}">the lesson homepage</a> for a list of lesson sections and estimated timings.
{% endif %}


{% comment %}
Edit/replace the text above if you want to include a schedule table.
See the contents of the \_includes/custom-schedule.html file for an example of
how one of these schedule tables is constructed.
{% endcomment %}


{% if site.pilot %}
O material a ser ensinado neste curso está sendo pilotado e um cronograma preciso ainda não foi estabelecido. O curso incluirá intervalos regulares. Por favor, <a href="mailto:{{page.email}}">entre em contato com os organizadores do curso</a> se você quiser mais informações sobre o cronograma planejado.
{% endif %}


<hr/>

<section class="course-faq" aria-labelledby="faq-title">
  <h3 id="faq-title">PERGUNTAS FREQUENTES</h3>
  <p class="course-faq__intro">
    Encontre aqui respostas rápidas sobre a participação, preparação e funcionamento do curso.
  </p>

  <details>
    <summary>Preciso ter experiência com computação em nuvem para acompanhar o curso?</summary>
    <div class="course-faq__answer">
      <p>
        Não. O curso apresentará os conceitos de computação em nuvem e de formatos
        cloud-native desde o início. No entanto, recomendamos familiaridade com Python,
        especialmente com funções, loops, NumPy e xarray, além de experiência básica
        com terminal e dados científicos em formatos como NetCDF ou GRIB.
      </p>
    </div>
  </details>

  <details>
    <summary>Qual será o idioma utilizado durante o curso?</summary>
    <div class="course-faq__answer">
      <p>
        Aproximadamente 95% do curso será ministrado em português, incluindo as aulas,
        explicações, demonstrações e a maior parte das discussões com os participantes.
      </p>

      <p>
        No terceiro dia, teremos uma sessão especial de aproximadamente uma hora com
        apresentações de profissionais de instituições do Reino Unido que possuem
        experiência no uso de Zarr e de outras tecnologias relacionadas a dados
        cloud-native. Essas apresentações serão realizadas em inglês.
      </p>

      <p>
        O material didático do curso está inteiramente em inglês. Essa decisão foi
        tomada porque o material será aberto e reutilizado posteriormente em outras
        edições do curso, incluindo atividades voltadas para as comunidades britânica
        e europeia.
      </p>

      <p>
        Portanto, não é necessário ter fluência em inglês para acompanhar a maior parte
        do curso, mas é recomendável ter familiaridade com a leitura de documentação
        técnica em inglês.
      </p>
    </div>
  </details>

  <details>
    <summary>Qual é a diferença entre a participação presencial e a participação online?</summary>
    <div class="course-faq__answer">
      <p>
        Os participantes presenciais realizarão as atividades no INPO, no Rio de Janeiro,
        e utilizarão os recursos computacionais da JASMIN durante o curso. Já os
        participantes online acompanharão as aulas remotamente pelo Zoom e utilizarão
        seus próprios computadores, com o ambiente configurado previamente conforme
        as instruções disponibilizadas no material de setup.
      </p>

      <p>
        O conteúdo apresentado será o mesmo para as duas modalidades. No entanto, como
        o curso terá muitas atividades práticas, live coding e interação direta com os
        participantes presentes no local, a experiência e o nível de suporte oferecidos
        aos participantes online serão diferentes.
      </p>
    </div>
  </details>

  <details>
    <summary>Como funcionará a participação online durante o curso?</summary>
    <div class="course-faq__answer">
      <p>
        Os participantes online acompanharão as aulas ao vivo pelo Zoom durante os três
        dias do curso. Grande parte do conteúdo será apresentada por meio de live coding,
        permitindo acompanhar passo a passo os exemplos, comandos e workflows demonstrados
        pelo instrutor.
      </p>

      <p>
        Gostaríamos, entretanto, de ser transparentes quanto ao formato. Como as atividades
        presenciais envolverão bastante interação, exercícios e acompanhamento individual,
        infelizmente não será possível oferecer aos participantes online o mesmo nível de
        suporte em tempo real disponível para quem estiver presencialmente no curso.
      </p>

      <p>
        Perguntas poderão ser enviadas pelo chat do Zoom e também por meio de um documento
        colaborativo que será utilizado durante o curso. Faremos o possível para responder
        às dúvidas dos participantes online, mas, dependendo do volume de perguntas e das
        atividades presenciais em andamento, é possível que não consigamos responder a nenhuma pergunta imediatamente durante a aula.
      </p>

      <p>
        Também ofereceremos suporte antes do curso por meio das sessões de configuração
        do ambiente e pretendemos manter um canal de comunicação após o término do curso,
        permitindo que dúvidas e experiências continuem sendo compartilhadas.
      </p>
    </div>
  </details>

  <details>
    <summary>Preciso instalar algum programa antes do curso?</summary>
    <div class="course-faq__answer">
      <p>
        Depende da modalidade. Participantes presenciais trabalharão principalmente na
        JASMIN durante o curso e deverão criar sua conta seguindo as instruções recebidas
        por email.
      </p>

      <p>
        Participantes online utilizarão seus próprios computadores e, portanto, precisam
        configurar e testar previamente o ambiente local conforme o
        <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">material de setup</a>,
        além de baixar os dados de exemplo antes do primeiro dia do curso.
      </p>
    </div>
  </details>

  <details>
    <summary>O que devo estudar para me preparar para o curso?</summary>
    <div class="course-faq__answer">
      <p>
        Recomendamos revisar o material introdutório sobre shell, Git e manipulação de
        arquivos multidimensionais com xarray disponível no
        <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">material de preparação do curso</a>.
      </p>

      <p>
        Também serão realizadas sessões online opcionais de apoio para configuração do
        ambiente. Durante essas sessões, apresentaremos o processo de instalação e
        estaremos disponíveis para ajudar com eventuais problemas antes do início do curso.
      </p>
    </div>
  </details>

  <details>
    <summary>O material utilizado no curso foi desenvolvido especificamente para esta formação?</summary>
    <div class="course-faq__answer">
      <p>
        Sim. Todo o material de ensino foi desenvolvido especificamente para este curso,
        incluindo as explicações teóricas, exemplos, notebooks, exercícios e atividades
        práticas.
      </p>

      <p>
        O conteúdo foi organizado para apresentar, de forma progressiva, conceitos e
        ferramentas relacionados a arquiteturas cloud-native e formatos modernos para
        dados geocientíficos, combinando fundamentos teóricos com exemplos práticos.
      </p>
    </div>
  </details>

  <details>
    <summary>Onde encontrarei os materiais, notebooks e dados utilizados no curso?</summary>
    <div class="course-faq__answer">
      <p>
        Todo o material do curso será disponibilizado de forma aberta e gratuita em uma
        página dedicada no GitHub. Isso inclui apresentações, notebooks, exemplos,
        códigos, exercícios e, sempre que possível, os dados utilizados nas atividades.
      </p>

      <p>
        O link para o material será compartilhado com os participantes antes do início
        do curso e continuará disponível após o seu término.
      </p>
    </div>
  </details>

  <details>
    <summary>O curso será gravado? As gravações ficarão disponíveis posteriormente?</summary>
    <div class="course-faq__answer">
      <p>
        Infelizmente, o curso não será gravado. A gravação das sessões aumentaria
        significativamente a complexidade e a logística durante o curso, especialmente
        para o instrutor, que estará concentrado na apresentação do conteúdo, no live
        coding e no apoio aos participantes.
      </p>

      <p>
        No entanto, todo o material utilizado no curso será disponibilizado de forma
        aberta e gratuita. Dessa forma, os participantes poderão consultar e reutilizar
        posteriormente os notebooks, exemplos, exercícios, códigos e dados utilizados
        durante as atividades.
      </p>
    </div>
  </details>

  <details>
    <summary>Como será feita a comunicação antes, durante e depois do curso?</summary>
    <div class="course-faq__answer">
      <p>
        <strong>Antes do curso:</strong> a comunicação será realizada principalmente
        por email, utilizando o contato informado nesta página. Informações importantes
        sobre preparação, acesso ao curso e eventuais atualizações serão enviadas por
        esse canal.
      </p>

      <p>
        <strong>Durante o curso:</strong> para os participantes online, a comunicação
        acontecerá principalmente por meio do Zoom e do chat da própria plataforma.
        Também teremos um documento colaborativo e editável que poderá ser utilizado
        pelos participantes e pelo instrutor para compartilhar perguntas, observações,
        links, referências e outras informações úteis ao longo das atividades.
      </p>

      <p>
        <strong>Depois do curso:</strong> temos a intenção de criar um espaço de
        comunicação permanente, possivelmente por meio de um grupo de email ou de um
        canal no Slack. A proposta é permitir que os participantes continuem trocando
        experiências, dúvidas, materiais e exemplos de uso das tecnologias apresentadas
        no curso.
      </p>

      <p>
        Pretendemos também convidar profissionais e pesquisadores do Reino Unido para
        participar desse espaço, ajudando a aproximar as comunidades brasileira e
        britânica que trabalham com dados geocientíficos e tecnologias cloud-native.
        Mais detalhes sobre essa iniciativa serão apresentados durante o curso.
      </p>
    </div>
  </details>
</section>

<h3 id="image-use">USO DE IMAGEM</h3>
  <p id="image-use"> Durante o curso, poderão ser realizadas fotos e outros registros das atividades. </p> <p> Essas imagens poderão ser utilizadas para fins de divulgação e registro institucional do curso, incluindo relatórios, sites, redes sociais e apresentações.</p>

<h3 id="accessibility">ACESSIBILIDADE</h3>
<p id="accessibility">
  Nos comprometemos a tornar este curso acessível para todos.
</p>
<p>Nos dedicamos a fornecer um ambiente de aprendizado positivo e acessível para todos.
  Não exigimos que os participantes forneçam documentação de deficiências ou divulguem quaisquer informações pessoais desnecessárias.
  No entanto, queremos ajudar a criar uma experiência inclusiva e acessível para todos os participantes.
  Incentivamos você a compartilhar qualquer informação que possa ser útil para tornar sua experiência na Carpentries acessível.
</p>



<h3 id="roles">THE CARPENTRIES</h3>
<p id="roles">
  O projeto <a href="https://carpentries.org">The Carpentries</a> compreende uma comunidade de Instrutores, ajudantes, mantenedores e outros. Cada um desses papéis tem responsabilidades específicas para garantir que o curso seja uma experiência positiva para todos os participantes.
</p>
<p id="roles">
  Para aprender mais sobre os papéis nos cursos (quem fará o quê), consulte
<a href="https://carpentries.org/workshop_faq/#what-are-the-roles-of-everyone-participating-in-a-workshop">nossa FAQ de Cursos (em inglês)</a>.
</p>


{% comment%}
CODE OF CONDUCT
{% endcomment %}


<h3 id="code-of-conduct">CÓDIGO DE CONDUTA</h3>


<p>
Todos os participantes das atividades da Carpentries devem seguir o <a href="https://docs.carpentries.org/policies/coc/">Código de Conduta</a>. Este documento também descreve como relatar um incidente, se necessário.
</p>


<p class="text-center">
  <a href="https://goo.gl/forms/KoUfO53Za3apOuOK2">
    <button type="button" class="btn btn-info">Reportar Incidente</button>
  </a>
</p>
<hr/>
