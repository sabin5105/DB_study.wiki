<h2> The Relational Algebra</h2>
<hr>
<h3> The Relational Algebra</h3>
<p>Relational algebra is a <b>procedural query language</b>, which takes instances of relations as input and yields instances of relations as output. It uses operators to perform queries. An operator can be either <b>unary</b> or <b>binary</b>.  They accept relations as their input and yield relations as their output. Relational algebra is performed recursively on a relation and intermediate results are also considered relations.</p>
<p>The fundamental operations of relational algebra are as follows −</p>
<ul class="list">
<li>Select</li>
<li>Project</li>
<li>Union</li>
<li>Set different</li>
<li>Cartesian product</li>
<li>Rename</li>
</ul>
<h2>Select Operation (σ)</h2>
<p>It selects tuples that satisfy the given predicate from a relation.</p>
<p><b>Notation</b> − σ<sub><i>p</i></sub>(r)</p>
<p> example </p>
<pre><span style="font-size:1.2em">σ<sub>subject = "database" and price = "450" or year &gt; "2010"</sub>(Books)</span>
</pre>
<p><b>Output</b> − Selects tuples from books where subject is 'database' and 'price' is 450 or those books published after 2010.</p>
<h2>Project Operation (∏)</h2>
<p>It projects column(s) that satisfy a given predicate.</p>
<p>Notation − ∏<sub>A<sub><small>1</small></sub>, A<sub><small>2</small></sub>, A<sub><small>n</small></sub></sub> (r)</p>
<p>example</p>
<pre><span style="font-size:1.2em">∏<sub>subject, author</sub> (Books)</span></pre>
<p>Selects and projects columns named as subject and author from the relation Books.</p>
<h2>Union Operation (∪)</h2>
<p>It performs binary union between two given relations and is defined as −</p>
<pre><span style="font-size:1.2em">r ∪ s = { t | t ∈ r or t ∈ s}</span>
</pre>
<p><b>Notation</b> − r U s </p>
<ul class="list">
<li><b>r</b>, and <b>s</b> must have the same number of attributes.</li>
<li>Attribute domains must be compatible.</li>
<li>Duplicate tuples are automatically eliminated.</li>
</ul>
<pre><span style="font-size:1.2em">∏ <sub>author</sub> (Books) ∪ ∏ <sub>author</sub> (Articles)</span>
</pre>
<p><b>Output</b> − Projects the names of the authors who have either written a book or an article or both.</p>
<h2>Set Difference (−)</h2>
<p>The result of set difference operation is tuples, which are present in one relation but are not in the second relation.</p>
<p><b>Notation</b> − <b>r</b> − <b>s</b></p>
<p>Finds all the tuples that are present in <b>r</b> but not in <b>s</b>.</p>
<pre class="result notranslate"><span style="font-size:1.2em">∏ <sub>author</sub> (Books) − ∏ <sub>author</sub> (Articles)</span>
</pre>
<p><b>Output</b> − Provides the name of authors who have written books but not articles.</p>
<h2>Cartesian Product (Χ)</h2>
<p>Combines information of two different relations into one. </p>
<p><b>Notation</b> − r Χ s</p>
<p>Where <b>r</b> and <b>s</b> are relations and their output will be defined as −</p>
<p>r Χ  s = { q t | q ∈  r and t ∈ s}</p>
<pre class="result notranslate"><span style="font-size:1.2em">σ<sub>author = 'tutorialspoint'</sub>(Books Χ Articles)</span>
</pre>
<p><b>Output</b> − Yields a relation, which shows all the books and articles written by tutorialspoint.</p>
<h2>Rename Operation (ρ)</h2>
<p>The results of relational algebra are also relations but without any name. The rename operation allows us to rename the output relation. 'rename' operation is denoted with small Greek letter <b>rho</b> <i>ρ</i>.</p>
<p><b>Notation</b> − <i>ρ</i> <sub>x</sub> (E)</p>
<p>Where the result of expression <b>E</b> is saved with name of <b>x</b>.</p>
<p>Additional operations are −</p>
<ul class="list">
<li>Set intersection</li>
<li>Assignment</li>
<li>Natural join</li>
</ul>
<h2>Relational Calculus</h2>
<p>In contrast to Relational Algebra, Relational Calculus is a non-procedural query language, that is, it tells what to do but never explains how to do it.</p>
<p>Relational calculus exists in two forms −</p>
<h3>Tuple Relational Calculus (TRC)</h3>
<p>Filtering variable ranges over tuples</p>
<p><b>Notation</b> − {T | Condition} </p>
<p>Returns all tuples T that satisfies a condition.</p>
<p><b>For example</b> −</p>
<pre class="result notranslate">{ T.name |  Author(T) AND T.article = 'database' }
</pre>
<p><b>Output</b> − Returns tuples with 'name' from Author who has written article on 'database'.</p>
<p>TRC can be quantified. We can use Existential (∃) and Universal Quantifiers (∀).</p>
<p><b>For example</b> −</p>
<pre class="result notranslate">{ R| ∃T &nbsp; ∈ Authors(T.article='database' AND R.name=T.name)}
</pre>
<p><b>Output</b> − The above query will yield the same result as the previous one.</p>
<h3>Domain Relational Calculus (DRC)</h3>
<p>In DRC, the filtering variable uses the domain of attributes instead of entire tuple values (as done in TRC, mentioned above).</p>
<p><b>Notation</b> −</p>
<p>{ a<sub><small>1</small></sub>, a<sub><small>2</small></sub>, a<sub><small>3</small></sub>, ..., a<sub><small>n</small></sub> | P (a<sub><small>1</small></sub>, a<sub><small>2</small></sub>, a<sub><small>3</small></sub>, ... ,a<sub><small>n</small></sub>)}</p>
<p>Where a1, a2 are attributes and <b>P</b> stands for formulae built by inner attributes.</p>
<p><b>For example</b> −</p>
<pre class="result notranslate">{&lt; article, page, subject &gt; | <article, page,="" subject=""> ∈ TutorialsPoint ∧ subject = 'database'}
</article,></pre>
<p><b>Output</b> − Yields Article, Page, and Subject from the relation TutorialsPoint, where subject is database.</p>
<p>Just like TRC, DRC can also be written using existential and universal quantifiers.  DRC also involves relational operators.</p>
<p>The expression power of Tuple Relation Calculus and Domain Relation Calculus is equivalent to Relational Algebra.</p>