# -index.html
&lt;p id=s>&lt;/p>&lt;input id=i>&lt;button onclick=c()>ok&lt;/button>&lt;p id=r>&lt;/p>&lt;script>function n(){a=[...new Set(Array.from({length:3+Math.random()*3},_=>~~(Math.random()*20)))];s.innerText="{"+a+"}";w=a.length}function c(){r.innerText=i.value==w?"✔️":"❌";n()}n()&lt;/script>
