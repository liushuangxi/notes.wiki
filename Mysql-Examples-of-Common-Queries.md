* ### 3.6.1 The Maximum Value for a Column

* ### 3.6.2 The Row Holding the Maximum of a Certain Column

* ### 3.6.3 Maximum of Column per Group

* ### 3.6.4 The Rows Holding the Group-wise Maximum of a Certain Column

* ### 3.6.5 Using User-Defined Variables
<pre>
mysql> SELECT @min_price:=MIN(price),@max_price:=MAX(price) FROM shop;
mysql> SELECT * FROM shop WHERE price=@min_price OR price=@max_price;
</pre>

* ### 3.6.6 Using Foreign Keys

* ### 3.6.7 Searching on Two Keys
  * The one tricky case is that of searching on two different keys combined with OR:
  * You can also solve the problem efficiently by using a UNION that combines the output of two separate SELECT statements.

* ### 3.6.8 Calculating Visits Per Day

* ### 3.6.9 Using AUTO_INCREMENT