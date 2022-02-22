# Första veckan

Vi har gått igenom SQL kommandon.

Övning till onsdagen 22 feb 2022:

1. Visa all information som finns i tabellen artiklar_tbl.   
`SELECT * FROM artiklar_tbl;`

2. Visa artikelnummer och artikelnamn för alla artiklar där lagret är över
500 stycken.   
`SELECT * FROM artiklar_tbl WHERE lagerantal >= '500';`   
 // eller //    
` SELECT artnr, artnamn FROM artiklar_tbl WHERE lagerantal > 500;`

3. Visa all information om artiklar som har ”natt” som del av namnet.   
`SELECT * FROM artiklar_tbl WHERE Artnamn LIKE '%natt%'; `

4. Visa namn och postnummer för alla leverantörer som har postadress
Lomma.  
`SELECT * FROM leverantor_tbl; (<-- för att få se hela innehållet i tabellen)`   
`SELECT Namn, Postnr FROM leverantor_tbl WHERE postort = 'Lomma';`

5. Visa all information om alla artiklar och de skall vara sorterade på
artikelnamn i alfabetisk ordning. Samma namn skall de sorteras på priset
i andra hand så att det dyraste hamnar överst.   
`SELECT * FROM artiklar_tbl
--> ORDER BY Artnamn, Utpris DESC;` ??   
*dyraste priset hamnar ej överst

6. Vilket är det lägsta utpriset som någon artikel har? Skriv dit rubriken
”Lägsta försäljningspriset”.  
`SELECT MIN(Utpris) AS LägstaFörsäljningspriset
--> FROM artiklar_tbl;`  
*funkar utan citattecken här...  
**går även att skriva såhär i en sammansatt rad: SELECT MIN(Utpris) AS LägstaFörsäljningspriset FROM artiklar_tbl;)

7. Det utpris till kund som är lagrat är exklusive moms. Visa artikelnummer,
namn på artikel, utpris samt en kolumn för utpris inklusive moms.   
`SELECT Artnr, Artnamn, Utpris, Utpris * 1.25 AS InklMoms FROM artiklar_tbl;`  