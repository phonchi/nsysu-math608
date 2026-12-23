---
layout: home
---

<div class="starts">
<a href="#before-you-enrol"><b>New to the course?</b>Read the conditions before you enrol. Two weeks abroad are required.</a>
<a href="{{ site.selfstudy }}/setup.html"><b>Before week 1</b>Set up your computer. It takes 60 to 90 minutes.</a>
<a href="{{ site.selfstudy }}/"><b>Every week</b>Come to the lectures on Monday and Wednesday, then review the chapter. No weekly homework.</a>
<a href="{{ site.baseurl }}/seattle/"><b>After week 7</b>Two weeks of lectures in Seattle, then a sharing session at NSYSU. The programme and the reading before it are to be determined.</a>
</div>

## Seven weeks

The dates are provisional. Everything marked *to be determined* will be announced here.

<div class="weekmap">
{% for w in site.data.weeks %}{% assign lec = site.lectures | where: "week", w.n | first %}{% capture art %}art/week{{ w.n }}.svg{% endcapture %}<div class="wk" style="--hero-a:{{ w.a }};--hero-b:{{ w.b }}"><a class="wk-t" href="{{ site.selfstudy }}/week{{ w.n }}.html" tabindex="-1" aria-hidden="true">{% include {{ art }} %}</a><div><small>Week {{ w.n }}, {% assign off = site.data.calendar.wednesday_offset | times: 86400 %}{{ lec.date | date: "%-d %B" }} and {{ lec.date | date: "%s" | plus: off | date: "%-d %B" }}</small><h3>{{ w.question }}</h3><p>{{ w.tools }}</p></div><div class="wk-l"><a class="main" href="{{ site.selfstudy }}/week{{ w.n }}.html">Chapter {{ w.n }}</a>{% if w.n < 7 %}<a href="{{ site.selfstudy }}/lab{{ w.n }}.html">Lab {{ w.n }}</a>{% endif %}</div></div>
{% endfor %}</div>

Join our [Facebook Group](https://www.facebook.com/groups/464200246458564) for discussion and timely notices.

<div class="notice" markdown="1">

## Before you enrol

Two weeks abroad are a required part of this course. Please read this before you register. The Chinese notice in the course selection system and the course syllabus is the authoritative version.

- **Who can take it.** MATH457: undergraduates from the second year. MATH608: master's and doctoral students. Students of the department have priority in the first stages of registration. At most 15 and 5 students. You must be a registered NSYSU student both during the visit and when the grade is recorded.
- **You must travel.** You take part in the whole study visit at the University of Washington from 25 July to 7 August 2027, and in the sharing session at NSYSU by 25 August 2027. Students who do not complete the visit fail the course.
- **Commitment.** You sign the participation agreement before the end of the add/drop period. If you cannot travel, drop the course by then, or withdraw by the mid-term withdrawal deadline (provisionally 7 May 2027). Your permission to enter the United States must be obtained before that deadline.
- **You pay your own costs.** Flights, accommodation, meals, local transport, passport, entry permission, insurance and personal expenses are paid by you. Neither the university nor the instructor advances money.
- **Partial support for the flight only.** Eligible students are reimbursed after returning, up to 50% of the fare with a valid TOEIC score of 750 or an equivalent, otherwise up to 25%. The final amount depends on the approval of the Office of International Affairs. It requires full participation in the visit and the sharing session, and all receipts within 14 days of returning.
- **Do not buy a ticket yet.** At least 15 students must take part. Buy your ticket only after the instructor confirms the trip, which happens after the withdrawal deadline.
- **The grade comes late.** It is recorded by the end of August 2027, later than for other courses. This affects rankings and the date on which you can receive a diploma. If you plan to graduate this summer, think carefully before you enrol.

</div>
