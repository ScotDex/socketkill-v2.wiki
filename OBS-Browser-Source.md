<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SocketKill Ticker — Live Kill Overlay for OBS</h1>
<p>The Ticker is a transparent overlay that shows a single EVE character's kills and losses in real time, designed to sit on top of your stream in OBS. It updates the instant a killmail is processed — no refreshing, no polling.</p>
<p>This guide covers setting it up. No coding required.</p>
<hr>
<h2>Quick start</h2>
<ol>


<li>Find your character ID (see below).</li>
<li>Build your overlay URL:
<pre><code>https://ws.socketkill.com/ticker.html?character=YOUR_CHARACTER_ID
</code></pre></li>
<li>In OBS: <strong>Sources → + → Browser</strong>, paste the URL, set a width and height.</li>
<li>Position it on your scene. Done — kills and losses appear live.</li>
</ol>
<hr>
<h2>How does it look on screen?</h2>
<img width="432" height="121" alt="image" src="https://github.com/user-attachments/assets/33ea8e29-11e8-4a7d-924a-fda59048abcc" />
<h2>Finding your character ID</h2>
<p>The Ticker needs your numeric character ID, not your character name.</p>
<p>The easiest way to find it:</p>
<ol>
<li>Go to <a href="https://zkillboard.com/">zKillboard</a> and search your character name.</li>
<li>Open your character page.</li>
<li>The number in the URL is your ID. For example, in <code>https://zkillboard.com/character/909008587/</code>, the ID is <strong>909008587</strong>.</li>
</ol>
<p>That number goes after <code>?character=</code> in your overlay URL.</p>
<hr>
<h2>Setting it up in OBS</h2>
<ol>
<li>In OBS, under <strong>Sources</strong>, click the <strong>+</strong> and choose <strong>Browser</strong>.</li>
<li>Give it a name (e.g. "Kill Ticker") and click OK.</li>
<li>In the properties window:
<ul>
<li><strong>URL:</strong> paste your overlay URL (with your character ID).</li>
<li><strong>Width / Height:</strong> start with something like 800 × 120 for a horizontal strip. Adjust to taste.</li>
<li>Leave <strong>"Local file"</strong> unchecked — this is a hosted URL.</li>
</ul>
</li>
<li>Click OK.</li>
<li>Drag the source to where you want it on your scene.</li>
</ol>
<p>The overlay background is transparent, so only the kill cards show over your stream — there's no box or panel behind them.</p>
<hr>
<h2>What you'll see</h2>
<p>Each event appears as a card showing the ship and ISK value:</p>
<ul>
<li><strong>Green left border</strong> — a kill (your character was involved in destroying the ship).</li>
<li><strong>Red left border</strong> — a loss (your character's ship was destroyed).</li>
</ul>
<p>ISK values are abbreviated for space: <code>25.02m</code>, <code>1.33b</code>, and so on.</p>
<p>The newest event appears on the left, and older ones scroll off as new kills come in. The overlay holds a limited number of recent events so it stays clean during busy fights.</p>
<hr>
<h2>Options</h2>
<p>You can adjust the overlay by adding parameters to the URL. Chain extra parameters with <code>&amp;</code>.</p>

Parameter | Values | Effect
-- | -- | --
character | a character ID | Required. The character to track.
ship | false | Hides the ship name, leaving just the icon and ISK value. Useful for a tighter overlay.


<h3>Examples</h3>
<p>Track a character, showing everything:</p>
<pre><code>https://ws.socketkill.com/ticker.html?character=909008587
</code></pre>
<p>Track a character, hiding ship names:</p>
<pre><code>https://ws.socketkill.com/ticker.html?character=909008587&amp;ship=false
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Nothing appears.</strong>
This is usually normal — the overlay only shows events as they happen. If your character hasn't had a kill or loss since you loaded it, the overlay stays empty until the next one. It is not broken; it's waiting.</p>
<p><strong>Still nothing after a kill.</strong>
Double-check your character ID is correct (the number from your zKillboard URL). A wrong or mistyped ID means the overlay is listening for a character that isn't getting kills.</p>
<p><strong>The overlay shows a background box.</strong>
Make sure you're loading it as a <strong>URL</strong> in OBS, not as a local file, and that the Browser Source isn't sitting on a coloured background in your scene. The overlay itself is transparent.</p>
<p><strong>It looks cut off or cards run off the edge.</strong>
Increase the Browser Source width, or hide ship names with <code>&amp;ship=false</code> to make each card narrower.</p>
<hr>
<h2>How it works (the short version)</h2>
<p>For the curious: the overlay opens a live connection to SocketKill's servers and asks for events involving one specific character. SocketKill processes every killmail in EVE as it happens, and pushes only the ones matching your character down to your overlay. Nothing is polled or refreshed — events arrive the moment they're processed.</p>
<p>Because it's filtered server-side, your overlay only ever receives your character's events, not the whole firehose.</p></body></html><!--EndFragment-->
</body>
