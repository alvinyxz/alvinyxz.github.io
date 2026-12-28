---
title: Research
permalink: /research
description: Alvin Zhou's research on generative AI, computational social science, and strategic communication.
---
<div class="page prose" markdown="1">

# Research

I study generative AI, computational social science, and strategic communication. My earlier work developed computational strategic communication as a research area, and my current work examines how AI enters the communication ecosystem and affects organizations, individuals, and platforms differently. My work treats generative AI as a technology that joins an existing ecology of messages, organizations, and publics and rearranges the advantages already distributed there, privileging certain messages, benefiting certain organizations, and reshaping what individuals encounter. I study these dynamics with computational methods and causal inference, extending an earlier agenda on information, communication, and organizations, and I also use AI itself as a method alongside these tools.

Much of this rearrangement plays out in strategic communication, where campaigns, brands, advocacy groups, and government communicators now distribute their messages through the same systems that decide which messages circulate. I ask where those advantages come from and what they mean for prosocial outcomes. This same sociological perspective on communication runs through my earlier work on stakeholder engagement and public relationships as pathways through which organizations change their network ecologies.

My understanding of "strategic communication" is broad. Advertising and public relations are a big part of it, but I also treat many topics that usually fall under organizational communication (internal communication, crowdsourcing, small groups), health communication (message appeals, persuasion, PSAs), marketing communication (customer reviews, crisis management, brand identity), and political communication (audience analytics, government communication, information manipulation) as parts of strategic communication.

My work has appeared in general communication journals (*New Media & Society*, *Journal of Communication*, *Journal of Computer-Mediated Communication*, and *Mass Communication and Society*), field-top journals (*Journal of Public Relations Research*, *Journal of Advertising*, *Political Communication*, and *Management Communication Quarterly*), and computer science proceedings (CSCW).

I enjoy working with students and collaborators who bring solid project management and programming skills, test big ideas with social-theoretical or applied stakes, and appreciate intuitive and clever research designs.

</div>

{% comment %} Cards come from _data/papers.yml; the section stays hidden until it has papers. {% endcomment %}
{% if site.data.papers and site.data.papers.size > 0 %}
<section class="papers">
  <h2>Selected Papers</h2>
  <p class="papers-note">See my <a href="https://z.umn.edu/Alvin_CV">CV</a> or <a href="https://scholar.google.com/citations?user=_gHXwrsAAAAJ">Google Scholar</a> for the full list.</p>
  <div class="paper-grid">
  {% for p in site.data.papers %}
    <a class="paper" href="{{ p.url }}">
      <img src="{{ '/assets/papers/' | append: p.image | relative_url }}" alt="{{ p.alt | escape }}" loading="lazy">
      <span class="paper-title">{{ p.title }}</span>
      <span class="paper-venue"><em>{{ p.venue }}</em>, {{ p.year }}</span>
    </a>
  {% endfor %}
  </div>
</section>
{% endif %}
