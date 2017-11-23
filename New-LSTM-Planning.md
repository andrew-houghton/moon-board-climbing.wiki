= Network input output =

== Possible hold formats ==
Hold refers to the plastic grips which are attached to the moon board.
They are aranged in a grid pattern, and can be either included or not included in the climb.
Each hold has a row and column in the grid.
=== One-hot ecoding ===
Use a bit for every column and every row. Turn one of the column bits and one of the row bits on to represent a climb.

=== Co-ordinate encoding ===
Use an X and Y value to represent positions on the board.

== Input padding ==
=== Padding bit ===
Use a bit as a flag for whether a hold is a padding hold (eg. if a hold is a part of the climb then the bit is one otherise 0)

=== Default value ===
Use a default value (eg -1, -1 co-ordinate) for all padding holds