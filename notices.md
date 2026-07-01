---
title: 공지사항
permalink: /notices/
---

42Tape 서비스와 관련된 주요 공지사항을 확인할 수 있습니다.

{% assign notices = site.notices | sort: "notice_date" | reverse %}

{% if notices.size > 0 %}
<ul>
  {% for notice in notices %}
    <li>
      <a href="{{ notice.url | relative_url }}">{{ notice.title }}</a>
      {% assign notice_date = notice.notice_date | default: notice.date %}
      {% if notice_date %}
        <span>({{ notice_date | date: "%Y.%m.%d" }})</span>
      {% endif %}
    </li>
  {% endfor %}
</ul>
{% else %}
등록된 공지사항이 없습니다.
{% endif %}
