Telepitési lépések : Töltse le a a code gombra kattintva egy zip fileban . Csomagolja ki a filet majd nyomjon a mappára egy jobb klikket es a git bash here-re nyomjon rá. (ehhez szükséges letölteni a gitet). Mindenképp töltse le a Xamppot . Majd az alábbi parancsokat irja bele :

composer install
npm install --force
npm run dev
cp .env.example .env
php artisan key:generate
php artisan migrate
bootstrap telepitése : Nyisaa meg vs code-al a programok nyomjon fent a new terminalra es ott irja az alabbi parancsokat:

composer install
composer require laravel/ui --dev
php artisan ui bootstrap
npm install --force
npm run dev
Ezutan php artisan serve-el indítja el a servert amit a localhost:8000-es porton el ér(a böngésző fent lévő kereső motorába kell beírni), a home gombra kattintva már tud is bejelentkezni és regisztrálni is belépve megnézheti az itemeket ki listázva amin tud torolni módositani és a részleteket is megnézheti róla valamint egy másik fülon tud itemet hozzáadni . Az összehasonlítás fül meg nem áll rendelkezésre .

Az a View/item-ben találhatóak a megjelentitett  nézetek 
1. A create.blade.php : felel az új itemek felvételéért .
2. Az item.blade.php : ki listázza az itemeket és ezeken van egy módosítás törlés es részleteket megjelenítésé .
  --Felhasznált react componensek ItemDetailModal,ItemList,(osszehasonlit --ez még nem készült el ).jsx állományok .
3. Az edit.blade.php : az itemek módosítóra ad lehetőséget .
4. A delete-button.blade.php meg method delete-et kuld amivel törli az egyik itemet .
5. A show.blade.php : pedig a részleteket jeleníti meg .
6. osszehasonlit.blade.php : még fejlesztés alatt áll.


