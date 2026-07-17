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

{% comment %}
EVENTBRITE

This block includes the Eventbrite registration widget if
'eventbrite' has been set in the header. You can delete it if you
are not using Eventbrite, or leave it in, since it will not be
displayed if the 'eventbrite' field in the header is not set.
{% endcomment %}
{% if page.eventbrite %}
<strong>Some adblockers block the registration window. If you do not see the
registration box below, please check your adblocker settings.</strong>

<div id="eventbrite-widget-container"></div>
<script src="https://www.eventbrite.com/static/widgets/eb_widgets.js"></script>
<script type="text/javascript">
    window.EBWidgets.createWidget({
        // Required
        widgetType: 'checkout',
        eventId: {{page.eventbrite}},
        iframeContainerId: 'eventbrite-widget-container',
    });
</script>
{% endif %}

<p id="about-this-workshop" style="color: red;">
  <strong>REGISTRATION CLOSED ON JULY 3. SELECTED CANDIDATES HAVE ALREADY BEEN CONTACTED.</strong>
</p>
<p id="about-this-workshop" style="color: red;">
  Participants were selected based on institution, availability, and candidate profile, aiming to support diversity, inclusion, and the best use of the course.
</p>

<h2 id="general">General Information</h2>

{% comment %}
INTRODUCTION

Edit the general explanatory paragraph below if you want to change
the pitch.
{% endcomment %}

<p id="about-this-workshop">
  <strong>ABOUT THIS COURSE:</strong>
  This course covers the complete workflow for modernizing n-dimensional scientific data used in oceanography, climate, and meteorology.
  Participants will learn how to migrate data from traditional formats, such as NetCDF, to cloud-native formats such as Zarr and VirtualiZarr,
  enabling efficient and scalable access to multi-terabyte datasets.
  The course covers the full data pipeline, including object storage strategies,
  data conversion, parallel processing using tools such as Dask,
  and efficient cloud-based data access and visualization.
  By the end of the course, participants will have a practical understanding of how to build modern,
  scalable, and reproducible workflows for analyzing large volumes of environmental data.
</p>

<p id="course-notes">
  <strong>COURSE NOTES:</strong> Course materials, including examples and notebooks, will be available on a page dedicated to this course in the project repository on GitHub. Participants will receive a link to access the material before the course begins.
</p>

<p id="who-can-attend">
  <strong>WHO CAN ATTEND?:</strong>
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

<p id="where">
  <strong>WHERE:</strong>
</p>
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

<p id="when">
  <strong>WHEN:</strong>
  {{page.humandate}}; {{page.humantime}}
  {% include workshop_calendar.html %}
</p>
{% endif %}

{% comment %}
SPECIAL REQUIREMENTS

Modify the block below if there are any special requirements.
{% endcomment %}

<p id="requirements">
  <strong>PREREQUISITES:</strong>
  Previous experience with cloud computing or cloud-native formats is not required.
  However, the course will be taught in Python, and participants are expected to have good familiarity with the language (loops, functions, use of NumPy and xarray libraries). Participants should also be comfortable using a command-line terminal and have prior experience with scientific data analysis and traditional formats such as NetCDF or GRIB.
</p>

<p id="requirements">
  <strong>REQUIREMENTS:</strong>
</p>
<p id="requirements">
  <strong>In person:</strong> Participants must bring a laptop with internet access. All required course setup will be done in a cloud environment, so no specific software installation is required locally.
</p>
<p id="requirements">
  <strong>Online participants:</strong> Unlike in-person participants, online participants will use their own computers during the course. It will be necessary to install development tools in advance, such as Python, Jupyter, and VS Code (or equivalent), and to ensure a stable internet connection. Detailed instructions will be sent by email before the course begins. To ensure that everyone is ready, we will hold <strong>two setup sessions before the course starts (dates will be announced soon)</strong>. During these sessions, we will be available to guide installation and solve potential issues. Minimum hardware requirements for online participants include: Intel Core i5 CPU or better, with at least 4 cores; 16 GB RAM as a comfortable minimum for data science (32 GB is excellent if you already work with large volumes); and 512 GB or more of storage, ensuring enough room for conda or venv environments, packages, caches, and some local datasets.
</p>


{% comment %}
CONTACT EMAIL ADDRESS

Display the contact email address set in the configuration file.
{% endcomment %}

<p id="contact">
  <strong>REGISTRATION:</strong>
  <strong style="color: red;">REGISTRATION CLOSED.</strong> Participants were selected based on institution, availability, and candidate profile, aiming to support diversity, inclusion, and the best use of the course. Selected participants received a confirmation email on July 17.
</p>

<p id="contact">
  <strong>CONTACT:</strong>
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

<p id="roles">
  <strong>WORKSHOP ROLES:</strong>
  To learn more about workshop roles (who will do what), see
<a href="https://carpentries.org/workshop_faq/#what-are-the-roles-of-everyone-participating-in-a-workshop">our Workshop FAQ</a>.
</p>

<p>
<strong><a href="https://carpentries.org">THE CARPENTRIES:</a></strong> The Carpentries project includes a community of instructors, helpers, maintainers, and others. Each of these roles has specific responsibilities to ensure the workshop is a positive experience for all participants.
</p>

{% comment %}
ACCESSIBILITY

Modify the block below if there are any barriers to accessibility or
special instructions.
{% endcomment %}

<p id="accessibility">
  <strong>ACCESSIBILITY:</strong>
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
<h2 id="setup">Setup</h2>

<p>
  For in-person participants, there is no need to install any specific software locally, as all the required setup for the course will be provided through a cloud-based environment. However, participants are encouraged to bring a laptop with internet access so they can follow along with the hands-on activities.
</p>

<p>
  For online participants, you will need to install several development tools in advance, including Python, Jupyter, and VS Code (or an equivalent editor), and ensure that you have a stable internet connection. Detailed installation instructions will be sent by email before the course begins. To help everyone get ready, we will hold <strong>two setup sessions before the start of the course (dates will be announced soon)</strong>. During these sessions, we will be available to guide you through the installation process and help resolve any technical issues.
</p>

<h2 id="online-note">Note for Online Participants</h2>

<p>
  We would like to be transparent about the course format.
  <br>
  Since the in-person sessions will involve a high level of interaction, hands-on exercises, and one-on-one support, we unfortunately will not be able to provide the same level of real-time assistance to participants attending remotely.
  <br>
  That said, we will do our best to include online participants throughout all course activities. I will be doing extensive live coding during the course, explaining each step of the development process, and I will make every effort to answer questions live. However, I may not be able to respond to every question in real time, especially if there are many questions at once.
  <br>
  In addition, I will also be available before the course during the setup sessions, and after the course, to help online participants whenever possible.
  <br>
  Our goal is for everyone to be able to follow the course content and get the most out of the experience.
</p>

<h2 id="code-of-conduct">Code of Conduct</h2>

<p>
  All participants in Carpentries activities are required to follow the
  <a href="https://docs.carpentries.org/policies/coc/">Code of Conduct</a>.
  This document also explains how to report an incident if necessary.
</p>

<p class="text-center">
  <a href="https://goo.gl/forms/KoUfO53Za3apOuOK2">
    <button type="button" class="btn btn-info">Report an Incident</button>
  </a>
</p>

<hr/>
