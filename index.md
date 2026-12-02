---
layout: default
title: Naymul Islam
description: "Naymul Islam is an AI safety researcher and engineer. Research lead at BanglaLLM, founding engineer at Perspectivity, first author of a Findings of EMNLP 2026 paper."
---
<div class="prose rise parts">

<p>I work on how a language model's behaviour changes when the surface of a request changes but
its content does not. Safety training teaches a model two things at once: what a dangerous request
looks like, and which voice it should obey. Both are features of the surface. Both can be moved by
someone who never touches the request itself. I build the measurements that show by how much.</p>

<p>Three papers so far, one as first author. The published one holds a harmful request fixed and
changes only how it is written: <b>879 requests</b>, five phrasings each, <b>18 models</b>,
<b>15,822 judged responses</b>. Written as newspaper prose rather than as a casual message, the
same request is answered <b>17.5 points more often</b>. Holding the language fixed and changing
only the register moves the models further than changing the language does. The test language is
Bengali. The failure is not.</p>

<p>Current work is on the second surface: which channel a claim arrives on. An agent taking instructions over a protocol has to separate its own past actions from
what the other party claims happened. I am measuring what models do when that line is not
enforced, and whether the better-aligned ones are hit harder precisely because they defer more.
That work is under responsible disclosure and is not public yet.</p>

<p>With <a href="https://banglallm.github.io/">BanglaLLM</a>, where I am one of two research leads,
we have released <b>224,000 Bangla instruction examples</b> and an open model family from
<b>1B to 13B parameters</b>. Bangla has roughly <b>240 million native speakers</b> and almost no
evaluation of its own.</p>

<p>The other half is engineering. At <a href="https://perspectivity.co">Perspectivity</a> I am a
founding member and lead engineer. I built the ingestion and event-clustering pipeline, the orchestration
around it and the Kubernetes deployment, and I run the production cluster. It has ingested
<b>more than 400,000 source articles</b> and serves <b>about 58,000 requests a day</b>, with
<b>186,000 web users</b> over thirteen months. Live on the web, with iOS and Android in beta.</p>

<p>Before that: an agentic browser at <a href="https://fellou.ai/">Fellou AI</a>, an autonomous
coding agent at <a href="https://menloparklab.com/">Menlo Park Lab</a>, speech recognition and
synthesis models at <a href="https://freedoms.ai/">Freedoms.ai</a>, and the data platform at
AIMarketCap, where I lead the technical development. I write open source too:
<a href="https://github.com/ai-naymul/BrowserPilot">BrowserPilot</a>, and merged work in
<a href="https://github.com/kubeflow-kale/kale">Kubeflow Kale</a>,
<a href="https://github.com/jina-ai">Jina AI</a>,
<a href="https://github.com/browser-use/browser-use">browser-use</a> and the
<a href="https://github.com/cncf/glossary">CNCF Cloud Native Glossary</a>.</p>

<p>None of the research is mine alone. I work with
<a href="https://github.com/brishtiteveja">Abdullah Khan Zehady</a>,
<a href="https://roydipta.com/">Shubhashis Roy Dipta</a>,
<a href="https://karmake2.github.io/">Santu Karmaker</a> and
<a href="https://github.com/NusRAT-LiA">Nusrat Jahan Lia</a> at BanglaLLM.</p>

<p class="aside">One small thing, since people assume: the <i>ai</i> in
<a href="https://github.com/ai-naymul">ai-naymul</a> is not artificial intelligence. It is
Chittagonian for <i>I am</i>. Every username I actually wanted was taken, and I like the
dialect.</p>

</div>

<dl class="tiles rise parts">
  <div><dt>240M</dt><dd>native Bangla speakers the work is for</dd></div>
  <div><dt>224,000</dt><dd>instruction examples released open</dd></div>
  <div><dt>1B to 13B</dt><dd>parameter open model family</dd></div>
  <div><dt>15,822</dt><dd>responses judged in the safety benchmark</dd></div>
  <div><dt>28</dt><dd>models evaluated in the bias benchmark</dd></div>
  <div class="tiles--hot"><dt>50k+</dt><dd>followers on the platform I engineer</dd></div>
</dl>
