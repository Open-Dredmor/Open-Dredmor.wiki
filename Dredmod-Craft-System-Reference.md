<div id="toc" class="toc"><div id="toctitle"><h2>Contents</h2></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#Encrusts"><span class="tocnumber">1</span> <span class="toctext">Encrusts</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#Unstable_Effects"><span class="tocnumber">2</span> <span class="toctext">Unstable Effects</span></a></li>
<li class="toclevel-1 tocsection-3"><a href="#See_Also"><span class="tocnumber">3</span> <span class="toctext">See Also</span></a></li>
</ul>
</div>

<p><br />
</p>
<h2><span class="mw-headline" id="Encrusts">Encrusts</span></h2>
<p>Encrusting recipes are added through the use of &lt;encrust&gt; tags. Please note that you can use most to all of the <a href="/wiki/Buffs" title="Buffs">Buffs</a> in the recipes too.
<br />
</p>
<table class="zebra header">
<tr>
<th colspan="4"> <b>&lt;encrust&gt;</b>
</th></tr>
<tr>
<th> name </th>
<th> input </th>
<th> description </th>
<th> example
</th></tr>
<tr>
<td> <b>name</b> </td>
<td> string </td>
<td> Name of the encrust. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>name=&quot;Polymer Shell&quot;
</pre></div>
</td></tr>
<tr>
<td> <b>hidden</b> </td>
<td> boolean </td>
<td> Whether the recipe is hidden on the start of the game. Hidden recipes will be added to bookshelves. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>hidden=&quot;1&quot;
</pre></div>
</td></tr>
<tr>
<th colspan="4"> <b>&lt;description&gt;</b>
</th></tr>
<tr>
<td> <b>text</b> </td>
<td> string </td>
<td> Description you get on hovering over it in the encrust section of your cRafting menu. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>text=&quot;This wreath of unruly vines sways lazily. That&#39;s just the wind, right?&quot;
</pre></div>
</td></tr>
<tr>
<th colspan="4"> <b>&lt;tool&gt;</b>
</th></tr>
<tr>
<td> <b><a href="/wiki/Item_Types#Crafting_Tool_Tags" title="Item Types">tag</a></b> </td>
<td> string </td>
<td> The crafting station and skill used to craft this item. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>tag=&quot;tinkerer&quot;
</pre></div>
</td></tr>
<tr>
<th colspan="4"> <b>&lt;slot&gt;</b>
</th></tr>
<tr>
<td> <b><a href="/wiki/Item_Types#Encrust_Slot_Types" title="Item Types">type</a></b> </td>
<td> string </td>
<td> The type of item this encrust can be used on. Multiple slots can be added to make an encrust available for multiple item types. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>type=&quot;weapon&quot;
</pre></div>
</td></tr>
<tr>
<th colspan="4"> <b>&lt;input&gt;</b>
</th></tr>
<tr>
<td> <b>name</b> </td>
<td> string </td>
<td> The name of an item used in this recipe. You can have up to 4 of these tags. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>name=&quot;Potion of Lively Regeneration&quot;
</pre></div>
</td></tr>
<tr>
<th colspan="4"> <b>&lt;skill&gt;</b>
</th></tr>
<tr>
<td> <b>level</b> </td>
<td> value </td>
<td> The amount of crafting skill you need to encrust. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>level=&quot;0&quot;
</pre></div>
</td></tr>
<tr>
<th colspan="4"> <b>&lt;power&gt;</b>
</th></tr>
<tr>
<td> <b>name</b> </td>
<td> string </td>
<td> The <a href="/wiki/Item_System_Reference#Power_tag" title="Item System Reference">power name</a> (itemDB.xml =&gt; &lt;power name='name'&gt;) added through this tag. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>name=&quot;Grenadier&quot;
</pre></div>
</td></tr>
<tr>
<td> <b>chance</b> </td>
<td> percentage </td>
<td> The chance (between 0 and 1) that this effect will trigger when the encrust is added to an item. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>chance=&quot;0.10&quot;
</pre></div>
</td></tr>
<tr>
<th colspan="4"> <b>&lt;encrustwith&gt;</b>
</th></tr>
<tr>
<td> <b>name</b> </td>
<td> string </td>
<td> The material name added to the item after it's encrusted, ingame "It's encrusted with "+name. Having lots of these will randomly choose one for the tooltip. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>name=&quot;profane images&quot;
</pre></div>
</td></tr>
<tr>
<th colspan="4"> <b>&lt;instability&gt;</b>
</th></tr>
<tr>
<td> <b>amount</b> </td>
<td> value </td>
<td> The amount of instability added to the item through this encrust. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>amount=&quot;8&quot;
</pre></div>
</td></tr></table><br /><br />
<h2><span class="mw-headline" id="Unstable_Effects">Unstable Effects</span></h2>
<p><br />
</p>
<table class="zebra header">
<tr>
<th colspan="4"> <b>&lt;unstableEffect&gt;</b>
</th></tr>
<tr>
<th> name </th>
<th> input </th>
<th> description </th>
<th> example
</th></tr>
<tr>
<td> <b>name</b> </td>
<td> string </td>
<td> Name of the instability. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>name=&quot;Exploder&quot;
</pre></div>
</td></tr>
<tr>
<td> <b>spell</b> </td>
<td> string </td>
<td> The spell added by this instability. </td>
<td> <div class="mw-highlight mw-content-ltr" dir="ltr"><pre>spell=&quot;Grenade Self&quot;
</pre></div>
</td></tr></table><br /><br />
