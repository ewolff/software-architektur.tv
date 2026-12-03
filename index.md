---
title: "Software-Architektur im Stream"
type: website
description: Live-Diskussion zu Software-Architektur im Stream
tagline: Live-Diskussion zu Software-Architektur
---

Einmal in der Woche diskutiert Eberhard Wolff, Lisa Schäfer, Ralf D. Müller
oder Lucas Dohmen bei Software-Architektur im Live-Stream auf YouTube, Twitch
und manchmal LinkedIn - oft zusammen mit einem Gast. Zuschauer können über den
Chat und das Formular unten mitdiskutieren oder Fragen stellen. Die Aufnahme
steht danach als Video und Podcast zur Verfügung.

<script src="/js/talkitover.js"></script>
<p>
<talk-it-over url="{{-site.url }}/episoden.txt"
              prompt="Lade {url}. Ich suche passende Folgen von Software-Architektur im Stream zu einem Thema."
              label="Let's talk it over"
              providers="claude,chatgpt,copy"><a href="/episoden.txt">Alle Folgen als Text für deine KI</a></talk-it-over>
</p>

## Nächste Folge: 2026-12-04 REST: Integration wie im Web

Kommunikation zwischen Softwaresystemen findet heute häufig über HTTP
statt. Und nicht selten wird das dann als REST bezeichnet. Doch REST
ist weit mehr als HTTP oder eine Sammlung von Konventionen für APIs:
Es ist ein Architekturstil, der die Grundlage des Webs bildet.

REST beschreibt Prinzipien, die es ermöglichen, ein verteiltes System
zu bauen, das skalierbar, flexibel und evolutionsfähig ist. Das Web
ist das wohl größte und erfolgreichste Beispiel dafür.

In dieser Episode schauen wir uns an, was REST tatsächlich ausmacht,
welche Prinzipien dahinterstecken und warum sie für die Architektur
verteilter Systeme auch heute noch relevant sind.

{% include youtube.html
	youtube-video-id="OD3BnY2tjsg"
    image-url="/thumbnails/folge349.png" %}

 <section id="content-links">
 	<a href="https://www.youtube.com/@EberhardWolff">YouTube Channel</a>
 	<a href="https://www.linkedin.com/events/7533943999863259136">LinkedIn</a>
 	<a href="https://www.twitch.tv/ebrwolff">Twitch</a>
 </section>

[Event bei treff.tech](https://treff.tech/events/45450501-f03f-4680-b38d-61dc958c5902)

## 2026-12-08 19:15 CET Prompt oder Praxis - Wer hat's gesagt? Das KI-Quiz zu Fragen rund um Software-Architektur von den IT-Tagen

Dies ist mehr als ein Quiz; es ist eine kritische Meta-Diskussion über die Zukunft der Software-Entwicklung

In einer Welt, in der die Antwort auf nahezu jede Frage vermeintlich
sofort verfügbar ist – ob durch Suchmaschinen oder einem Large
Language Model (LLM) – steht menschliche Expertise vor einer neuen
Herausforderung.

Was macht eine gute Architektur aus? Ist es die optimale Lösung nach
dem Algorithmus, oder das Wissen und Bauchgefühl erfahrener
Architekt:innen, das über Jahrzehnte gewachsen ist?
"Software-Architektur im Stream" bringt dieses Spannungsfeld auf die
IT-Tage. Die Teilnehmernden werden nicht nur Wissen testen, sondern
auch ihre kritische Denkfähigkeit im Angesicht perfekter, aber
möglicherweise unpassender Algorithmus-Antworten schärfen.


Wir präsentieren klassische Fragen aus dem Feld der
Software-Architektur  und zu jeder Frage liegen zwei Antworten vor:
die Originalantwort menschlicher Expert:innen und eine vielleicht
perfekt formulierte, aber potenziell fehlerhafte LLM-Antwort.


Das Publikum (vor Ort und online) darf raten: Ist
Architekt:innenerfahrung oder der Algorithmus am Zug? Nach jeder
Auflösung gibt es eine kurze Diskussion. Wir analysieren nicht nur, ob
die KI falsch liegt, sondern warum sie falsch liegt – oft weil ihr
Kontext fehlt, weil ihre Antwort zu generisch ist oder weil ihr
"perfekter" Code-Block keinen realen betrieblichen Kompromiss
berücksichtigt. Dies ist mehr als ein Quiz; es ist eine kritische
Meta-Diskussion über die Zukunft der Software-Entwicklung: Wann ist
das Wissen eines Menschen unersetzlich und wann genügt der Prompt? Für
alle, die wissen wollen, wie man zwischen den Lines of Codes denkt.

{% include youtube.html
	youtube-video-id="I7Vsc5bNLcQ"
    image-url="/thumbnails/folge350.png" %}

 <section id="content-links">
 	<a href="https://www.youtube.com/@EberhardWolff">YouTube Channel</a>
 	<a href="https://www.linkedin.com/events/7534218209474928640">LinkedIn</a>
 	<a href="https://www.twitch.tv/ebrwolff">Twitch</a>
 </section>

[Event bei treff.tech](https://treff.tech/events/a87285f5-4cd8-4db7-a9b1-e767ea592ddf)

## Der Stream bei Konferenzen und Trainings

Wir werden von einigen Konferenzen und Trainings unterstützt und haben auch Rabatt-Codes:

* [Soziotechnischer Stammtisch mit Eberhard Wolff](https://zoom.us/meeting/register/kreYzajKRuuK5BeWyyw6sQ)
  * 2027-01-12 18:30
* [Training "kollaborative Modellierung" bei Socreatory](https://www.socreatory.com/de/trainings/cosmo).
  * Code
[SASTV](https://pretix.eu/socreatory/cosmo--online/redeem?voucher=SASTV&subevent=5245715) 20% auf den normalen Ticketpreis
* [IT-Tage 2026](https://www.ittage.informatik-aktuell.de/index.html)
  * 2026-12-07 - 10, Frankfurt
  * Code: ITT26-SIS-352 (100 Euro Rabatt)

## Neueste Folgen

<div class="image-grid">
{%- for post in site.posts limit:4 %}
{%- assign image-url=site.url | append: "/thumbnails-small/" | append: post.thumbnail %}
{%- include link-card.html
  url=post.url
  title=post.title
  image-url=image-url
  keep-size=true
  %}
{%- endfor %}
</div>

[Weitere Folgen...](/chronologisch.html)

## Fragen, Diskussion und Anregungen

Fragen, Diskussion und Anregungen für die Episode oder den Stream gerne im Twitch-Chat oder
YouTube-Chat oder anonym hier:

Questions, discussion, and suggestions are welcome in the Twitch chat or the
YouTube chat or
anonymously here:

{%- include google-form.html
  form-url="https://docs.google.com/forms/d/e/1FAIpQLSf0xIZkNG_wRJ0IiobVcO3Z-q3dQMcwYTww0wgiWCupZCKM4A/viewform"
  image-url="/images/google-form.png"
  %}

## Lizenz

Inhalte von Software-Architektur im Stream zu konsumieren ist
[unvereinbar mit einer Unterstützung der AfD](/2024/01/22/folge198.html).

[Creative Commons Attribution 4.0 Unported
License](http://creativecommons.org/licenses/by/4.0/)

Attributiert werden sollen:

* Für Videos Eberhard Wolff, Ralf D. Müller oder Lisa Maria Schäfer und die jeweiligen Interviewten
* Für Sketchnotes Lisa Maria Schäfer

<a rel="me" href="https://mastodon.social/@ewolff"></a>
