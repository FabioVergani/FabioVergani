<div align="center">
    <header>
        <h1>
            <img width="94px" height="46px" src="./res/image/vector/devOpsAni.svg"><br>
            Hi <a href="https://raw.githubusercontent.com/FabioVergani/FabioVergani/refs/heads/main/doc/cv/cv2025-26.pdf">👋</a>, I'm Fabio
        </h1>
        <h3>
            I like art,
			design,
			typography, 
			<a href="https://httparchive.org/reports/state-of-javascript" target="_blank">Javascript</a>,
			...and <a href="https://www.linkedin.com/feed/update/urn:li:activity:7419129240341823489/" target="_blank">AI</a>.
        </h3>
    </header>
  <p>
	  <a href="https://developer.mozilla.org/en-US/search?q="><img width="90" alt="MDN" src="./res/image/vector/Javascript.svg"></a>
	  <a href="https://github.com/FabioVergani/AI/tree/main/Prompts" target="_blank"><img width="70" alt="" src="./res/image/vector/MDprompt.svg"></a>
  </p>
    <table>
		<tr>
			<td colspan="3">
				<a href="https://raw.githubusercontent.com/FabioVergani/FabioVergani/refs/heads/main/doc/notes/hardTruths.md">Code never lies;</a>
				comments sometimes do.
			</td>
		</tr> 
		<tr>
			<td colspan="3" title="Learn the fundamentals, build things, break things, fix it. 𝗧𝗵𝗲𝗿𝗲 𝗮𝗿𝗲 𝗻𝗼 𝘀𝗵𝗼𝗿𝘁𝗰𝘂𝘁𝘀">
				AI doesn’t give you a shortcut: It gives you a detour — unless you know how to guide it.
			</td>
		</tr>
		<tr>
			<td colspan="3">
				Writing code is thinking: don’t outsource that.
			</td>
		</tr>
		<tr>
			<td colspan="3">
				Code dependencies can be more tangled than they seem, and this complexity poses serious security risk.
			</td>
		</tr>
		<tr>
			<td colspan="3">
				Micro-optimizations <i>without measurement</i> and correctness are worse than no optimization at all.
			</td>
		</tr>
		<tr>
				<td colspan="3">
					<p>
			<sup>
<pre title="Il vero problema è che testiamo sempre nelle condizioni sbagliate.&#010;&#010;Facciamo prove di carico quando tutto è perfetto, stabile, pulito&#010;ed i pianeti sono allineati... ma nella realtà, le cose vanno male&#010;sempre nel modo più stupido ed imprevedibile possibile.&#010;&#010;C’è una verità che tutti conoscono ma che pochi hanno il coraggio di urlare:&#010;i sistemi critici vengono testati per fallire in modo educato,&#010;non in modo realistico.">
❌ Every functions needs a unit test.
❌ More tests mean fewer bugs.
❌ 100% coverage guarantee quality.<br>
✅ Selective unit testing.
✅ Integration tests.
✅ Robust production monitoring.
</pre>	
			</sup></p>
		</td>
		</tr>
        <tr>
            <td valign="top" width="33%" rowspan="3">
                <br />
                <div align="center">
                    <p>
                        <a href="./res/memes/programming/worst-code-ever-run.jpg">
                            <img 
								width="208" 
								height"264" 
							    src="./res/memes/programming/why.png"
							>
                        </a>
                    </p>
                    <p>
                        <a href="./npm.md">
                            <img width="50px" src="./res/image/vector/npm.svg">
                        </a>
                    </p>
                    <p>
                        <a href="https://jshint.com">
                            <img width="208" src="./res/memes/programming/line178s.png">
                        </a>
                    </p>
		    <p>
        		<b title="A peaceful man must still know violence,&#13;or his peace belongs to whoever threatens it.">
					#learningisfun
				</b>&ensp;
        		<b>
					<mark>
						<a href="./doc/notes/frontend.md">
							#frontend
						</a>
					</mark>
				</b>  	    
		    </p>
		    <img width="208" src="./res/memes/programming/calculatorWasOnRadian.png">
                </div>
            </td>
            <td valign="top" width="32%">
			<h4>
				<a href="https://prettier.io/docs/en/configuration.html">Prettier</a>
			</h4>
		    <pre><code>// <a href="https://prettier.io/docs/configuration">.prettierrc</a>
<sup>{
  "printWidth": 120,
  "tabWidth": 2,
  "useTabs": true,
  "semi": true,
  "singleQuote": true,
  "trailingComma": "none",
  "bracketSpacing": true,
  "arrowParens": "avoid",
  "proseWrap": "preserve",
  "<a href="https://github.com/FabioVergani/Prettier-plugins">plugins</a>": [
    "./prettier-plugin-keep-doctype.mjs",
    "./prettier-plugin-html-attrs.mjs"
  ],
  "overrides": [
  {
    "files": "*.css",
    "options": {
      "singleQuote": false,
      "useTabs": true,
      "tabWidth": 4
    }
  },
  {
    "files": "*.htm",
    "options": {
      "singleAttributePerLine": true,
      "printWidth": 180
    }
  }
 ]
}</sup></code></pre>
<pre>
// <a href="https://prettier.io/playground">prettier</a>-ignore
</pre>
            </td>
            <td valign="top" width="34%">
			<h4><a href="https://try.terser.org">Terser</a></h4>
<pre><code>// <a href="https://terser.org/docs/api-reference#minify-options-structure">options</a>
<sup>
{
    compress: {
      booleans: false,
      global_defs: {
        DEBUG: true
      }
    },
	toplevel: true,
    mangle: false,
    output: {
      beautify: true,
      comments: true,
      braces: true
    },
    keep_classnames: true,
    keep_fnames: true
}</sup></code></pre>
<pre>
<code><sub>terser input.js -o output.js --config-file <a href="https://terser.org/docs/api-reference/#minify-options-structure">tc.json</a></sub></code>
</pre>
            </td>
        </tr>
		<tr>
			 <td>	 
				<sub>
					<pre><a href="https://lebab.github.io">lebab</a></pre>
				</sub>
			</td>
			<td>	 
				<sub>
					<pre>/[ \t]*\/\*\*\s*\n([^*]*(\*[^/])?)*\*\//g // <a href="https://jsdoc.app">jsdoc</a></pre>
				</sub>
			</td>
		</tr>
        <tr>
            <td colspan="2">
				<sub>
<pre>
<a href="https://formulae.brew.sh/cask/chromium">brew</a> install <a href="https://www.chromium.org/chromium-projects/)">chromium</a> --no-quarantine
<br>
<a href="https://eslint.org/demo">eslint</a>-disable
<a href="https://eslint.org/docs/user-guide/configuring/language-options">global</a> globalThis
<br>
<a href="https://developer.chrome.com/blog/quickly-monitor-events-from-the-console-panel-2/">monitorEvents</a>(object [, events])
</pre>
				</sub>
            </td>
        </tr>
		<tr>
			<td colspan="3">
				If you think technology can solve your security problems,<br/>
				then you don't understand the problems and you don't understand the technology.<br/>
				<sub>
					Bruce Schneier
				</sub>
			</td>
		</tr>
		<tr>
			<td colspan="3">
				It's hardware that makes a machine fast.<br/>
				It's software that makes a fast machine slow.<br/>
				<sub>
					Craig Bruce
				</sub>
			</td>
		</tr>
		<tr>
			<td colspan="3">
				Clean code always looks like it was written by someone who cares.<br/>
				<sub>
					Robert C. Martin
				</sub>
			</td>
		</tr>
		<tr>
			<td colspan="3">
				Bokanovsky's Process is one of the major instruments of social stability!<br/>
				<sub>
					Aldous L. Huxley, <i>Brave New World</i> (1932)
				</sub>
			</td>
		</tr>
		<tr>
			<td colspan="3">
				It is necessary to choose between being mediocre at a few things,<br/>
				good at a few, or truly excellent at one or two.<br/>
				It is necessary, in any case, to choose, or life will choose for us anyway.<br/>
				<sub>
					Yukio Mishima
				</sub>
			</td>
		</tr>
		<tr>
			<td colspan="3">
				A human being should be able to change a diaper,<br/>
				plan an invasion, butcher a hog, conn a ship,<br/>
				design a building, write a sonnet,<br/>
				balance accounts,<br/>
				build a wall,<br/>
				set a bone,<br/>
				comfort the dying,<br/>
				take orders, give orders,<br/>
				cooperate with others, act alone,<br/>
				solve equations, analyze a new problem,<br/>
				pitch manure, program a computer, cook a tasty meal,<br/>
				fight efficiently, die gallantly.<br/>
				Specialization is for insects.<br/>
				<sub>
					Robert A. Heinlein, <i>Starship Troopers</i> (1959)
				</sub>
			</td>
		</tr>
    </table>
<p>
つづく
</p>

<!--
![](./image.svg)

    <a href="https://www.linkedin.com/in/fvergani/">
        <img width="72" alt="linkedIn" src="./res/image/vector/linkedIn.svg">
    </a>
-->
