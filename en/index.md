---
layout: workshop # DON'T CHANGE THIS.
# More detailed instructions (including how to fill these variables for an
# online workshop) are available at
# [https://carpentries.github.io/workshop-template/customization/index.html](https://carpentries.github.io/workshop-template/customization/index.html)
permalink: /en/
title: "Cloud-Native Architectures and Modern Data Formats for Operational Oceanography, Climate, and Meteorology at Multi-Terabyte Scale."
venue: "Instituto Nacional de Pesquisas Oceânicas"
address: "R. Aloísio Teixeira, 278 - Cidade Universitária, Rio de Janeiro"
country: "br"
language: "en"
latitude: "-22.865114561680915"
longitude: "-43.218304437130094"
humandate: "September 1-3, 2026"
humantime: "9:00 - 17:30 UTC-3"
startdate: 2026-09-01
enddate: 2026-09-03
instructor: ["Tobias Ferreira"]
helper: ["Lívia Sancho", "Douglas Nehme"]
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
  <strong>REGISTRATION CLOSED ON JULY 3.</strong>
</p>
<p id="about-this-workshop" style="color: red;">
  Participants were selected based on institution, availability, and candidate profile, aiming to support diversity, inclusion, and the best use of the course. The selected participants received a confirmation email on July 17.
</p>

<h1 id="general">General Information</h1>

{% comment %}
INTRODUCTION

Edit the general explanatory paragraph below if you want to change
the pitch.
{% endcomment %}

<h3 id="about-this-workshop">ABOUT THE <strong>Arq-Cloud</strong> COURSE</h3>
<p id="about-this-workshop">
  The <strong>Arq-Cloud</strong> course covers the complete workflow for modernizing n-dimensional scientific data used in oceanography, climate, and meteorology.
  Participants will learn how to migrate data from traditional formats, such as NetCDF, to cloud-native formats such as Zarr and VirtualiZarr,
  enabling efficient and scalable access to multi-terabyte datasets.
  The course covers the full data pipeline, including object storage strategies,
  data conversion, parallel processing using tools such as Dask,
  and efficient cloud-based data access and visualization.
  By the end of the course, participants will have a practical understanding of how to build modern,
  scalable, and reproducible workflows for analyzing large volumes of environmental data.
</p>

<h3 id="course-notes">COURSE NOTES</h3>
<p id="acourse-notes">
  Course materials, including examples and notebooks, will be available on a page dedicated to this course in the project repository on GitHub. Participants will receive a link to access the material before the course begins.
</p>

<h3 id="who-can-attend">WHO CAN ATTEND</h3>
<p id="who-can-attend">
  This course is intended for researchers, data scientists, and engineers who work with oceanography, climate, meteorology, or related fields.

It is especially relevant for those who need to handle large volumes of data (gigabytes to terabytes) and want to modernize their workflows using cloud-native technologies.

The course is open to participants from different institutions, subject to seat availability.

</p>

{% comment %}
LOCATION

This block displays the address and links to maps showing directions
if the latitude and longitude of the workshop have been set. You
can use https://www.latlong.net/ to find the lat/long of an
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

<h3 id="where">WHERE</h3>
<p id="where">
  <strong>In person:</strong>
  {{page.address}}.
  Follow the instructions below to get to the course venue:
  <a href="//www.openstreetmap.org/?mlat={{page.latitude}}&mlon={{page.longitude}}&zoom=16">OpenStreetMap</a>
  or
  <a href="//maps.google.com/maps?q={{page.latitude}},{{page.longitude}}">Google Maps</a>.
  {% if page.what3words %}
    What3Words location:
    <a href="https://what3words.com/{{page.what3words}}">///{{page.what3words}}</a>.
  {%endif %}
</p>
<p id="where">
  <strong>Online participants:</strong> For online participants, a link to the virtual meeting will be provided before the course starts.
</p>
{% endif %}

{% comment %}
DATE

This block displays the date and links to Google Calendar.
{% endcomment %}
{% if page.humandate %}

<h3 id="when">WHEN</h3>
<p id="when">
  {{page.humandate}}; {{page.humantime}}
  {% include workshop_calendar.html %}
</p>
{% endif %}

{% comment %}
SPECIAL REQUIREMENTS

Modify the block below if there are any special requirements.
{% endcomment %}

<h3 id="requirements">PREREQUISITES</h3>
<p id="requirements">
  Previous experience with cloud computing or cloud-native formats is not required.
  However, the course will be taught in Python, and participants are expected to have good familiarity with the language (loops, functions, use of NumPy and xarray libraries). Participants should also be comfortable using a command-line terminal and have prior experience with scientific data analysis and traditional formats such as NetCDF or GRIB.
</p>

<h3 id="requirements-presencial">REQUIREMENTS: IN-PERSON PARTICIPANTS</h3>

<div class="alert" style="background-color: #e7f3fe; border-color: #b3d9ff; color: #003366;">
  <p><strong>
    Participants must bring a laptop with internet access.
    All setup required for the course will be carried out in a cloud environment, so no specific software needs to be installed locally.
  </strong></p>

  <p>During the course, we will use the computational services and resources provided by <a href="https://www.jasmin.ac.uk/">JASMIN</a>. JASMIN is the UK system that provides computing resources for data analysis in environmental sciences.</p>

  <p><strong>JASMIN ACCOUNT CREATION:</strong> You received an email with instructions to create a JASMIN account on <strong>the 21st and the 24th of August</strong>. It is <strong>essential</strong> that you complete this setup before the beginning of the course.</p>

  <p><strong>SETUP MATERIAL:</strong> We have prepared setup material with instructions for configuring the environment on your own machines after the course: <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/</a>. It includes instructions for Windows, Linux, and macOS. Please note that, during the course, in-person participants should use JASMIN, as this will facilitate the learning process and help instructors provide support with any potential issues.</p>

  <p><strong>INTRODUCTORY MATERIAL:</strong> The <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">setup</a> material also includes introductory content on:</p>
  <ul>
    <li>Introduction to the shell (for running simple commands in the terminal);</li>
    <li>Version control with Git;</li>
    <li>How to work with multidimensional files in Python (using xarray).</li>
  </ul>
  <p>We highly recommend that in-person participants read this material before the course to align their prior knowledge and allow everyone to make the most of the workshop.</p>

  <p><strong>SETUP SUPPORT SESSIONS:</strong> We will hold three online sessions to assist participants in setting up their environments. For in-person participants, since they will be using JASMIN during the course, these sessions will focus on helping them configure their local environments to work with the course material after the activities conclude. During these sessions, we will provide a brief introduction to the course, demonstrate the installation process, and be available to help troubleshoot any issues. Please refer to the <a href="#setup-support-sessions">SETUP SUPPORT SESSIONS</a> section in the requirements for online participantes for more information.</p>

  <p><strong>PRE-COURSE QUESTIONNAIRE:</strong> Before the workshop, we would like to better understand your familiarity with the topics to be covered so that we can adapt the content and the time dedicated to each topic, making the workshop more suitable for participants' needs. The questionnaire also includes practical questions about course organization, such as dietary restrictions during the event and consent for photography and image use. We have therefore prepared this questionnaire: <a href="https://forms.gle/DJf1WaMkb1RaukpZ7">https://forms.gle/DJf1WaMkb1RaukpZ7</a>. Please complete it by <strong>21 August</strong>.</p>

  <p><strong>PRACTICAL INFORMATION:</strong> We have prepared a <a href="https://drive.google.com/file/d/1YkMUhLZBoijxyFzA2qSbfOVMA-YLdhXZ/view?usp=drive_link"><strong>welcome document</strong></a> for all in-person participants, with information about the course, logistics, transport, meals, hotels, and other important guidance. Please read this document carefully before the course begins.</p>
</div>

<h3 id="requirements-online">REQUIREMENTS: ONLINE PARTICIPANTS</h3>

<div class="alert" style="background-color: #e7f3fe; border-color: #b3d9ff; color: #003366;">
  <p>
    <strong>Online participants will use their own computers throughout the course. They must install the tools described in the setup material in advance and ensure a stable internet connection.</strong>
  </p>
  <p><strong>MINIMUM SPECIFICATIONS:</strong> To ensure a good course experience, we recommend that online participants use a computer with at least an Intel Core i5 processor (or equivalent) with 8 cores, 16 GB of RAM (32 GB recommended for larger datasets), and approximately 35 GB of available storage.</p>
  <p><strong>SETUP MATERIAL:</strong> The setup material is available at <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/</a>. It contains instructions for Windows, Linux, and macOS, including Python installation, example dataset downloads, and installation verification. You should begin the course (<strong>01 September, at 9:00 AM</strong>) with your local environment configured and tested and the example datasets downloaded.</p>

  <p><strong>INTRODUCTORY MATERIAL:</strong> The <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">setup</a> material also includes introductory content on:</p>

  <ul>
    <li>Introduction to the shell (for running simple commands in the terminal);</li>
    <li>Version control with Git;</li>
    <li>How to work with multidimensional files in Python (using xarray).</li>
  </ul>

  <p>We highly recommend that online participants read this introductory material before the course to align their prior knowledge and allow everyone to make the most of the workshop.</p>

  <p id="setup-support-sessions"><strong>SETUP SUPPORT SESSIONS:</strong> Three online sessions will be held to assist participants with configuring their environment. During these sessions, we will provide a brief introduction to the course, demonstrate the installation process, and be available to help resolve any issues.</p>

  <ul>
    <li><strong>14 August, from 10:00 AM to 11:00 AM</strong><br>
    <a href="https://drive.google.com/file/d/1a92qn-3YSoV2W9uMaXUyWqYyyo1qrl2Q/view?usp=sharing">RECORDING LINK</a><br>
    <a href="https://drive.google.com/file/d/13ocbEIGaGix7nXLsDhpsBbc60GrDBqg3/view?usp=sharing">SLIDES LINK</a>
    </li>

    <li><strong>19 August, from 1:00 PM to 2:00 PM</strong><br>
    <a href="https://drive.google.com/file/d/1tWUje4nac1ww-2BBve-LfNK2OYslmnJs/view?usp=sharing">RECORDING LINK</a><br>
    <a href="https://drive.google.com/file/d/13ocbEIGaGix7nXLsDhpsBbc60GrDBqg3/view?usp=sharing">SLIDES LINK</a>
    </li>

    <li><strong>28 August, from 9:00 AM to 10:00 AM</strong><br>
    <a href="https://drive.google.com/file/d/1WqK7OxzJpBbKKo0BvlLddyojdGJhlKcr/view?usp=sharing">RECORDING LINK</a><br>
    <a href="https://drive.google.com/file/d/13ocbEIGaGix7nXLsDhpsBbc60GrDBqg3/view?usp=sharing">SLIDES LINK</a>
  </ul>

  <p>The Meeting ID and Passcode information for these sessions has already been sent to participants. The sessions are optional, and participants may attend whichever session is most convenient.</p>

  <p><strong>PRE-COURSE QUESTIONNAIRE:</strong> Before the workshop, we would like to better understand your familiarity with the topics to be covered so that we can adapt the content and the time dedicated to each topic, making the workshop more suitable for participants' needs. The questionnaire also includes practical questions about course organization, such as consent for photography and image use. We have therefore prepared this questionnaire: <a href="https://forms.gle/DJf1WaMkb1RaukpZ7">https://forms.gle/DJf1WaMkb1RaukpZ7</a>. Please complete it by <strong>21 August</strong>.</p>

</div>

{% comment %}
CONTACT EMAIL ADDRESS

Display the contact email address set in the configuration file.
{% endcomment %}

<h3 id="setup-online">NOTE FOR ONLINE PARTICIPANTS</h3>
<p>
  We would like to be transparent about the course format.
  <br>
  Since the in-person activities will involve substantial interaction, exercises, and individual support, we unfortunately cannot provide the same level of real-time assistance to remote participants.
  <br>
  Even so, we will do our best to include online participants in all activities. I will do extensive live coding during the course, explaining each development step, and will make every effort to answer questions live. However, I may not be able to answer online questions during the course, especially if many questions arise simultaneously.
  <br>
  We will also be available before the course, during the setup sessions, and after the course to help online participants whenever possible. Our goal is for everyone to follow the content and make the most of the experience.
</p>

<h3 id="registration">REGISTRATION</h3>
<p id="registration" style="color: red;">
  <strong>REGISTRATION CLOSED ON 3 JULY.</strong>
</p>
<p id="registration" style="color: red;">
  Participants were selected based on their institution, availability, and candidate profile, with the aim of ensuring diversity, inclusion, and the best possible use of the course. Selected participants received a confirmation email on 17 July.
</p>

<h3 id="contact-email">CONTACT</h3>
<p id="contact">
  Please send an email to
  {% if page.email %}
  {% for email in page.email %}
  {% if forloop.last and page.email.size > 1 %}
  or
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
  for more information.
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

<h2 id="schedule">Schedule</h2>

{% if site.carpentry == "swc" %}
{% include swc/schedule-en.html %}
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
The material to be taught in this workshop is being piloted and a precise schedule has not yet been established. The workshop will include regular breaks. Please <a href="mailto:{{page.email}}">contact the workshop organizers</a> if you would like more information about the planned schedule.
{% endif %}

<hr/>

<section class="course-faq" aria-labelledby="faq-title">
  <h3 id="faq-title">FREQUENTLY ASKED QUESTIONS</h3>
  <p class="course-faq__intro">
    Find quick answers here about participation, preparation, and how the course will run.
  </p>

  <details>
    <summary>Do I need experience with cloud computing to follow the course?</summary>
    <div class="course-faq__answer">
      <p>
        No. The course will introduce the concepts of cloud computing and cloud-native
        formats from the beginning. However, we recommend familiarity with Python,
        especially functions, loops, NumPy, and xarray, as well as basic experience
        using the terminal and working with scientific data in formats such as NetCDF
        or GRIB.
      </p>
    </div>
  </details>

  <details>
    <summary>What language will be used during the course?</summary>
    <div class="course-faq__answer">
      <p>
        Approximately 95% of the course will be taught in Portuguese, including the
        lectures, explanations, demonstrations, and most discussions with participants.
      </p>

      <p>
        On the third day, we will have a special session of approximately one hour with
        presentations from professionals at UK institutions who have experience using
        Zarr and other technologies related to cloud-native data. These presentations
        will be delivered in English.
      </p>

      <p>
        All course materials are written in English. This decision was made because the
        materials will be open and reused in future editions of the course, including
        activities aimed at the UK and European communities.
      </p>

      <p>
        Therefore, fluency in English is not required to follow most of the course, but
        familiarity with reading technical documentation in English is recommended.
      </p>
    </div>
  </details>

  <details>
    <summary>What is the difference between in-person and online participation?</summary>
    <div class="course-faq__answer">
      <p>
        In-person participants will take part in the activities at INPO in Rio de
        Janeiro and will use JASMIN computing resources during the course. Online
        participants will follow the course remotely via Zoom and will use their own
        computers, with their environment configured in advance according to the setup
        instructions provided.
      </p>

      <p>
        The content presented will be the same for both participation formats. However,
        because the course will include many practical activities, live coding, and
        direct interaction with participants attending in person, the experience and
        level of support available to online participants will be different.
      </p>
    </div>
  </details>

  <details>
    <summary>How will online participation work during the course?</summary>
    <div class="course-faq__answer">
      <p>
        Online participants will follow the course live via Zoom during all three days.
        A significant part of the course will be delivered through live coding, allowing
        participants to follow the examples, commands, and workflows demonstrated by the
        instructor step by step.
      </p>

      <p>
        We would, however, like to be transparent about the format. Because the in-person
        activities will involve considerable interaction, exercises, and individual
        support, unfortunately we will not be able to provide online participants with
        the same level of real-time support available to those attending in person.
      </p>

      <p>
        Questions can be submitted through the Zoom chat and through a collaborative
        document that will be used during the course. We will do our best to answer
        questions from online participants, but depending on the number of questions
        and the in-person activities taking place, some questions may not be answered
        immediately during the session.
      </p>

      <p>
        We will also provide support before the course through the environment setup
        sessions, and we intend to maintain a communication channel after the course so
        that participants can continue sharing questions and experiences.
      </p>
    </div>
  </details>

  <details>
    <summary>Do I need to install any software before the course?</summary>
    <div class="course-faq__answer">
      <p>
        It depends on how you are participating. In-person participants will mainly work
        on JASMIN during the course and will need to create their account by following
        the instructions sent by email.
      </p>

      <p>
        Online participants will use their own computers and therefore need to configure
        and test their local environment in advance by following the
        <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">setup materials</a>,
        as well as downloading the example datasets before the first day of the course.
      </p>
    </div>
  </details>

  <details>
    <summary>What should I study to prepare for the course?</summary>
    <div class="course-faq__answer">
      <p>
        We recommend reviewing the introductory material on the shell, Git, and working
        with multidimensional data using xarray, available in the
        <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">course preparation materials</a>.
      </p>

      <p>
        We will also hold optional online support sessions to help participants configure
        their environment. During these sessions, we will demonstrate the installation
        process and will be available to help resolve any issues before the course begins.
      </p>
    </div>
  </details>

  <details>
    <summary>Was the course material developed specifically for this training course?</summary>
    <div class="course-faq__answer">
      <p>
        Yes. All teaching materials were developed specifically for this course,
        including the theoretical explanations, examples, notebooks, exercises, and
        practical activities.
      </p>

      <p>
        The content has been organised to progressively introduce concepts and tools
        related to cloud-native architectures and modern formats for geoscientific data,
        combining theoretical foundations with practical examples.
      </p>
    </div>
  </details>

  <details>
    <summary>Where can I find the course materials, notebooks, and datasets?</summary>
    <div class="course-faq__answer">
      <p>
        All course materials will be made openly and freely available on a dedicated
        GitHub page. This includes presentations, notebooks, examples, code, exercises,
        and, whenever possible, the datasets used during the activities.
      </p>

      <p>
        The link to the materials will be shared with participants before the course
        begins and will remain available after the course has finished.
      </p>
    </div>
  </details>

  <details>
    <summary>Will the course be recorded? Will recordings be available afterwards?</summary>
    <div class="course-faq__answer">
      <p>
        Unfortunately, the course will not be recorded. Recording the sessions would
        significantly increase the complexity and logistics involved in running the
        course, particularly for the instructor, who will be focused on delivering the
        content, live coding, and supporting participants.
      </p>

      <p>
        However, all materials used during the course will be made openly and freely
        available. Participants will therefore be able to access and reuse the notebooks,
        examples, exercises, code, and datasets used during the activities after the
        course.
      </p>
    </div>
  </details>

  <details>
    <summary>How will communication work before, during, and after the course?</summary>
    <div class="course-faq__answer">
      <p>
        <strong>Before the course:</strong> communication will take place primarily by
        email, using the contact details provided on this page. Important information
        about preparation, access to the course, and any updates will be sent through
        this channel.
      </p>

      <p>
        <strong>During the course:</strong> for online participants, communication will
        mainly take place through Zoom and the platform's chat. We will also have an
        editable collaborative document that participants and the instructor can use to
        share questions, comments, links, references, and other useful information
        throughout the course.
      </p>

      <p>
        <strong>After the course:</strong> we intend to create a permanent communication
        space, possibly through an email group or a Slack channel. The aim is to allow
        participants to continue exchanging experiences, questions, materials, and
        examples of how they are using the technologies introduced during the course.
      </p>

      <p>
        We also intend to invite professionals and researchers from the United Kingdom
        to participate in this space, helping to strengthen links between the Brazilian
        and UK communities working with geoscientific data and cloud-native technologies.
        Further details about this initiative will be provided during the course.
      </p>
    </div>
  </details>
</section>


<h3 id="image-use">IMAGE USE</h3>
<p id="image-use">Photos and other records of activities may be taken during the course.</p>
<p>These images may be used to publicize and document the course institutionally, including in reports, websites, social media, and presentations.</p>

<h3 id="accessibility">ACCESSIBILITY</h3>
<p id="accessibility">
  We are committed to making this course accessible to everyone.
</p>
<p>We are dedicated to providing a positive and accessible learning environment for everyone.
  We do not require participants to provide documentation of disabilities or disclose any unnecessary personal information.
  However, we want to help create an inclusive and accessible experience for all participants.
  We encourage you to share any information that may be helpful for making your Carpentries experience accessible.
</p>

<h3 id="roles">THE CARPENTRIES</h3>
<p id="roles">
  <a href="https://carpentries.org">The Carpentries</a> project comprises a community of instructors, helpers, maintainers, and others. Each of these roles has specific responsibilities to ensure the course is a positive experience for all participants.
</p>
<p id="roles">
  To learn more about course roles (who will do what), see
  <a href="https://carpentries.org/workshop_faq/#what-are-the-roles-of-everyone-participating-in-a-workshop">our Workshop FAQ</a>.
</p>

{% comment%}
CODE OF CONDUCT
{% endcomment %}

<h3 id="code-of-conduct">CODE OF CONDUCT</h3>

<p>
All participants in Carpentries activities must follow the <a href="https://docs.carpentries.org/policies/coc/">Code of Conduct</a>. This document also describes how to report an incident, if necessary.
</p>

<p class="text-center">
  <a href="https://goo.gl/forms/KoUfO53Za3apOuOK2">
    <button type="button" class="btn btn-info">Report Incident</button>
  </a>
</p>
<hr/>
