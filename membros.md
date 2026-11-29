---
layout: page
title: Membros
permalink: /membros/
---

{% assign lista = site.membros | sort: "nome" %}
{% for m in lista %}
- **{{ m.nome }}** ({{ m.curso }}) · [@{{ m.github }}](https://github.com/{{ m.github }})  
  {{ m.content | strip_html | strip }}
{% endfor %}

Quer entrar na lista? Veja as instruções no [README do repositório](https://github.com/ufos-fatec/ufos-fatec.github.io#entre-na-lista-de-membros).
