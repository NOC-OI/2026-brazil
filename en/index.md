---
layout: workshop # DON'T CHANGE THIS.
# More detailed instructions (including how to fill these variables for an
# online workshop) are available at
# https://carpentries.github.io/workshop-template/customization/index.html
permalink: /en/
title: "Cloud-Native Architectures and Modern Data Formats for Operational Oceanography, Climate, and Meteorology at Multi-Terabyte Scale."
venue: "Instituto Nacional de Pesquisas Oceanicas"
address: "R. Aloisio Teixeira, 278 - Cidade Universitaria, Rio de Janeiro"
country: "br"
language: "en"
latitude: "-22.865114561680915"
longitude: "-43.218304437130094"
humandate: "September 1-3, 2026"
humantime: "9:00 - 17:30 UTC-3"
startdate: 2026-09-01
enddate: 2026-09-03
instructor: ["Tobias Ferreira"]
instructor_linkedin: https://www.linkedin.com/in/soutobias
instructor_orcid: https://orcid.org/0000-0002-0888-9751
instructor_github: https://github.com/soutobias
instructor_lattes: http://lattes.cnpq.br/5294568191987804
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

<h3 id="about-this-workshop">ABOUT THIS COURSE</h3>
<p id="about-this-workshop">
  This course covers the complete workflow for modernizing n-dimensional scientific data used in oceanography, climate, and meteorology.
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


<p id="requirements">
  Participants must <strong>bring a laptop with internet access</strong>.
  All the required setup for the course will be carried out in a cloud environment, so there is no need to install specific software locally.
</p>


<div class="alert" style="background-color: #e7f3fe; border-color: #b3d9ff; color: #003366;">
  <h4><strong>Important Information for In-Person Participants</strong></h4>

  <p>During the course, we will use the computational services and resources provided by <a href="https://www.jasmin.ac.uk/">JASMIN</a>. JASMIN is the UK system that provides computing resources for data analysis in environmental sciences.</p>

  <p><strong>JASMIN Account Creation:</strong> You will receive an email with instructions to create a JASMIN account by <strong>21 August</strong>. It is <strong>essential</strong> that you complete this setup before the beginning of the course.</p>

  <p><strong>Setup Material:</strong> We have prepared setup material with instructions for configuring the environment on your own machines after the course: <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/</a>. It includes instructions for Windows, Linux, and macOS. Please note that, during the course, in-person participants should use JASMIN, as this will facilitate the learning process and help instructors provide support with any potential issues.</p>

  <p><strong>Introductory Material:</strong> The <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">setup</a> material also includes introductory content on:</p>
  <ul>
    <li>Introduction to the shell (for running simple commands in the terminal);</li>
    <li>Version control with Git;</li>
    <li>How to work with multidimensional files in Python (using xarray).</li>
  </ul>
  <p>We highly recommend that in-person participants read this material before the course to align their prior knowledge and allow everyone to make the most of the workshop.</p>

  <p><strong>Requirement for the Course Day:</strong> You should arrive on the course day (<strong>01 September, at 9:00 AM</strong>) with your JASMIN account already created and tested. As mentioned previously, instructions for creating this account will be sent by 21 August.</p>

  <p><strong>Pre-course Questionnaire:</strong> Before the workshop, we would like to better understand your level of familiarity with the topics that will be covered, so that we can adapt the content and the time dedicated to each topic, making the workshop more suitable for participants' needs. For this purpose, we have prepared this questionnaire: <a href="https://forms.gle/DJf1WaMkb1RaukpZ7">https://forms.gle/DJf1WaMkb1RaukpZ7</a>. Please complete the questionnaire before the start of the course.</p>

  <p><strong>Practical Information:</strong> The course will take place at INPO, at the address described <a href="#where">here</a>. INPO provides free on-site parking. For accommodation suggestions, please refer to the <a href="/hotels/">Hotel suggestions</a> page.</p>
</div>

<h3 id="requirements-online">REQUIREMENTS: ONLINE PARTICIPANTS</h3>

<p id="requirements">
  Online participants will use their own computers throughout the course. They will need to install the tools described in the setup material in advance and ensure a stable internet connection. To support this process, setup support sessions will be held before the start of the course. A computer with at least an Intel Core i5 processor (or equivalent) with 8 cores, 16 GB of RAM (32 GB recommended for working with larger datasets), and approximately 35 GB of available storage is recommended.
</p>

<div class="alert" style="background-color: #e7f3fe; border-color: #b3d9ff; color: #003366;">
  <h4><strong>Important Information for Online Participants</strong></h4>

  <p><strong>Setup Material:</strong> The setup material is available at <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/</a>. It contains instructions for Windows, Linux, and macOS, including Python installation, example dataset downloads, and installation verification.</p>

  <p><strong>Introductory Material:</strong> The <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">setup</a> material also includes introductory content on:</p>

  <ul>
    <li>Introduction to the shell (for running simple commands in the terminal);</li>
    <li>Version control with Git;</li>
    <li>How to work with multidimensional files in Python (using xarray).</li>
  </ul>

  <p>We highly recommend that participants read this material before the course to align their prior knowledge and allow everyone to make the most of the workshop.</p>

  <p><strong>Setup Support Sessions:</strong> Three online sessions will be held to assist participants with configuring their environment. During these sessions, we will provide a brief introduction to the course, demonstrate the installation process, and be available to help resolve any issues.</p>

  <ul>
    <li><strong>13 August, from 10:00 AM to 11:00 AM</strong><br>
    <a href="https://noc-ac-uk.zoom.us/j/4137492532?pwd=21kpCp2gYaFLJyXJVuQLnbtcr0jy4B.1&omn=81759412161">Session link</a></li>

    <li><strong>19 August, from 1:00 PM to 2:00 PM</strong><br>
    <a href="https://noc-ac-uk.zoom.us/j/4137492532?pwd=21kpCp2gYaFLJyXJVuQLnbtcr0jy4B.1&omn=86322526726">Session link</a></li>

    <li><strong>28 August, from 9:00 AM to 10:00 AM</strong><br>
    <a href="https://noc-ac-uk.zoom.us/j/4137492532?pwd=21kpCp2gYaFLJyXJVuQLnbtcr0jy4B.1&omn=89910997456">Session link</a></li>
  </ul>

  <p><strong>The Meeting ID and Passcode information for these sessions has already been sent to participants.</strong></p>

  <p>The sessions are optional, and participants may attend whichever session is most convenient.</p>

  <p><strong>Requirement for the Course Day:</strong> You should start the course (<strong>01 September, at 9:00 AM</strong>) with your local environment configured and the example datasets downloaded.</p>

  <p><strong>Pre-course Questionnaire:</strong> Before the workshop, we would like to better understand your level of familiarity with the topics that will be covered, so that we can adapt the content and the time dedicated to each topic, making the workshop more suitable for participants' needs. For this purpose, we have prepared this questionnaire: <a href="https://forms.gle/DJf1WaMkb1RaukpZ7">https://forms.gle/DJf1WaMkb1RaukpZ7</a>. Please complete the questionnaire before the start of the course.</p>

</div>

{% comment %}
CONTACT EMAIL ADDRESS

Display the contact email address set in the configuration file.
{% endcomment %}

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


<h3 id="roles">THE CARPENTRIES</h3>
<p id="roles">
  <strong><a href="https://carpentries.org">The Carpentries</a></strong> is a project that includes a community of instructors, helpers, maintainers, and others. Each of these roles has specific responsibilities to ensure the workshop is a positive experience for all participants.
  </p>
<p id="roles">
  To learn more about workshop roles (who will do what), see
  <a href="https://carpentries.org/workshop_faq/#what-are-the-roles-of-everyone-participating-in-a-workshop">our Workshop FAQ</a>.
</p>

{% comment %}
ACCESSIBILITY

Modify the block below if there are any barriers to accessibility or
special instructions.
{% endcomment %}

<h3 id="accessibility">ACCESSIBILITY</h3>
<p id="accessibility">
  We are committed to making this course accessible to everyone.
</p>
<p>We are dedicated to providing a positive and accessible learning environment for everyone.
  We do not require participants to provide documentation of disabilities or disclose any unnecessary personal information.
  However, we want to help create an inclusive and accessible experience for all participants.
  We encourage you to share any information that may be helpful for making your Carpentries experience accessible.
</p>

<hr/>

{% comment %}
Collaborative Notes

If you want to use an Etherpad, go to

https://pad.carpentries.org/YYYY-MM-DD-site

where 'YYYY-MM-DD-site' is the identifier for your workshop,
e.g., '2015-06-10-esu'.

Note we also have a CodiMD (the open-source version of HackMD)
available at https://codimd.carpentries.org
{% endcomment %}
{% if page.collaborative_notes %}

<h2 id="collaborative_notes">Collaborative Notes</h2>

<p>
We will use this <a href="{{ page.collaborative_notes }}">collaborative document</a> for chatting, taking notes, and sharing URLs and bits of code.
</p>
<hr/>
{% endif %}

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

{% comment %}
SETUP

Delete irrelevant sections from the setup instructions. Each
section is inside a 'div' without any classes to make the beginning
and end easier to find.

This is the other place where people frequently make mistakes, so
please preview your site before committing, and make sure to run
'tools/check' as well.
{% endcomment %}
<h3 id="setup">SETUP</h3>

<p>
  For in-person participants, it is not necessary to install any specific software locally, as all the required setup for the course will be carried out in a cloud environment. However, participants must <strong>bring a laptop with internet access</strong>. They must also complete the initial setup for accessing their JASMIN account before the start of the course. More information about creating a JASMIN account will be sent by email by August 21.
</p>
<p>
  For online participants, it will be necessary to install some development tools in advance, as well as ensure a stable internet connection. The setup materials are available at this link: <a href="https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/">https://noc-oi.github.io/prep-work-cloud-native-geoscience-course/</a>.
  To ensure that everyone is prepared, we will hold <strong>three setup sessions before the start of the course</strong>, as described <a href="#important-information-for-online-participants">here</a>. During these sessions, we will be available to guide the installation process and help resolve any issues.
</p>

<h3 id="setup-online">NOTE FOR ONLINE PARTICIPANTS</h3>
<p>
  We would like to be transparent about the course format.
  <br>
  Since the in-person sessions will involve a high level of interaction, hands-on exercises, and one-on-one support, we unfortunately will not be able to provide the same level of real-time assistance to participants attending remotely.
  <br>
  That said, we will do our best to include online participants throughout all course activities. I will be doing extensive live coding during the course, explaining each step of the development process, and I will make every effort to answer questions live. However, I may not be able to respond to online questions, especially if there are many questions at once.
  <br>
  In addition, I will also be available before the course during the setup sessions, and after the course, to help online participants whenever possible.
</p>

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

<hr/>
