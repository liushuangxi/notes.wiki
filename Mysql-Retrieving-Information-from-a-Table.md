* ### 3.3.4.1 Selecting All Data

* ### 3.3.4.2 Selecting Particular Rows
  * String comparisons normally are case-insensitive

* ### 3.3.4.3 Selecting Particular Columns

* ### 3.3.4.4 Sorting Rows
  * You can force a case-sensitive sort for a column by using BINARY like so: ORDER BY BINARY col_name

* ### 3.3.4.5 Date Calculations
  * TIMESTAMPDIFF(), YEAR(), MONTH(), DAYOFMONTH(), MONTH()
  * The query uses death IS NOT NULL rather than death <> NULL because NULL is a special value that cannot be compared using the usual comparison operators.

* ### 3.3.4.6 Working with NULL Values
  * Two NULL values are regarded as equal in a GROUP BY
  * When doing an ORDER BY, NULL values are presented first if you do ORDER BY ... ASC and last if you do ORDER BY ... DESC

* ### 3.3.4.7 Pattern Matching
<pre>
_     　　match any single character
%     　　match an arbitrary number of characters
LIKE　　　comparison operators
NOT LIKE comparison operators
</pre>

   * If you really want to force a REGEXP comparison to be case sensitive, use the BINARY keyword to
make one of the strings a binary string.

* ### 3.3.4.8 Counting Rows
   * If you name columns to select in addition to the COUNT() value, a GROUP BY clause should be present that names those same columns

* ### 3.3.4.9 Using More Than one Table
