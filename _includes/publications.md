{% assign current_year = site.time | date: "%Y" | plus: 0 %}
{% assign recent_cutoff = current_year | minus: 1 %}
{% assign available_publications = site.data.publications.main | where_exp: "paper", "paper.year <= current_year" %}
{% assign recent_publications = available_publications | where_exp: "paper", "paper.year >= recent_cutoff" %}
{% assign publications_by_year = available_publications | group_by: "year" | sort: "name" | reverse %}
<h2 class="pub-section-title"><span class="i18n-zh">论文</span><span class="i18n-en">Publications</span><small class="pub-total"><span class="i18n-zh">（共<span data-publication-count data-recent-count="{{ recent_publications.size }}" data-total-count="{{ available_publications.size }}">{{ recent_publications.size }}</span>篇）</span><span class="i18n-en">(<span data-publication-count data-recent-count="{{ recent_publications.size }}" data-total-count="{{ available_publications.size }}">{{ recent_publications.size }}</span> total)</span></small></h2>
<div class="publications">
{% for year_group in publications_by_year %}
  {% assign group_year = year_group.name | plus: 0 %}
  {% if group_year >= recent_cutoff %}
    <h3 class="year">{{ year_group.name }}</h3>
    <ol class="bibliography">{% for link in year_group.items %}{% include publication-item.html link=link %}{% endfor %}</ol>
  {% endif %}
{% endfor %}
{% if available_publications.size > recent_publications.size %}
<details class="older-publications">
  <summary><span class="i18n-zh">更多</span><span class="i18n-en">More</span></summary>
  {% for year_group in publications_by_year %}
    {% assign group_year = year_group.name | plus: 0 %}
    {% if group_year < recent_cutoff %}
      <h3 class="year">{{ year_group.name }}</h3>
      <ol class="bibliography">{% for link in year_group.items %}{% include publication-item.html link=link %}{% endfor %}</ol>
    {% endif %}
  {% endfor %}
</details>
{% endif %}
</div>
<p class="section-note publication-source"><span class="i18n-zh">论文数据由 <a href="https://openalex.org/A5001145059" target="_blank" rel="noopener">OpenAlex</a> 定期同步。</span><span class="i18n-en">Publication data is synced regularly from <a href="https://openalex.org/A5001145059" target="_blank" rel="noopener">OpenAlex</a>.</span></p>
