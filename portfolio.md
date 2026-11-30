
---
layout: main
title: "My work"
hero: "Portfolio"
---

<section class="portfolio-group">
    {% include portfolio_section_title.html title="Film" subheading="I love the collaboration, storytelling and experience of film.  Below are some projects I've had the privilege of being a part of." %}

    {% include portfolio_item.html youtube_id="zq0tRzwnsWM" caption="True Story - Spiva 48 Film"  description="This is a short film created with a team for a 48 hour film competition.  I filmed and edited the piece along with sound design and music supervising" %}

    {% include portfolio_item.html youtube_id="051c3k87yAk" caption="Bubblegum Baby - Music Video"  description="This is a music video I assisted with.  I helped film so of the band's scenes and created all the VFX.  Particularly I'm proud of the fire breathing shot as original plate was just a stick in the actors hand.  I filmed and composited the flaming end and the fire blowing." %}

</section>
<section class="portfolio-group">
    {% include portfolio_section_title.html title="Interaction Design" subheading="Being able to make the viewer a part of the story has always been an interest of mine.  Allowing the story to change and evolve from user interaction creates more meaningful interactions and memories." %}

    {% capture cables %}
        <iframe style="width:100%;height:100%;border:0px;" allow="autoplay; camera; microphone" src="https://cables.gl/view/79tX1y"></iframe>
    {% endcapture %}
    
    {% include portfolio_item.html embed=cables caption="Clock - Cablesgl"  description="This is a simple functioning clock.  It was designed using Cables.gl and tells the current time based on your computer clock." %}

    {% capture cables %}
    <iframe style="width:100%;height:100%;border:0px;" allow="autoplay; camera; microphone" src="https://cables.gl/view/zHZgxv"></iframe>
    {% endcapture %}

    {% include portfolio_item.html embed=cables caption="Color Theory - Cables"  description="This simple design allows the middle color to be clicked.  It will cycle through the primary colors." %}
</section>
<section class="portfolio-group">

    {% include portfolio_section_title.html title="Photography" subheading="Telling a story through just a moment captured in time is one of my most fulfilling experiences." %}

    {% capture flickr %}
    <a data-flickr-embed="true" href="https://www.flickr.com/photos/125023738@N06/14145946298/" title="IMG_3969"><img src="https://live.staticflickr.com/2895/14145946298_d4d221b3bf_b.jpg" width="1024" height="683" alt="IMG_3969"/></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>
    {% endcapture %}

    {% include portfolio_item.html embed=flickr caption="Waiting for the rain to stop"  description="Shot on a trip to Belize with students studying the biomes.  Rain was a regular occurrence and forced the students to take a break and just appreciate being there." %}
</section>
