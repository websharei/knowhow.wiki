<!--
| Element | Purpose | Example |
|---|---|---|
| `<a>` | 
-->

## Sections
### `<body>`  
- Example:
```html
<!DOCTYPE HTML>
<html>
<head>
<title>Steve Hill’s Home Page</title>
</head>
<body>
	<p>Hard Trance is My Life.</p>
</body>
</html>
```

### `<article>`
- Example:
```html
<article>
	<img src="/tumblr_masqy2s5yn1rzfqbpo1_500.jpg" alt="Yellow smiley face with the caption 'masif'">
	<p>My fave Masif tee so far!</p>
	<footer>Posted 2 days ago</footer>
</article>
<article>
	<img src="/tumblr_m9tf6wSr6W1rzfqbpo1_500.jpg" alt="">
	<p>Happy 2nd birthday Masif Saturdays!!!</p>
	<footer>Posted 3 weeks ago</footer>
</article>
```

### `<section>`
- Example:
```html
<h1>Biography</h1>
<section>
	<h1>The facts</h1>
	<p>1500+ shows, 14+ countries</p>
</section>
<section>
	<h1>2010/2011 figures per year</h1>
	<p>100+ shows, 8+ countries</p>
</section>
```

### `<nav>`
- Example:
```html
<nav>
	<ul>
		<li><a href="/">Home</a>
		<li><a href="/biog.html">Bio</a>
		<li><a href="/discog.html">Discog</a>
	</ul>
</nav>
```

### `<aside>`
- Example:
```html
<h1>Music</h1>
<p>As any burner can tell you, the event has a lot of trance.</p>
<aside>You can buy the music we played at our <a href="buy.html">playlist page</a>.</aside>
<p>This year we played a kind of trance that originated in Belgium, Germany, and the Netherlands in the mid 90s.</p>
```

### `<h1>-<h6>`: A section heading
- Example:
```html
<h1>The Guide To Music On The Playa</h1>
<h2>The Main Stage</h2>
<p>If you want to play on a stage, you should bring one.</p>
<h2>Amplified Music</h2>
<p>Amplifiers up to 300W or 90dB are welcome.</p>
```

### `<header>`
- Example:
```html
<article>
	<header>
		<h1>Hard Trance is My Life</h1>
		<p>By DJ Steve Hill and Technikal</p>
	</header>
	<p>The album with the amusing punctuation has red artwork.</p>
</article>
```

### `<footer>`
- Example:
```html
<article>
	<h1>Hard Trance is My Life</h1>
	<p>The album with the amusing punctuation has red artwork.</p>
	<footer>
		<p>Artists: DJ Steve Hill and Technikal</p>
	 </footer>
</article>
```
## Text-level semantics
### `<a>`: Hyperlinks
```html
Visit my <a href="drinks.html">drinks</a> page.
```

### `<em>`: Stress emphasis  
```html
I must say I <em>adore</em> lemonade.
```

### `<strong>`: Importance
```html
This tea is <strong>very hot</strong>.
```

### `<small>`: Side comments
```html
These grapes are made into wine. <small>Alcohol is addictive.</small>
```
### `<s>`: Inaccurate text
```html
Price: <s>£4.50</s> £2.00!
```

### `<cite>`: Titles of works
```html
The case <cite>Hugo v. Danielle</cite> is relevant here.
```

### `<q>`: Quotations
```html
The judge said <q>You can drink water from the fish tank</q> but advised against it.
```

### `<dfn>`: Defining instance
```html
The term <dfn>organic food</dfn> refers to food produced without synthetic chemicals.
```

### `<abbr>`: Abbreviations
```html
Organic food in Ireland is certified by the <abbr title="Irish Organic Farmers and Growers Association">IOFGA</abbr>.
```

### `<data>`: Machine-readable equivalent
```html
Available starting today! <data value="UPC:022014640201">North Coast Organic Apple Cider</data>
```

### `<time>`: Machine-readable equivalent of date- or time-related data
```html
Available starting on <time datetime="2011-11-12">November 12th</time>!
```

### `<code>`: 	Computer code
```html
The <code>fruitdb</code> program can be used for tracking fruit production.
```

### `<var>`: Variables
```html
If there are <var>n</var> fruit in the bowl, at least <var>n</var>÷2 will be ripe.
```

### `<samp>`: Computer output
```html
The computer said <samp>Unknown error -3</samp>.
```

### `<kbd>`: User input
```html
Hit <kbd>F1</kbd> to continue.
```

### `<sub>`: Subscripts
```html
Water is H<sub>2</sub>O.
```

### `<sup>`: Superscripts
```html
The Hydrogen in heavy water is usually <sup>2</sup>H.
```

### `<i>`: Alternative voice
```html
Lemonade consists primarily of <i>Citrus limon</i>.
```

### `<b>`: Keywords
```html
Take a <b>lemon</b> and squeeze it with a <b>juicer</b>.
```

### `<u>`: Annotations
```html
The mixture of apple juice and <u class="spelling">eldeflower</u> juice is very pleasant.
```

### `<mark>`: Highlight
```html
Elderflower cordial, with one <mark>part</mark> cordial to ten <mark>part</mark>s water, stands a<mark>part</mark> from the rest.
```

### `<ruby>`, `<rb>`, `<rp>`, `<rt>`, `<rtc>`: Ruby annotations
```html
<ruby> <rb>OJ <rp>(<rtc><rt>Orange Juice</rtc><rp>)</ruby>
```

### `<bdi>`: Text directionality isolation
```html
The recommended restaurant is <bdi lang="">My Juice Café (At The Beach)</bdi>.
```

### `<bdo>`: Text directionality formatting
```html
The proposal is to write English, but in reverse order. "Juice" would become "<bdo dir=rtl>Juice</bdo>"
```

### `<span>`: Other
```html
In French we call it <span lang="fr">sirop de sureau</span>.
```

### `<br>`: Line break
```html
Simply Orange Juice Company<br>Apopka, FL 32703<br>U.S.A.
```

### `<wbr>`: Line breaking opportunity
```html
www.simply<wbr>orange<wbr>juice.com
```

## 참조 
- https://www.w3.org/TR/html52/single-page.html