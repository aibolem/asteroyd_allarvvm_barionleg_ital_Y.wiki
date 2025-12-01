[SBDB Close-Approach Data API](https://github.com/aibolem/asteroyd_allarvvm_barionleg_ital_Y/wiki/SBDB-Close%E2%80%90Approach-Data-API)

https://ssd-api.jpl.nasa.gov/doc/cad.html

![image](https://github.com/aibolem/asteroyd_allarvvm_barionleg_ital_Y/assets/102619282/dc896772-3578-495b-9a02-6caf29531a21)


<html>
<body>
<!--StartFragment-->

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

<!--EndFragment-->
</body>
</html>

