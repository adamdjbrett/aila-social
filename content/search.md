---
title: Search
description: Search aila.social
permalink: /search/
pagefind: false
eleventyExcludeFromCollections: true
---
<div id="search">
  <pagefind-input instance="page" autofocus></pagefind-input>
  <pagefind-summary instance="page"></pagefind-summary>
  <pagefind-results instance="page"></pagefind-results>
</div>
<noscript>Search needs JavaScript. Try the links on the <a href="/">home page</a>.</noscript>

<script type="module">
  // Keep ?q= links working: /search/?q=unpfii
  const q = new URLSearchParams(location.search).get('q');
  await customElements.whenDefined('pagefind-input');
  const input = document.querySelector('#search pagefind-input input');
  if (q && input) {
    input.value = q;
    input.dispatchEvent(new Event('input', { bubbles: true }));
  }
</script>
