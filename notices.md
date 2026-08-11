---
title: 공지사항
permalink: /notices/
classes:
  - notices-page
---

<p class="notice-board__lead">42Tape 서비스와 관련된 주요 공지사항을 확인할 수 있습니다.</p>

{% assign notices = site.notices | sort: "notice_date" | reverse %}

{% if notices.size > 0 %}
<div class="notice-board">
  <div class="notice-board__head" aria-hidden="true">
    <span class="notice-board__col-title">제목</span>
    <span class="notice-board__col-date">날짜</span>
  </div>
  <ul class="notice-board__list">
    {% for notice in notices %}
      {% assign notice_date = notice.notice_date | default: notice.date %}
      {% assign now_ts = "now" | date: "%s" | plus: 0 %}
      {% assign notice_ts = notice_date | date: "%s" | plus: 0 %}
      {% assign age_days = now_ts | minus: notice_ts | divided_by: 86400 %}
      {% assign show_new = false %}
      {% if notice.new == true %}
        {% assign show_new = true %}
      {% elsif notice.new != false and age_days >= 0 and age_days <= 30 %}
        {% assign show_new = true %}
      {% endif %}
      <li class="notice-board__row">
        <a class="notice-board__item" href="{{ notice.url | relative_url }}">
          <span class="notice-board__title-wrap">
            <span class="notice-board__title">{{ notice.title }}</span>
            {% if show_new %}
              <span class="notice-board__new" aria-label="새 공지">NEW</span>
            {% endif %}
          </span>
          {% if notice_date %}
            <time class="notice-board__date" datetime="{{ notice_date | date: '%Y-%m-%d' }}">
              {{ notice_date | date: "%Y.%m.%d" }}
            </time>
          {% endif %}
        </a>
      </li>
    {% endfor %}
  </ul>
</div>
{% else %}
<p class="notice-board__empty">등록된 공지사항이 없습니다.</p>
{% endif %}
