# API:
* **Tworzenie nowego użytkownika:**

> metoda http: POST 

> w body ma być nazwa nowego użytkownika

> adres: http://localhost:8080/users

> Można użyć na przykład narzędzia curl:
 `curl -X POST -i http://localhost:8080/users/ --data roman`

***
* **Tworzenie nowej grupy:**

> metoda http: POST 

> w body ma być nazwa nowej grupy

> adres: http://localhost:8080/groups

> Można użyć na przykład narzędzia curl:
 `curl -X POST -i http://localhost:8080/groups/ --data muzyka`

***
* **Przypisanie użytkownika do grupy:**

> metoda http: POST 

> w body ma być nazwa użytkownika

> adres: http://localhost:8080/groups/{grupa_do_ktorej_ma_byc_przypisany_uzytkownik}/users

> Można użyć na przykład narzędzia curl:
 `curl -X POST -i http://localhost:8080/groups/muzyka/users --data roman`

***
* **Usunięcię użytkownika z grupy:**

> metoda http: DELETE 

> body puste

> adres: http://localhost:8080/groups/{grupa_z_ktorej_ma_byc_usuniety_uzytkownik}/users/{nazwa_uzytkownika_ktory_ma_byc_usuniety}

> Można użyć na przykład narzędzia curl:
 `curl -X DELETE -i http://localhost:8080/groups/muzyka/users/roman`

***
* **Wysłanie wiadomości do grupy:**

> metoda http: POST 

> w body ma być wiadomość

> adres: http://localhost:8080/groups/{grupa_do_ktorej_ma_byc_wyslana_wiadomosc}/sendMessage

> Można użyć na przykład narzędzia curl:
 `curl -X POST -i http://localhost:8080/groups/muzyka/sendMessage --data 'Wiadomosc do grupy'`

***
* **Wysłanie wiadomości do jednego użytkownika:**

> metoda http: POST 

> w body ma być wiadomość

> adres: http://localhost:8080/users/{uzytkownik_do_ktorego_ma_byc_wyslana_wiadomosc}/sendMessage

> Można użyć na przykład narzędzia curl:
 `curl -X POST -i http://localhost:8080/users/roman/sendMessage --data 'Wiadomosc do Romana'`