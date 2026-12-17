---
permalink: /
redirect_from: 
  - /about/
  - /about.html
title: "About me"
---

<div style="text-align: justify;" markdown="1">

Hello there. I'm Davide, a B.Sc. graduate in Computer and Automation Engineering. I'm a 23-year-old computer, music and motor enthusiast, looking for innovations and experiences.


## Education

- M.Sc. student in Telecommunications and Internet Technologies Engineering curriculum Cyber Security, Polytechnic of Bari
- B.Sc. graduate in Computer and Automation Engineering, Polytechnic of Bari.
- Industrial Technical Diploma in Computer Science and Telecommunications, I.I.S.S "E. Majorana" Martina Franca (TA).


## Projects

{% assign progetti = site.projects | sort: 'order' | reverse %}
{% for progetto in progetti %}

### [{{ progetto.title }}]({{ progetto.url | relative_url }})

{{ progetto.excerpt | strip_html }}

{% if progetto.link %}[🔗 Vai al progetto]({{ progetto.link }}){:target="_blank"}{% endif %}

{% endfor %}

## Certifications 

- Cyber Security 101 Learning Path, provided by Try Hack Me
- Pre Security Learning Path, provided by Try Hack Me
- MATLAB Onramp, provided by MathWorks
- Introduction to Cybersecurity, provided by Cisco Networking Academy

## [Curriculum Vitae] (/files/davideverditto_cv.pdf){:target="_blank"}

</div>
