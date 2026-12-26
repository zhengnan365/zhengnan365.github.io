{% assign current_year = site.time | date: "%Y" | plus: 0 %}
{% assign recent_cutoff = current_year | minus: 1 %}
{% assign recent_publications = site.data.publications.main | where_exp: "paper", "paper.year >= recent_cutoff" | where_exp: "paper", "paper.year <= current_year" %}
{% assign publications_by_year = site.data.publications.main | group_by: "year" | sort: "name" | reverse %}
<h2 class="pub-section-title"><span class="i18n-zh">论文</span><span class="i18n-en">Publications</span><small class="pub-total"><span class="i18n-zh">（共{{ site.data.publications.main.size }}篇）</span><span class="i18n-en">({{ site.data.publications.main.size }} total)</span></small></h2>
<div class="publications">
{% for year_group in publications_by_year %}
  {% assign group_year = year_group.name | plus: 0 %}
  {% if group_year >= recent_cutoff and group_year <= current_year %}
    <h3 class="year">{{ year_group.name }}</h3>
    <ol class="bibliography">{% for link in year_group.items %}{% include publication-item.html link=link %}{% endfor %}</ol>
  {% endif %}
{% endfor %}
{% if site.data.publications.main.size > recent_publications.size %}
<details class="older-publications">
  <summary><span class="i18n-zh">更多</span><span class="i18n-en">More</span></summary>
  {% for year_group in publications_by_year %}
    {% assign group_year = year_group.name | plus: 0 %}
    {% if group_year < recent_cutoff or group_year > current_year %}
      <h3 class="year">{{ year_group.name }}</h3>
      <ol class="bibliography">{% for link in year_group.items %}{% include publication-item.html link=link %}{% endfor %}</ol>
    {% endif %}
  {% endfor %}
</details>
{% endif %}
</div>
<p class="section-note publication-source"><span class="i18n-zh">论文数据由 <a href="https://openalex.org/A5001145059" target="_blank" rel="noopener">OpenAlex</a> 定期同步。</span><span class="i18n-en">Publication data is synced regularly from <a href="https://openalex.org/A5001145059" target="_blank" rel="noopener">OpenAlex</a>.</span></p>
