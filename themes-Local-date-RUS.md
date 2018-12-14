### Add new file mois.yaml in data:
1: "января"
 2: "февраля"
3: "марта"
4: "апреля"
5: "мая"
6: "июня"
7: "июля"
8: "августа"
9: "сентября"
10: "октября"
11: "ноября"
12: "декабря"


### Replace <time ... </time> in files:
content.html, single.html and summary.html .

<time class="post-date" datetime="{{ .Date.Format "2006-01-02T15:04:05Z07:00" | safeHTML }}">
{{ .Date.Day }} {{ index $.Site.Data.mois (printf "%d" .Date.Month) }} {{ .Date.Year }} {{ "г." }}
</time>