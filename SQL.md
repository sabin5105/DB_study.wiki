<h2> SQL </h3>
<hr>
<h3> Basic Types </h3>
<ul>
  <li> <b>char</b>(n) : A fixed-length character string with user-specified length n. </li>
  <li> <b>varchar</b>(n) : A variable-length character string with user-specified maximum length n. </li>
  <li> <b>int</b> : An integer (a finite subset of the integers that is machine dependent). </li>
  <li> <b>smallint</b> : A small integer (a machine-dependent subset of the integer type). </li>
  <li> <b>numeric(p,d)</b> : A fixed-point number with userr-specified precision. ex) numeric(3,1) allows 44,5 not 444.5</li>
  <li> <b>real, double precision</b> : Floating-point and double-precision floating-point numbers with machine-dependent precision. </li>
  <li> <b>float</b> : A floating-point number with precision of at least n digits. </li>
</ul>
<h3> Basic Schema definition </h3>
<img src = "https://data36.com/wp-content/uploads/2018/03/create-table-postgresql-extra-parameters-1024x412.png" alt = "create_table" weight = "250" height = "250">create table
<ul>
  <li> primary key : the primary-key specification says that attributes A<span style = "font-size:1em;">j1</span>
