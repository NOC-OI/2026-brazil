---
layout: workshop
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
email: ["tobias.ferreira@noc.ac.uk"]
collaborative_notes:
eventbrite:
what3words:
---

{% if site.carpentry == "dc" %}
{% unless site.curriculum == "dc-astronomy" or site.curriculum == "dc-ecology" or site.curriculum == "dc-genomics" or site.curriculum == "dc-geospatial" or site.curriculum == "dc-image" or site.curriculum == "dc-socsci" %}
<div class="alert alert-warning">
This site is configured as a Data Carpentry workshop, but the curriculum type has not been set in <code>_config.yml</code>.
</div>
{% endunless %}
{% endif %}

{% if site.carpentry == "swc" %}
{% unless site.curriculum == "swc-inflammation" or site.curriculum == "swc-gapminder" %}
<div class="alert alert-warning">
This site is configured as a Software Carpentry workshop, but the curriculum type has not been set in <code>_config.yml</code>.
</div>
{% endunless %}
{% endif %}

{% if page.eventbrite %}
<strong>Some ad blockers block the registration window. If you do not see the registration box below, please check your ad blocker settings.</strong>

<div id="eventbrite-widget-container"></div>
<script src="https://www.eventbrite.com/static/widgets/eb_widgets.js"></script>
<script type="text/javascript">
    window.EBWidgets.createWidget({
        widgetType: 'checkout',
        eventId: {{page.eventbrite}},
        iframeContainerId: 'eventbrite-widget-container',
    });
</script>
{% endif %}

<p id="about-this-workshop">
  <strong>REGISTRATION CLOSED. THE LIST OF SELECTED PARTICIPANTS IS EXPECTED TO BE ANNOUNCED BY JULY 17.</strong>
</p>
<p id="about-this-workshop">
  Participants will be selected based on institution, availability, and candidate profile, with the aim of supporting diversity, inclusion, and the best use of the course.
</p>

<h2 id="general">General Information</h2>

<p id="about-this-workshop">
  <strong>About this course:</strong>
  This course covers the complete workflow for modernizing n-dimensional scientific data used in oceanography, climate, and meteorology.
  Participants will learn how to migrate data from traditional formats, such as NetCDF, to cloud-native formats such as Zarr and VirtualiZarr,
  enabling efficient and scalable access to multi-terabyte datasets.
</p>

<p>
  The course covers the full data pipeline, including object storage strategies,
  data conversion, parallel processing with tools such as Dask,
  and efficient cloud-based data access and visualization.
  By the end of the course, participants will have a practical understanding of how to build modern,
  scalable, and reproducible workflows for analyzing large volumes of environmental data.
</p>

<p id="course-notes">
  <strong>Course Notes:</strong> Course materials, including examples and notebooks, will be available on a dedicated page in the project repository on GitHub. Participants will receive a link to access the material before the course begins.
</p>

<p id="who-can-attend">
  <strong>Who can attend?:</strong>
  This course is intended for researchers, data scientists, and engineers who work with oceanography, climate, meteorology, or related data.
  It is especially relevant for people who need to work with large data volumes, from gigabytes to terabytes, and want to modernize their workflows using cloud-native technologies.
  The course is open to participants from different institutions, subject to seat availability.
</p>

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
  <strong>Where:</strong>
  {{page.address}}.
  Follow the directions below to reach the course location:
  <a href="//www.openstreetmap.org/?mlat={{page.latitude}}&mlon={{page.longitude}}&zoom=16">OpenStreetMap</a>
  or
  <a href="//maps.google.com/maps?q={{page.latitude}},{{page.longitude}}">Google Maps</a>.
  {% if page.what3words %}
    What3Words location:
    <a href="https://what3words.com/{{page.what3words}}">///{{page.what3words}}</a>.
  {%endif %}
</p>
{% elsif online == "true_public" %}
<p id="where">
  <strong>Where:</strong>
  online at <a href="{{page.address}}">{{page.address}}</a>.
  If you need a password or other access information, the instructor will send it before the course.
</p>
{% elsif online == "true_private" %}
<p id="where">
  <strong>Where:</strong> This training will be held online.
  The instructors will provide the information needed to join the meeting.
</p>
{% endif %}

{% if page.humandate %}
<p id="when">
  <strong>When:</strong>
  {{page.humandate}}; {{page.humantime}}
  {% include workshop_calendar.html %}
</p>
{% endif %}

<p id="requirements">
  <strong>Prerequisites:</strong>
  Previous experience with cloud computing or cloud-native formats is not required.
  However, the course will be taught in Python, so participants should be comfortable with the language, including loops, functions, and the use of libraries such as NumPy and xarray.
</p>

<p>
  Participants should also be comfortable using a command-line terminal and should have prior experience analyzing scientific data and working with traditional formats such as NetCDF or GRIB.
</p>

<p id="requirements">
  <strong>Requirements:</strong>
  Participants should bring a laptop with internet access. All configuration needed for the course will be done in a cloud environment, so no specific local software installation is required.
</p>

<p id="contact">
  <strong>Registration:</strong>
  To register, please fill out the <a href="https://forms.gle/qUQd3iytZQKPvY3j6" target="_blank">registration form</a> by July 3, 2026. Participants will be selected based on institution, availability, and candidate profile, with the aim of supporting diversity, inclusion, and the best use of the course. Selected participants will receive a confirmation email by July 17, 2026.
</p>

<p id="contact">
  <strong>Contact:</strong>
  Please email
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
  <strong>Workshop Roles:</strong>
  To learn more about workshop roles, see
  <a href="https://carpentries.org/workshop_faq/#what-are-the-roles-of-everyone-participating-in-a-workshop">The Carpentries workshop FAQ</a>.
</p>

<p>
<strong><a href="https://carpentries.org">The Carpentries:</a></strong> The Carpentries project includes a community of instructors, helpers, maintainers, and others. Each role has specific responsibilities to help make the course a positive experience for all participants.
</p>

<p id="accessibility">
  <strong>Accessibility:</strong>
  We are committed to making this course accessible to everyone.
</p>
<p>
  We are dedicated to providing a positive and accessible learning environment for everyone.
  We do not require participants to provide documentation of disabilities or disclose unnecessary personal information.
  However, we want to help create an inclusive and accessible experience for all participants.
  We encourage you to share any information that may be useful for making your Carpentries experience accessible.
</p>

<hr/>

{% if page.collaborative_notes %}
<h2 id="collaborative_notes">Collaborative Notes</h2>

<p>
We will use this <a href="{{ page.collaborative_notes }}">collaborative document</a> for chatting, taking notes, and sharing URLs and bits of code.
</p>
<hr/>
{% endif %}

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

{% if site.pilot %}
The material taught in this course is being piloted and a precise schedule has not yet been established. The course will include regular breaks. Please <a href="mailto:{{page.email}}">contact the course organizers</a> if you would like more information about the planned schedule.
{% endif %}

<hr/>

<h2 id="setup">Setup</h2>

<p>
  To participate in this course, you will need an up-to-date web browser. Any additional setup instructions will be sent to you by email before the course.
</p>

<h2 id="code-of-conduct">Code of Conduct</h2>

<p>
All participants in Carpentries activities must follow the <a href="https://docs.carpentries.org/policies/coc/">Code of Conduct</a>. This document also describes how to report an incident if needed.
</p>

<p class="text-center">
  <a href="https://goo.gl/forms/KoUfO53Za3apOuOK2">
    <button type="button" class="btn btn-info">Report an Incident</button>
  </a>
</p>
<hr/>
