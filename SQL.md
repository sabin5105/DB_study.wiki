<h2> SQL </h2>
<hr>
<p>
<h4> Basic Types </h4>
<ul>
  <li> <b>char</b>(n) : A fixed-length character string with user-specified length n. </li>
  <li> <b>varchar</b>(n) : A variable-length character string with user-specified maximum length n. </li>
  <li> <b>int</b> : An integer (a finite subset of the integers that is machine dependent). </li>
  <li> <b>smallint</b> : A small integer (a machine-dependent subset of the integer type). </li>
  <li> <b>numeric(p,d)</b> : A fixed-point number with userr-specified precision. ex) numeric(3,1) allows 44,5 not 444.5</li>
  <li> <b>real, double precision</b> : Floating-point and double-precision floating-point numbers with machine-dependent precision. </li>
  <li> <b>float</b> : A floating-point number with precision of at least n digits. </li>
</ul></p>
<p><h4> Basic Schema definition </h4>
<img src = "https://img1.daumcdn.net/thumb/R720x0.q80/?scode=mtistory2&fname=http%3A%2F%2Fcfile2.uf.tistory.com%2Fimage%2F99A8713359CC3BCE0F95FE" alt = "create_table" weight = "250" height = "250">
<ul>
  <li> <b>primary key</b> : The <b>primary-key</b> specification says that attributes A<sub>j1</sub>, A<sub>j2</sub> ... form the primary key for the relation.</li>
  <li> <b>foreign key (A<sub>j1</sub>, A<sub>j2</sub> ...) references </b> : The <b>foreign key</b> specification says that the values of attributes (A<sub>j1</sub>, A<sub>j2</sub> ...) for any tuple in the relation must correspond to values of the primary key attributes of some tuple in relation s.</li>
  <li> <b>not null</b> :  The <b>not null</b> constraint on an attribute specifies that the null value is not allowed for that attribute
</ul></p>
<hr>
<p>
<div class="post-content" itemprop="articleBody">
<h4 id="a-data-definition-language-ddl">A. Data Definition Language (DDL)</h4>
<p><strong>1. CREATE</strong></p>
<p><strong><code class="highlighter-rouge">CREATE</code></strong> queries are used to create a new database or table.</p>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>CREATE TABLE table_name (
  column_1 datatype_1,
  column_2 datatype_2,
);
</code></pre></div></div>
<p><strong>2. ALTER</strong></p>
<p><strong><code class="highlighter-rouge">ALTER</code></strong> queries are used to modify the structure of a database or a table such as adding a new column, change the data type, drop, or rename an existing column, etc.</p>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>ALTER TABLE table_name 
ADD column_name datatype;
</code></pre></div></div>
<p><strong>3. DROP</strong></p>
<p><strong><code class="highlighter-rouge">DROP</code></strong> queries are used to delete a database or table. You should also be careful when using this type of query because it will remove everything, including table definition along with all the data, indexes, triggers, constraints and permission specifications for that table.</p>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>DROP&nbsp;TABLE&nbsp;table_name;
</code></pre></div></div>
<p><strong>4. TRUNCATE</strong></p>
<p><strong><code class="highlighter-rouge">TRUNCATE</code></strong> queries are used to clean the table, remove all the existing records, but not the table itself.</p>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>TRUNCATE&nbsp;TABLE&nbsp;table_name;
</code></pre></div></div>
<h4 id="b-data-manipulation-language-dml-managing-data-within-table-object">B. Data Manipulation Language (DML): managing data within table object.</h4>
<p><strong>1. SELECT</strong></p>
<ul>
<li><strong><code class="highlighter-rouge">SELECT … FROM …</code></strong> is the most basic and commonly used query in SQL. It’s used for retrieving data from a table.</li>
</ul>
<p>A common <strong><code class="highlighter-rouge">SELECT</code></strong> query is broken down into four main parts:</p>
<ul>
<li>SELECT</li>
<li>FROM</li>
<li>WHERE</li>
<li>ORDER BY</li>
</ul>
<p><strong>Let’s look deeper</strong></p>
<ul>
<li>To see data of an entire table:</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT * FROM table_name;
</code></pre></div></div>
<ul>
<li>To see data in some specific columns:</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT column_name(s) FROM table_name;
</code></pre></div></div>
<ul>
<li>To see data from your table based on some conditions, this is the case for <strong><code class="highlighter-rouge">WHERE</code></strong> to be used:</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT column_name(s)
FROM table_name
WHERE condition(s);
</code></pre></div></div>
<p>By using <strong><code class="highlighter-rouge">WHERE</code></strong> in a <strong><code class="highlighter-rouge">SELECT</code></strong> query, we add one or more conditions and restrict the number the records affected by the query.</p>
<p>Or in other words, it’s being a filter to filter out only the records that match the conditions as the result.</p>
<p><strong>Example:</strong></p>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT * FROM students
WHERE state_code = 'CA'
</code></pre></div></div>
<p>That query to show every record from the table students that match the state_code “CA”.</p>
<ul>
<li><strong><code class="highlighter-rouge">ORDER BY</code></strong> is a clause that indicates you want to sort the result set by a particular column either alphabetically or numerically.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT column_name
FROM table_name
ORDER BY column_name ASC | DESC;
</code></pre></div></div>
<p><strong>2. INSERT</strong></p>
<p><strong><code class="highlighter-rouge">INSERT INTO</code></strong> queries are used to insert one or more rows of data (new records) into an existing table.</p>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>INSERT&nbsp;INTO&nbsp;table_name&nbsp;(column_1,&nbsp;column_2,&nbsp;column_3, ...)
VALUES&nbsp;(value_1,&nbsp;value_2,&nbsp;value_3, ...);
</code></pre></div></div>
<p>Example:</p>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>INSERT&nbsp;INTO&nbsp;students&nbsp;(full_name,&nbsp;student_id,&nbsp;state_code)
VALUES&nbsp;(“Alex Jonas”,&nbsp;234,&nbsp;"CA");
</code></pre></div></div>
<p><strong>3. UPDATE</strong></p>
<p><strong><code class="highlighter-rouge">UPDATE</code></strong> queries are used to modify an existing table and update it with new data based on some conditions.</p>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>UPDATE&nbsp;table_name
SET&nbsp;column_1&nbsp;=&nbsp;value_1,&nbsp;column_2&nbsp;=&nbsp;value_2, ...
WHERE&nbsp;condition;
</code></pre></div></div>
<p><strong>4. DELETE</strong></p>
<p><strong><code class="highlighter-rouge">DELETE FROM</code></strong> queries are used to remove the records from a table based on some conditions. <strong><code class="highlighter-rouge">DELETE FROM</code></strong> is similar to <strong><code class="highlighter-rouge">TRUNCATE</code></strong> but it limits the number of rows being affected by the query using the conditions.</p>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>DELETE FROM table_name
WHERE&nbsp;condition;
</code></pre></div></div>
<h4 id="c-aggregate-functions">C. Aggregate Functions</h4>
<ul>
<li><strong><code class="highlighter-rouge">AVG()</code></strong> returns the average value for a numeric column.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT AVG(column_name)
FROM table_name;
</code></pre></div></div>
<ul>
<li><strong><code class="highlighter-rouge">SUM()</code></strong> returns the sum of all the values in a column.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT SUM(column_name)
FROM table_name;
</code></pre></div></div>
<ul>
<li><strong><code class="highlighter-rouge">ROUND()</code></strong> rounds the values in the column to the number of decimal places specified by the integer.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT ROUND(column_name, integer)
FROM table_name;
</code></pre></div></div>
<ul>
<li><strong><code class="highlighter-rouge">MAX()</code></strong> returns the largest value in a column.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT MAX(column_name)
FROM table_name;
</code></pre></div></div>
<ul>
<li><strong><code class="highlighter-rouge">MIN()</code></strong> returns the smallest value in a column.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT MIN(column_name)
FROM table_name;
</code></pre></div></div>
<ul>
<li><strong><code class="highlighter-rouge">COUNT()</code></strong> counts the number of rows where the column is not NULL.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT COUNT(column_name)
FROM table_name;
</code></pre></div></div>
<h4 id="d-additional-clauses-and-functions">D. Additional clauses and functions</h4>
<ul>
<li>You can use <strong><code class="highlighter-rouge">AS</code></strong> to rename a column or table temporarily using an alias on the result view.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT column_name AS 'Alias'
FROM table_name;
</code></pre></div></div>
<ul>
<li>The <strong><code class="highlighter-rouge">BETWEEN</code></strong> operator is used to select the value within a certain range.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT column_name(s)
FROM table_name
WHERE column_name BETWEEN value_1 AND value_2;
</code></pre></div></div>
<ul>
<li><strong><code class="highlighter-rouge">GROUP BY</code></strong> is a clause in SQL that is only used with aggregate functions (<strong>COUNT, MAX, MIN, SUM, AVG</strong>). It is used in collaboration with the SELECT statement to arrange identical data into groups.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT column_name, COUNT(*)
FROM table_name
GROUP BY column_name;
</code></pre></div></div>
<ul>
<li><strong><code class="highlighter-rouge">HAVING</code></strong> is used to replace <strong><code class="highlighter-rouge">WHERE</code></strong> to work with aggregate functions. <strong><code class="highlighter-rouge">WHERE</code></strong> clause introduces a condition on individual rows; <strong><code class="highlighter-rouge">HAVING</code></strong> clause introduces a condition on aggregations.</li>
</ul>
<p><strong><code class="highlighter-rouge">HAVING</code></strong> is typically used with <strong><code class="highlighter-rouge">GROUP BY</code></strong>.</p>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT column_name, COUNT(*)
FROM table_name
GROUP BY column_name
HAVING COUNT(*) &gt; value;
</code></pre></div></div>
<ul>
<li><strong><code class="highlighter-rouge">IS NULL</code></strong> and <strong><code class="highlighter-rouge">IS NOT NULL</code></strong> are used to test whether a column value is empty or not.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT column_name(s)
FROM table_name
WHERE column_name IS NULL;
</code></pre></div></div>
<ul>
<li><strong><code class="highlighter-rouge">LIKE</code></strong> is a special operator used with the WHERE clause to search for a specific pattern in a column.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT column_name(s)
FROM table_name
WHERE column_name LIKE %pattern;
</code></pre></div></div>
<ul>
<li>You can use <strong><code class="highlighter-rouge">LIMIT</code></strong> to specify the maximum number of records you want to show in a result set.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT *
FROM table_name
LIMIT number;
</code></pre></div></div>
<ul>
<li><strong><code class="highlighter-rouge">OR</code></strong> is used to combine two or more conditions in a where clause. The results have to match at least one of the conditions specified.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT *
FROM table_name
WHERE condition_1
   OR condition_2;
</code></pre></div></div>
<ul>
<li><strong><code class="highlighter-rouge">SELECT DISTINCT</code></strong> returns unique values in the specified column(s).</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT DISTINCT column_name
FROM table_name;
</code></pre></div></div>
<ul>
<li>An <strong><code class="highlighter-rouge">OUTER JOIN</code></strong> will combine rows from different tables even if the join condition is not met. Every row in the left table is returned in the result set, and if the join condition is not met, then NULL values are used to fill in the columns from the right table.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT column_name(s)
FROM table_1
LEFT JOIN table_2
  ON table_1.column_name = table_2.column_name;
</code></pre></div></div>
<ul>
<li>An <strong><code class="highlighter-rouge">INNER JOIN</code></strong> will combine rows from different tables if the join condition is true.</li>
</ul>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>SELECT column_name(s)
FROM table_1
JOIN table_2
  ON table_1.column_name = table_2.column_name;
</code></pre></div></div>
<hr>