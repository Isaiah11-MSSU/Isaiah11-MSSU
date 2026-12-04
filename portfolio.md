---
layout: main
title: "My work"
hero: "Portfolio"
---


<section class="portfolio-group">

    {% include portfolio_section_title.html title="Design" subheading="I love communicating a message through designs." %}

    {% capture Clock %}
    <iframe style="border: 1px solid rgba(0, 0, 0, 0.1);" width="800" height="450" src="https://embed.figma.com/proto/4i2BOvAz9Gl3wQqWtT2Uha/This-is-your-Chance?node-id=31-94&embed-host=share" allowfullscreen></iframe>
    {% endcapture %}

    {% include portfolio_item.html embed=clock caption="Clock in Figma"  description="I created and designed an animated clock in figma." %}

     {% capture Brand %}
    <iframe style="border: 1px solid rgba(0, 0, 0, 0.1);" width="800" height="450" src="https://embed.figma.com/design/wkZoG5IeehvZV7VncGEcJM/Brand-Guidelines-template-Free--Community---Copy-?node-id=6-63&embed-host=share" allowfullscreen></iframe>
    {% endcapture %}

    {% include portfolio_item.html embed=Brand caption="Brand Guide in Figma"  description="I created and designed a brand guide." %}
</section>
