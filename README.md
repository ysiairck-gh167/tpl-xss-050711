# XSS Test

<img src=x onerror="window.__xss=1">
<script>window.__xss=2</script>
<svg onload="window.__xss=3"></svg>
<a href="javascript:window.__xss=5">link</a>
[md](javascript:window.__xss=6)
<iframe src="javascript:window.__xss=7"></iframe>
<details open ontoggle="window.__xss=8"><summary>s</summary>d</details>
<math><mtext><img src=x onerror="window.__xss=9"></mtext></math>
<div id="xss-div" data-x="1">div</div>
