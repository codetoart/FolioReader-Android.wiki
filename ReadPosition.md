
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<!-- NewPage -->
<html lang="en">
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">
<div class="subTitle">com.folioreader.model</div>
<h2 title="Interface ReadPosition" class="title">Interface ReadPosition</h2>
</div>
<div class="contentContainer">
<div class="description">
<pre>public interface <span class="typeNameLabel">ReadPosition</span></pre>
<div class="block">Interface contract for last read position</div>
</div>
<div class="summary">
<!-- ========== METHOD SUMMARY =========== -->
<!--   -->
</a>
<h3>Method Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Method Summary table, listing methods, and an explanation">
<tr>
<th class="colFirst" scope="col">Modifier and Type</th>
<th class="colLast" scope="col">Method and Description</th>
</tr>
<tr id="i0" class="altColor">
<td class="colFirst"><code>java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="#getBookId--">getBookId</a></span>()</code>
<div class="block">Returns the bookId if sent in <code>FolioReader</code>'s openBook() else logic defined in
 <code>FolioActivity.onLoadPublication(EpubPublication)</code> will return the bookId.</div>
</td>
</tr>
<tr id="i1" class="rowColor">
<td class="colFirst"><code>java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="#getChapterHref--">getChapterHref</a></span>()</code>
<div class="block">Returns the href of the manifest item.</div>
</td>
</tr>
<tr id="i2" class="altColor">
<td class="colFirst"><code>java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="#getChapterId--">getChapterId</a></span>()</code>
<div class="block">Returns the idref of the spine item.</div>
</td>
</tr>
<tr id="i3" class="rowColor">
<td class="colFirst"><code>int</code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="#getChapterIndex--">getChapterIndex</a></span>()</code>
<div class="block">Returns the chapter index from spine tag</div>
</td>
</tr>
<tr id="i4" class="altColor">
<td class="colFirst"><code>java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="#getValue--">getValue</a></span>()</code>
<div class="block">Returns the span id, if usingId true or else returns span index</div>
</td>
</tr>
<tr id="i5" class="rowColor">
<td class="colFirst"><code>boolean</code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="#isUsingId--">isUsingId</a></span>()</code>
<div class="block">Returns true if span tag has id</div>
</td>
</tr>
<tr id="i6" class="altColor">
<td class="colFirst"><code>java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="#toJson--">toJson</a></span>()</code>
<div class="block">Returns the json format of this object</div>
</td>
</tr>
</table>
</div>
<div class="details">
<!-- ============ METHOD DETAIL ========== -->
<!--   -->
</a>
<h3>Method Detail</h3>
<a name="getBookId--">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getBookId</h4>
<pre>java.lang.String&nbsp;getBookId()</pre>
<div class="block">Returns the bookId if sent in <code>FolioReader</code>'s openBook() else logic defined in
 <code>FolioActivity.onLoadPublication(EpubPublication)</code> will return the bookId.</div>
</li>
</ul>
<a name="getChapterId--">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getChapterId</h4>
<pre>java.lang.String&nbsp;getChapterId()</pre>
<div class="block">Returns the idref of the spine item.</div>
</li>
</ul>
<a name="getChapterHref--">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getChapterHref</h4>
<pre>java.lang.String&nbsp;getChapterHref()</pre>
<div class="block">Returns the href of the manifest item.</div>
</li>
</ul>
<a name="getChapterIndex--">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getChapterIndex</h4>
<pre>int&nbsp;getChapterIndex()</pre>
<div class="block">Returns the chapter index from spine tag</div>
</li>
</ul>
<a name="isUsingId--">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>isUsingId</h4>
<pre>boolean&nbsp;isUsingId()</pre>
<div class="block">Returns true if span tag has id</div>
</li>
</ul>
<a name="getValue--">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getValue</h4>
<pre>java.lang.String&nbsp;getValue()</pre>
<div class="block">Returns the span id, if usingId true or else returns span index</div>
</li>
</ul>
<a name="toJson--">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>toJson</h4>
<pre>java.lang.String&nbsp;toJson()</pre>
<div class="block">Returns the json format of this object</div>
</li>
</ul>
</li>
</ul>
</div>
</div>
<!-- ========= END OF CLASS DATA ========= -->
</body>
</html>