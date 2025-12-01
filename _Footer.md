<html>
<body>
<!--StartFragment-->

<h3 id="example-queries">Example Queries</h3>

<ul>
  <li>get all close-approach data for asteroid 433 Eros within 0.2 au between 1900-Jan-01 and 2100-Jan-01:
    <ul>
      <li><code class="language-plaintext highlighter-rouge">https://ssd-api.jpl.nasa.gov/cad.api?des=433&amp;date-min=1900-01-01&amp;date-max=2100-01-01&amp;dist-max=0.2</code></li>
    </ul>
  </li>
  <li>get Earth close-approach data for NEOs within 10 lunar distances on or after 2018-Jan-01 sorted by distance
    <ul>
      <li><code class="language-plaintext highlighter-rouge">https://ssd-api.jpl.nasa.gov/cad.api?dist-max=10LD&amp;date-min=2018-01-01&amp;sort=dist</code></li>
    </ul>
  </li>
</ul>

<h2 id="query-parameters">Query Parameters</h2>

<p>Most query parameters are filters effectively limiting the data to those matching the constraints,
a few are object selectors (limit data to those matching the specified object),
and one is a sort key.
Filter-type query parameters are “additive” in that they are combined with logical AND
when applied to the data.
Boolean-type filter parameters are only applied when true.
For example, setting “neo=false” simply disables that filter
(it does not select non-NEOs).</p>

<table>
  <thead>
    <tr>
      <th>Parameter</th>
      <th style="text-align: center">Type</th>
      <th style="text-align: center">Default</th>
      <th style="text-align: center">Function</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>date-min</td>
      <td style="text-align: center">string</td>
      <td style="text-align: center">“now”</td>
      <td style="text-align: center">filter</td>
      <td>exclude data <em>earlier than</em> this date <code class="language-plaintext highlighter-rouge">YYYY-MM-DD</code> or date/time <code class="language-plaintext highlighter-rouge">YYYY-MM-DDThh:mm:ss</code> or <code class="language-plaintext highlighter-rouge">now</code> for the current date</td>
    </tr>
    <tr>
      <td>date-max</td>
      <td style="text-align: center">string</td>
      <td style="text-align: center">“+60”</td>
      <td style="text-align: center">filter</td>
      <td>exclude data <em>later than</em> this date <code class="language-plaintext highlighter-rouge">YYYY-MM-DD</code> or date/time <code class="language-plaintext highlighter-rouge">YYYY-MM-DDThh:mm:ss</code> or <code class="language-plaintext highlighter-rouge">now</code> for the current date or <code class="language-plaintext highlighter-rouge">+D</code> for “D” days after now (“D” must not be greater than 36525; be sure to URL-encode the plus sign <code class="language-plaintext highlighter-rouge">+</code> as <code class="language-plaintext highlighter-rouge">%2B</code>)</td>
    </tr>
    <tr>
      <td>dist-min</td>
      <td style="text-align: center">string</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>exclude data with an approach distance less than this, e.g., <code class="language-plaintext highlighter-rouge">0.05</code>, <code class="language-plaintext highlighter-rouge">10LD</code> (default units: au)</td>
    </tr>
    <tr>
      <td>dist-max</td>
      <td style="text-align: center">string</td>
      <td style="text-align: center">“0.05”</td>
      <td style="text-align: center">filter</td>
      <td>exclude data with an approach distance greater than this (see dist-min)</td>
    </tr>
    <tr>
      <td><span class="text-nowrap">min-dist-min</span></td>
      <td style="text-align: center">string</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>exclude data with an approach minimum-distance less than this, e.g., <code class="language-plaintext highlighter-rouge">0.05</code>, <code class="language-plaintext highlighter-rouge">10LD</code> (default units: au)</td>
    </tr>
    <tr>
      <td><span class="text-nowrap">min-dist-max</span></td>
      <td style="text-align: center">string</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>exclude data with an approach minimum-distance greater than this (see min-dist-min)</td>
    </tr>
    <tr>
      <td>h-min</td>
      <td style="text-align: center">number</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>exclude data from objects with H-values <em>less</em> than this (e.g., <code class="language-plaintext highlighter-rouge">22</code> meaning objects <em>smaller</em> than this)</td>
    </tr>
    <tr>
      <td>h-max</td>
      <td style="text-align: center">number</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>exclude data from objects with H-value <em>greater</em> than this (e.g., <code class="language-plaintext highlighter-rouge">17.75</code> meaning <em>objects</em> larger than this)</td>
    </tr>
    <tr>
      <td>v-inf-min</td>
      <td style="text-align: center">number</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>exclude data with V-infinity <em>less</em> than this positive value in km/s (e.g., <code class="language-plaintext highlighter-rouge">18.5</code>)</td>
    </tr>
    <tr>
      <td>v-inf-max</td>
      <td style="text-align: center">number</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>exclude data with V-infinity <em>greater</em> than this positive value in km/s (e.g., <code class="language-plaintext highlighter-rouge">20</code>)</td>
    </tr>
    <tr>
      <td>v-rel-min</td>
      <td style="text-align: center">number</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>exclude data with V-relative <em>less</em> than this positive value in km/s (e.g., <code class="language-plaintext highlighter-rouge">11.2</code>)</td>
    </tr>
    <tr>
      <td>v-rel-max</td>
      <td style="text-align: center">number</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>exclude data with V-relative <em>greater</em> than this positive value in km/s (e.g., <code class="language-plaintext highlighter-rouge">19</code>)</td>
    </tr>
    <tr>
      <td>class</td>
      <td style="text-align: center">string</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>limit data to objects with the specified orbit-class (e.g., <code class="language-plaintext highlighter-rouge">ATE</code>; see <a href="#sbdb_class_table">list of valid class values below</a>)</td>
    </tr>
    <tr>
      <td>pha</td>
      <td style="text-align: center">boolean</td>
      <td style="text-align: center">false</td>
      <td style="text-align: center">filter</td>
      <td>limit data to PHAs</td>
    </tr>
    <tr>
      <td>nea</td>
      <td style="text-align: center">boolean</td>
      <td style="text-align: center">false</td>
      <td style="text-align: center">filter</td>
      <td>limit data to NEAs</td>
    </tr>
    <tr>
      <td>comet</td>
      <td style="text-align: center">boolean</td>
      <td style="text-align: center">false</td>
      <td style="text-align: center">filter</td>
      <td>limit data to comets</td>
    </tr>
    <tr>
      <td>nea-comet</td>
      <td style="text-align: center">boolean</td>
      <td style="text-align: center">false</td>
      <td style="text-align: center">filter</td>
      <td>limit data to NEAs and comets</td>
    </tr>
    <tr>
      <td>neo</td>
      <td style="text-align: center">boolean</td>
      <td style="text-align: center">true</td>
      <td style="text-align: center">filter</td>
      <td>limit data to NEOs</td>
    </tr>
    <tr>
      <td>kind</td>
      <td style="text-align: center">string</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>limit data to objects of the specified kind (<code class="language-plaintext highlighter-rouge">a</code>=asteriod, <code class="language-plaintext highlighter-rouge">an</code>=numbered-asteroids, <code class="language-plaintext highlighter-rouge">au</code>=unnumbered-asteroids, <code class="language-plaintext highlighter-rouge">c</code>=comets, <code class="language-plaintext highlighter-rouge">cn</code>=numbered-comets, <code class="language-plaintext highlighter-rouge">cu</code>=unnumbered-comets, <code class="language-plaintext highlighter-rouge">n</code>=numbered-objects, and <code class="language-plaintext highlighter-rouge">u</code>=unnumbered-objects)</td>
    </tr>
    <tr>
      <td>spk</td>
      <td style="text-align: center">int</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">selector</td>
      <td>only data for the object matching this SPK-ID (e.g., <code class="language-plaintext highlighter-rouge">2000433</code> )</td>
    </tr>
    <tr>
      <td>des</td>
      <td style="text-align: center">string</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">selector</td>
      <td>only data for the object matching this designation (e.g., <code class="language-plaintext highlighter-rouge">2015 AB</code> or <code class="language-plaintext highlighter-rouge">141P</code> or <code class="language-plaintext highlighter-rouge">433</code>) [NOTE: when submitting a des containing a space in your query string, you must replace the space with <code class="language-plaintext highlighter-rouge">%20</code>, for example <code class="language-plaintext highlighter-rouge">2015%20AB</code>]</td>
    </tr>
    <tr>
      <td>body</td>
      <td style="text-align: center">string</td>
      <td style="text-align: center">“Earth”</td>
      <td style="text-align: center">selector</td>
      <td>limit data to close-approaches to the specified body (e.g., <code class="language-plaintext highlighter-rouge">Earth</code>) or allow all bodies with <code class="language-plaintext highlighter-rouge">ALL</code> or <code class="language-plaintext highlighter-rouge">*</code> (see <a href="#cad_body_table">Close Approach Bodies</a> section below)</td>
    </tr>
    <tr>
      <td>sort</td>
      <td style="text-align: center">string</td>
      <td style="text-align: center">“date”</td>
      <td style="text-align: center">sorter</td>
      <td>sort data on the specified field: “date”, “dist”, “dist-min”, “v-inf”, “v-rel”, “h”, or “object” (default sort order is ascending: prepend “-“ for descending)</td>
    </tr>
    <tr>
      <td>limit</td>
      <td style="text-align: center">number</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>limit data to the first N results (where N is the specified number and must be an integer value greater than zero); also output <code class="language-plaintext highlighter-rouge">total</code> available matching records</td>
    </tr>
    <tr>
      <td>limit-from</td>
      <td style="text-align: center">number</td>
      <td style="text-align: center">none</td>
      <td style="text-align: center">filter</td>
      <td>limit data to <code class="language-plaintext highlighter-rouge">limit</code> results starting from result record N (where N must be an integer greater than zero); <code class="language-plaintext highlighter-rouge">limit</code> must be specified</td>
    </tr>
    <tr>
      <td>total-only</td>
      <td style="text-align: center">boolean</td>
      <td style="text-align: center">false</td>
      <td style="text-align: center">output</td>
      <td>output the <code class="language-plaintext highlighter-rouge">total</code> number of records matching the specified filter ignoring <code class="language-plaintext highlighter-rouge">limit</code> and <code class="language-plaintext highlighter-rouge">limit-from</code>; do not output any data</td>
    </tr>
    <tr>
      <td>diameter</td>
      <td style="text-align: center">boolean</td>
      <td style="text-align: center">false</td>
      <td style="text-align: center">output</td>
      <td>include known <code class="language-plaintext highlighter-rouge">diameter</code> and <code class="language-plaintext highlighter-rouge">diameter_sigma</code> values</td>
    </tr>
    <tr>
      <td>fullname</td>
      <td style="text-align: center">boolean</td>
      <td style="text-align: center">false</td>
      <td style="text-align: center">output</td>
      <td>include the full-format object name/designation</td>
    </tr>
  </tbody>
</table>

<h2 id="data-output">Data Output</h2>

<blockquote>
  <p>Please <strong>always check</strong> the JSON payload “signature” object for the API “version”.
  If the version does not match the version in this document (at the top),
  there is no guarantee that the format has not changed.</p>
  <p>Example "signature" object with "version" value "1.0":
  <code>"signature":{"version":"1.0","source":"NASA/JPL ... API"}</code>
  </p>
</blockquote>

<p>Successful query requests result in a JSON-format data payload.
The specific content depends on the query mode.
If a search is too restrictive, it is possible for a zero-count result (see below).</p>

<p>Each CAD record is packaged as an array of fields (corresponding to those listed) in the following order:</p>

<ul>
  <li><strong>des</strong> - primary designation of the asteroid or comet (e.g., <code class="language-plaintext highlighter-rouge">443</code>, <code class="language-plaintext highlighter-rouge">2000 SG344</code>)</li>
  <li><strong>orbit_id</strong> - orbit ID used for the close-approach computation</li>
  <li><strong>jd</strong> - time of close-approach (JD Ephemeris Time, TDB)</li>
  <li><strong>cd</strong> - time of close-approach (formatted calendar date/time, TDB)</li>
  <li><strong>dist</strong> - nominal approach distance (au)</li>
  <li><strong>dist_min</strong> - minimum (3-sigma) approach distance (au)</li>
  <li><strong>dist_max</strong> - maximum (3-sigma) approach distance (au)</li>
  <li><strong>v_rel</strong> - velocity relative to the approach body at close approach (km/s)</li>
  <li><strong>v_inf</strong> - velocity relative to a massless body (km/s)</li>
  <li><strong>t_sigma_f</strong> - 3-sigma uncertainty in the time of close-approach (formatted in days, hours, and minutes; days are not included if zero; example “<code class="language-plaintext highlighter-rouge">13:02</code>” is 13 hours 2 minutes; example “<code class="language-plaintext highlighter-rouge">2_09:08</code>” is 2 days 9 hours 8 minutes)</li>
  <li><strong>body</strong> - name of the close-approach body (e.g., <code class="language-plaintext highlighter-rouge">Earth</code>)
    <ul>
      <li>only output if the body query parameters is set to <code class="language-plaintext highlighter-rouge">ALL</code></li>
    </ul>
  </li>
  <li><strong>h</strong> - absolute magnitude H (mag)</li>
  <li><strong>diameter</strong> - diameter of the body (km)
    <ul>
      <li>optional - only output if requested with the <code class="language-plaintext highlighter-rouge">diameter</code> query parameter</li>
      <li><code class="language-plaintext highlighter-rouge">null</code> if not known</li>
    </ul>
  </li>
  <li><strong>diameter_sigma</strong> - 1-sigma uncertainty in the diameter of the body (km)
    <ul>
      <li>optional - only output if requested with the <code class="language-plaintext highlighter-rouge">diameter</code> query parameter</li>
      <li><code class="language-plaintext highlighter-rouge">null</code> if not known</li>
    </ul>
  </li>
  <li><strong>fullname</strong> - formatted full-name/designation of the asteroid or comet
    <ul>
      <li>optional - only output if requested with the <code class="language-plaintext highlighter-rouge">fullname</code> query parameter</li>
      <li>formatted with leading spaces for column alignment in monospaced font tables</li>
    </ul>
  </li>
</ul>

<h3 id="sample-data-output">Sample Data Output</h3>

<p>Here is an example of the JSON-format output for a query resulting in 3 records for close-approaches
to the Earth with a minimum distance of 1LD.</p>

<div class="language-plaintext highlighter-rouge"><div class="highlight"><pre class="highlight"><code>{
  "signature":{"source" : "NASA/JPL SBDB Close Approach Data API","version" : "1.5"},
  "count":3,
  "fields":["des","orbit_id","jd","cd","dist","dist_min","dist_max","v_rel","v_inf","t_sigma_f","h","diameter","diameter_sigma","fullname"],
  "data":[
    ["153814","174","2461948.724524223","2028-Jun-26 05:23","0.00166253924938707","0.00166237672775144","0.00166270177137481","10.2426019613426","10.084918538826","&lt; 00:01","18.33","0.932","0.011","153814 (2001 WN5)"],
    ["99942","206","2462240.407091595","2029-Apr-13 21:46","0.000254099098170977","0.000254085852623379","0.000254112343772133","7.42249308586014","5.84135545611464","&lt; 00:01","19.7","0.34","0.04"," 99942 Apophis (2004 MN4)"],
    ["2001 AV43","42","2462452.142037054","2029-Nov-11 15:25","0.00209271674918052","0.00209125158265035","0.00209418316351851","3.99789389003422","3.66561381185116","00:03","24.6",null,null,"       (2001 AV43)"]
   ]
}
</code></pre></div></div>

<p>Here’s an example of a zero-count result (e.g., a query is too restrictive).</p>

<div class="language-plaintext highlighter-rouge"><div class="highlight"><pre class="highlight"><code>{
  "signature":{"version":"1.5","source":"NASA/JPL SBDB Close Approach Data API"},
  "count" : 0
}
</code></pre></div></div>

<p><a id="sbdb_class_table"></a></p>

<h3 id="sbdb-orbit-class-values">SBDB Orbit Class Values</h3>

<table>
  <thead>
    <tr>
      <th style="text-align: center">Class</th>
      <th style="text-align: left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: center">IEO</td>
      <td style="text-align: left">Atira	An asteroid orbit contained entirely within the orbit of the Earth (Q &lt; 0.983 AU). Also known as an Interior Earth Object.</td>
    </tr>
    <tr>
      <td style="text-align: center">ATE</td>
      <td style="text-align: left">Aten	Near-Earth asteroid orbits similar to that of 2062 Aten (a &lt; 1.0 AU; Q &gt; 0.983 AU).</td>
    </tr>
    <tr>
      <td style="text-align: center">APO</td>
      <td style="text-align: left">Apollo	Near-Earth asteroid orbits which cross the Earth’s orbit similar to that of 1862 Apollo (a &gt; 1.0 AU; q &lt; 1.017 AU).</td>
    </tr>
    <tr>
      <td style="text-align: center">AMO</td>
      <td style="text-align: left">Amor	Near-Earth asteroid orbits similar to that of 1221 Amor (1.017 AU &lt; q &lt; 1.3 AU).</td>
    </tr>
    <tr>
      <td style="text-align: center">MCA</td>
      <td style="text-align: left">Mars-crossing Asteroid	Asteroids that cross the orbit of Mars constrained by (1.3 AU &lt; q &lt; 1.666 AU; a &lt; 3.2 AU).</td>
    </tr>
    <tr>
      <td style="text-align: center">IMB</td>
      <td style="text-align: left">Inner Main-belt Asteroid	Asteroids with orbital elements constrained by (a &lt; 2.0 AU; q &gt; 1.666 AU).</td>
    </tr>
    <tr>
      <td style="text-align: center">MBA</td>
      <td style="text-align: left">Main-belt Asteroid	Asteroids with orbital elements constrained by (2.0 AU &lt; a &lt; 3.2 AU; q &gt; 1.666 AU).</td>
    </tr>
    <tr>
      <td style="text-align: center">OMB</td>
      <td style="text-align: left">Outer Main-belt Asteroid	Asteroids with orbital elements constrained by (3.2 AU &lt; a &lt; 4.6 AU).</td>
    </tr>
    <tr>
      <td style="text-align: center">TJN</td>
      <td style="text-align: left">Jupiter Trojan	Asteroids trapped in Jupiter’s L4/L5 Lagrange points (4.6 AU &lt; a &lt; 5.5 AU; e &lt; 0.3).</td>
    </tr>
    <tr>
      <td style="text-align: center">CEN</td>
      <td style="text-align: left">Centaur	Objects with orbits between Jupiter and Neptune (5.5 AU &lt; a &lt; 30.1 AU).</td>
    </tr>
    <tr>
      <td style="text-align: center">TNO</td>
      <td style="text-align: left">TransNeptunian Object	Objects with orbits outside Neptune (a &gt; 30.1 AU).</td>
    </tr>
    <tr>
      <td style="text-align: center">PAA</td>
      <td style="text-align: left">Parabolic Asteroid	Asteroids on parabolic orbits (e = 1.0).</td>
    </tr>
    <tr>
      <td style="text-align: center">HYA</td>
      <td style="text-align: left">Hyperbolic Asteroid	Asteroids on hyperbolic orbits (e &gt; 1.0).</td>
    </tr>
    <tr>
      <td style="text-align: center">HYP</td>
      <td style="text-align: left">Hyperbolic Comet	Comets on hyperbolic orbits (e &gt; 1.0).</td>
    </tr>
    <tr>
      <td style="text-align: center">PAR</td>
      <td style="text-align: left">Parabolic Comet	Comets on parabolic orbits (e = 1.0).</td>
    </tr>
    <tr>
      <td style="text-align: center">COM</td>
      <td style="text-align: left">Comet	Comet orbit not matching any defined orbit class.</td>
    </tr>
    <tr>
      <td style="text-align: center">JFC</td>
      <td style="text-align: left">Jupiter-family Comet*	Jupiter-family comet, classical definition (P &lt; 20 y).</td>
    </tr>
    <tr>
      <td style="text-align: center">HTC</td>
      <td style="text-align: left">Halley-type Comet*	Halley-type comet, classical definition (20 y &lt; P &lt; 200 y).</td>
    </tr>
    <tr>
      <td style="text-align: center">ETc</td>
      <td style="text-align: left">Encke-type Comet	Encke-type comet, as defined by Levison and Duncan (Tj &gt; 3; a &lt; aJ).</td>
    </tr>
    <tr>
      <td style="text-align: center">CTc</td>
      <td style="text-align: left">Chiron-type Comet	Chiron-type comet, as defined by Levison and Duncan (Tj &gt; 3; a &gt; aJ).</td>
    </tr>
    <tr>
      <td style="text-align: center">JFc</td>
      <td style="text-align: left">Jupiter-family Comet	Jupiter-family comet, as defined by Levison and Duncan (2 &lt; Tj &lt; 3).</td>
    </tr>
  </tbody>
</table>

<p><a id="cad_body_table"></a></p>

<h3 id="close-approach-bodies">Close Approach Bodies</h3>

<p>The following bodies may be selected via the <code class="language-plaintext highlighter-rouge">body</code> query parameter.
For example, use <code class="language-plaintext highlighter-rouge">body=Juptr</code> to select close approaches to planet Jupiter.</p>

<table>
  <thead>
    <tr>
      <th>Value</th>
      <th>Body</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Merc</code></td>
      <td>Mercury</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Venus</code></td>
      <td>Venus</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Earth</code></td>
      <td>Earth</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Mars</code></td>
      <td>Mars</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Juptr</code></td>
      <td>Jupiter</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Satrn</code></td>
      <td>Saturn</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Urnus</code></td>
      <td>Uranus</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Neptn</code></td>
      <td>Neptune</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Pluto</code></td>
      <td>Pluto</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Moon</code></td>
      <td>Moon</td>
    </tr>
  </tbody>
</table>

<h2 id="http-response-codes">HTTP Response Codes</h2>

<p>All errors are returned via appropriate HTTP response codes.
Note that it is possible to submit query parameters resulting in no matching data.
In such cases, a non-error code of 200 is returned so the user is responsible for checking the payload if they wish to detect a null-result.</p>

<table>
  <thead>
    <tr>
      <th style="text-align: center">HTTP Code</th>
      <th style="text-align: center">Description</th>
      <th>Typical Usage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: center">200</td>
      <td style="text-align: center">OK</td>
      <td>normal successful result: array of CA data returned (may be empty)</td>
    </tr>
    <tr>
      <td style="text-align: center">400</td>
      <td style="text-align: center">Bad Request</td>
      <td>the request contained invalid keywords and/or content  (details returned in the JSON payload)</td>
    </tr>
    <tr>
      <td style="text-align: center">405</td>
      <td style="text-align: center">Method Not Allowed</td>
      <td>the request used an incorrect method (see the <a href="#request">HTTP Request</a> section)</td>
    </tr>
    <tr>
      <td style="text-align: center">500</td>
      <td style="text-align: center">Internal Server Error</td>
      <td>the database is not available at the time of the request</td>
    </tr>
    <tr>
      <td style="text-align: center">503</td>
      <td style="text-align: center">Service Unavailable</td>
      <td>the server is currently unable to handle the request due to a temporary overloading or maintenance of the server, which will likely be alleviated after some delay</td>
    </tr>
  </tbody>
</table>

<hr />

<h2 id="change-log"><a name="change_log"></a>Change Log</h2>

<h3 id="version-15-2023-march">Version 1.5 (2023 March)</h3>

<ul>
  <li>Added additional filter query parameters <code class="language-plaintext highlighter-rouge">limit-from</code> and <code class="language-plaintext highlighter-rouge">total-only</code>.</li>
  <li>Fields <code class="language-plaintext highlighter-rouge">count</code> and <code class="language-plaintext highlighter-rouge">total</code> now output as JSON numbers instead of strings.</li>
  <li>Improved back-end data retrieval efficiency.</li>
</ul>

<h3 id="version-14-2021-july">Version 1.4 (2021 July)</h3>

<ul>
  <li>Added additional filter query parameters <code class="language-plaintext highlighter-rouge">min-dist-min</code> and <code class="language-plaintext highlighter-rouge">min-dist-max</code>.</li>
</ul>

<h3 id="version-13-2021-march">Version 1.3 (2021 March)</h3>

<ul>
  <li>Added boolean query parameter <code class="language-plaintext highlighter-rouge">diameter</code> to make the output of the new
<code class="language-plaintext highlighter-rouge">diameter</code> and <code class="language-plaintext highlighter-rouge">diameter_sigma</code> values optional.</li>
</ul>

<h3 id="version-12-2021-march">Version 1.2 (2021 March)</h3>

<ul>
  <li>Added output of <code class="language-plaintext highlighter-rouge">diameter</code> and <code class="language-plaintext highlighter-rouge">diameter_sigma</code>.
These values will be <code class="language-plaintext highlighter-rouge">null</code> when not available.</li>
</ul>

<h3 id="version-11-2016-september">Version 1.1 (2016 September)</h3>

<ul>
  <li>Updated default values for many query parameters such that the default query
(i.e., with no query parameters set) results in data of typical interest
(as opposed to dumping the entire data set).</li>
</ul>

<h3 id="version-10-2016-august">Version 1.0 (2016 August)</h3>

<ul>
  <li>Initial release</li>
</ul>


  </div>
</div>
</div>

<footer class="site-footer">
  <div class="footer-links">
    <ul class="hide-for-small-only inline-list">
      <li><a href="http://www.jpl.nasa.gov/copyrights.php">Privacy</a></li>
      <li><a>|</a></li>
      <li><a href="http://www.jpl.nasa.gov/imagepolicy">Image Policy</a></li>
    </ul>
    <ul class="show-for-small-only no-bullet">
      <li><a href="http://www.jpl.nasa.gov/copyrights.php">Privacy</a></li>
      <li><a href="http://www.jpl.nasa.gov/imagepolicy">Image Policy</a></li>
    </ul>
  </div>
  <div class="footer-people">
    <table id="footer-people-table" role="presentation">
      <tr>
        <td class="people-label text-right">Site Manager :</td>
        <td class="text-left">Ryan Park</td>
      </tr>
      <tr>
        <td class="people-label text-right">Webmaster :</td>
        <td class="text-left">Alan Chamberlin</td>
      </tr>
      <tr>
        <td class="people-label text-right">URS Clearance :</td>
        <td class="text-left">CL#16-5242</td>
      </tr>
    </table>
  </div>

<!--EndFragment-->
</body>
</html>
