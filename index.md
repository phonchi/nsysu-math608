---
layout: home
---

## What you will learn

**In this course you learn to check a result before you trust it, whether it comes from you or from an AI program, and to show other people your evidence.** This matters more than before. AI can write code, database queries and even proofs in seconds. Some of them are wrong, and the wrong ones often look as good as the right ones.

After the course you can

<div class="goals">
<div><small>Week 1</small><b>Make your work repeatable</b><p>Hand over a folder that a stranger can run to get the same numbers.</p></div>
<div><small>Week 2</small><b>Work with an AI coding agent</b><p>Give it a clear task, test what it wrote, and find its mistakes before you accept the code.</p></div>
<div><small>Weeks 3 to 5</small><b>Check data and conclusions</b><p>Notice when a table counts things twice, when a difference could be only luck, and when a model looks better than it is.</p></div>
<div><small>Week 6</small><b>Know what a check can prove</b><p>Explain what you learn from testing examples, from searching for a counterexample, and from a proof, and what each of them leaves open.</p></div>
</div>

**What you need:** first-year calculus, linear algebra and one basic programming course. No experience with statistics, SQL, Git or a terminal is required. The course teaches these from the beginning.

**What this course is not:** a tour of machine learning algorithms. The models stay simple, so that you can see how to check them.

**The data:** most examples use one real data set, the number of bicycles that cross a bridge in Seattle in every hour since 2012.

## Where to start

<div class="starts">
<a href="#before-you-enrol"><b>New to the course?</b>Read the conditions before you enrol. Two weeks abroad are required.</a>
<a href="{{ site.selfstudy }}/setup.html"><b>Before week 1</b>Set up your computer. It takes 60 to 90 minutes.</a>
<a href="{{ site.selfstudy }}/"><b>Every week</b>Come to the lectures on Monday and Wednesday, then review the chapter. No weekly homework.</a>
<a href="{{ site.baseurl }}/seattle/"><b>After week 7</b>Two weeks of lectures in Seattle, then a sharing session at NSYSU. The programme and the reading before it are to be determined.</a>
</div>

## Seven weeks

The dates are provisional. Everything marked *to be determined* will be announced here.

<div class="weekmap">
{% for w in site.data.weeks %}{% assign lec = site.lectures | where: "week", w.n | first %}{% capture art %}art/week{{ w.n }}.svg{% endcapture %}<div class="wk" style="--hero-a:{{ w.a }};--hero-b:{{ w.b }}"><a class="wk-t" href="{{ site.selfstudy }}/week{{ w.n }}.html" tabindex="-1" aria-hidden="true">{% include {{ art }} %}</a><div><small>Week {{ w.n }}, {% assign off = site.data.calendar.wednesday_offset | times: 86400 %}{{ lec.date | date: "%-d %B" }} and {% assign d2 = lec.date | date: "%s" | plus: off %}{% if lec.second %}{% assign d2 = lec.second %}{% endif %}{{ d2 | date: "%-d %B" }}</small><h3>{{ w.question }}</h3><p>{{ w.learn }}</p><p class="wk-tools">{{ w.tools }}</p></div><div class="wk-l"><a class="main" href="{{ site.selfstudy }}/week{{ w.n }}.html">Chapter {{ w.n }}</a>{% if w.n < 7 %}<a href="{{ site.selfstudy }}/lab{{ w.n }}.html">Lab {{ w.n }}</a>{% endif %}</div></div>
{% endfor %}</div>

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
