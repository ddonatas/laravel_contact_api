<h1> RESTful API ant Laravel su HTML+JS Frontend</h1>
Pavyzdyje sukuriama DB su laukais: vardas ir el. paštas. <br>
Kodas TIK išveda esamus įrašus, todėl paleidus reikia įterpti 2-3 įrašus per pvz phpMyadmin.<br>
Paleisti reikia per vidinį serverį php artisan serve <br>
Naršyklėje pradinis adresas http://localhost:8000/contact.html<br>
API adresas http://localhost:8000/api/contacts
<br><br>
REST API maršrutai:
Metodas       Kelias	Veiksmas
1.	GET	/api/contacts	Sąrašas
2.	GET	/api/contacts/{id}	Vienas
3.	POST	/api/contacts	Kurti
4.	PUT	/api/contacts/{id}	Atnaujinti
5.	DELETE	/api/contacts/{id}	Ištrinti


