Telepitési lépések :
Töltse le a a code gombra kattintva egy zip fileban .
Csomagolja ki a filet majd nyomjon a mappára egy jobb klikket es a git bash here-re nyomjon rá. (ehhez szükséges letölteni a gitet).
Mindenképp töltse le a Xamppot .
Majd az alábbi parancsokat irja bele : 
1. composer install 
2. npm install --force
3. npm run dev
4. cp .env.example .env
5. php artisan key:generate
6. php artisan migrate

bootstrap telepitése : 
Nyisaa meg vs code-al a programok nyomjon fent a new terminalra es ott irja az alabbi parancsokat:

1. composer install 
2. composer require laravel/ui --dev 
3. php artisan ui bootstrap 
4. npm install --force 
5. npm run dev 


Ezutan php artisan serve-el indítja el a servert amit a localhost:8000-es porton el ér(a böngésző fent lévő kereső motorába kell beírni),
a home gombra kattintva már tud is bejelentkezni és regisztrálni is  belépve megnézheti az itemeket ki listázva amin tud torolni módositani és a részleteket is megnézheti róla valamint egy másik fülon tud itemet hozzáadni . Az összehasonlítás  fül meg nem áll rendelkezésre .


