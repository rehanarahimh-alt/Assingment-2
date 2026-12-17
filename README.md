# Assingment-2
Excel assignment
What was fixed:                                                                                                                                                                       1)Mising values: -price-3missing: Headphonees Sony(07-JUN-UK),Camping Tent Coleman(14-AUG-US),Sunglasses Ray-Ban(03-JUN-CA)                                                              -Kept blank,not 0-0 would ruin Average.                                                                                                            .Category-4 missing
2)Inconsistent data: -product name-5 lower case                                                                                                                                            -category typo-5rows
3)duplicates-3 removed
4)split&merge  :manufacturing date-=DATE(2024,MONTH(DATEVALUE(MID(A2,4,3)&"1")),LEFT(A2,2)).   (PRODUCT ID has no year,so 2024 assumed for DD-MM-YYY format                          -Country code:=RIGHT(A2,2)  -Product Brand:=C2&" "&B2
5)NUMBER FORMATTING: -Price To Currency     -manufacturing date-DD-MM-YYYY
6)Conditional formatting: - price-Data Bars    -Category>Highlited orange
