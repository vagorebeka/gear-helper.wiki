Metódus, végpont: GET /api/user<br>
Eredmény: user lista megjelenítése

Metódus, végpont: GET /api/user/{id}<br>
Eredmény: megadott id-jú user adatainak megjelenítése

Metódus, végpont: POST /api/user<br>
Várt paraméter: body-ban új user adatai (name string, email string, password string)<br>
Eredmény: új user felvétele

Metódus, végpont: PUT /api/user/{id}<br>
Várt paraméter: módosítandó user id-ja, body-ban az új adatok<br>
Eredmény: user módosítása

Metódus, végpont: PATCH /api/user/{id}<br>
Várt paraméter: módosítandó user id-ja, body-ban az új adatok<br>
Eredmény: user módosítása

Metódus, végpont: DELETE /api/user/{id}<br>
Várt paraméter: törlendő user id-ja<br>
Eredmény: user törlése az adatbázisból

Metódus, végpont: GET /api/item<br>
Eredmény: item lista megjelenítése

Metódus, végpont: GET /api/item/{id}<br>
Eredmény: megadott id-jú item adatainak megjelenítése

Metódus, végpont: POST /api/item<br>
Várt paraméter: body-ban új item adatai (name string, stat 1 string, stat 1 amount int, stat 2 string, stat 2 amount int, stat 3 string, stat 3 amount int, slot string, material int)<br>
Eredmény: új item felvétele

Metódus, végpont: PUT /api/item/{id}<br>
Várt paraméter: módosítandó item id-ja, body-ban az új adatok<br>
Eredmény: item módosítása

Metódus, végpont: PATCH /api/item/{id}<br>
Várt paraméter: módosítandó item id-ja, body-ban az új adatok<br>
Eredmény: item módosítása

Metódus, végpont: DELETE /api/item/{id}<br>
Várt paraméter: törlendő item id-ja<br>
Eredmény: item törlése az adatbázisból
