<h2> CH2 KEYS
<h3>Super Key</h3>
<p>
<b>Super Key</b> is defined as a set of attributes within a table that can uniquely identify each record within a table. Super Key is a superset of Candidate key.</p>
<blockquote>In the table defined above super key would include <code>student_id</code>, <code>(student_id, name)</code>, <code>phone</code> etc.</blockquote>
<hr>
<h3>Candidate Key</h3>
<p>
Candidate keys are defined as the minimal set of fields which can uniquely identify each record in a table. It is an attribute or a set of attributes that can act as a Primary Key for a table to uniquely identify each record in that table. There can be more than one candidate key.</p>
<p>In our example, <code>student_id</code> and <code>phone</code> both are candidate keys for table <b>Student</b>.</p>
<ul class="content">
<li>A candiate key can never be NULL or empty. And its value should be unique.</li>
<li>There can be more than one candidate keys for a table.</li>
<li>A candidate key can be a combination of more than one columns(attributes).</li>
</ul>
<hr>
<h3>Primary Key</h3>
<p>Primary key is a candidate key that is most appropriate to become the main key for any table. It is a key that can uniquely identify each record in a table.</p>
<p>For the table <b>Student</b> we can make the <code>student_id</code> column as the primary key.</p>
<hr>
* Foreign Key : a field (or collection of fields) in one table that refers to the <b>Primary key</b> in another table.
<hr>
<h3>Schema Diagrams</h3>
<p>A database schema, along with primary ket and foreign-key constraints, can be depicted by schema diagrams.
<p><img src = "https://media.cheggcdn.com/media/ab2/ab2ae681-a3fe-4b75-a00a-fb8c264ebd26/php6z8bhY.png" weight = "350" height = "350" style=” display:block;” alt = "Schema diagram for the university"></p>
<li> Schema diagram for the university database.
<hr>