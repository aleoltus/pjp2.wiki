Nazwa i akronim projektu:
Snake – Gra 
SG	Zleceniodawca:
Projekt własny	Zleceniobiorca:
PG, WFTiMS, PJP2
Numer zlecenia: 
PG-WFTiMS-PJP2	Kierownik projektu:
Aleksandra Ołtuszyk	Opiekun projektu:
Dr. Inz. Patryk Jasik
Mgr. Inż. Ewa Erdmann

Specyfikacja Wymagań Systemowych (SWS)	Nr wersji: 1
Odpowiedzialny za dokument:
Aleksandra Ołtuszyk	Data pierwszego sporządzenia: 12.11.16
	Data ostatniej aktualizacji: 12.11.16
Historia dokumentu
Wersja	Opis modyfikacji	Rozdział / strona	Autor modyfikacji	Data
1	Wstępna wersja	całość	Aleksandra Ołtuszyk	12.11.16
1	Wprowadzenie – o dokumencie
1.1	Cel i zakres dokumentu
•	Celem dokumentu jest określenie wymagań funkcjonalnych i niefunkcjonalnych dotyczących projektu. W dokumencie jest zawarty opis udziałowców projektu, jak i są opisani klienci wewnętrzni i zewnętrzni. Ponad to dokument ten zawiera opis funkcjonalności budowanego systemu, oraz są określone kryteria akceptacji budowanego systemu stwierdzające to kiedy projekt można uznać za gotowy ( niekoniecznie ukończony ).
•	Celem dokumentu jest również przedstawienie szczegółów technicznych budowanego systemu dla udziałowców i klientów.
1.2	Odbiorcy
•	Mgr. Inż. Ewa Erdmann
•	Dr. Inż. Patryk Jasik
•	Aleksandra Ołtuszyk
1.3	Terminologia
•	PG – Politechnika Gdańska. 
•	WFTIMS – Wydział Fizyki technicznej i Matematyki stosowanej.
•	PJP2 – proceduralne języki programowania 2
•	C++  – język programowania używany w projektowaniu aplikacji.
•	Allegro5– biblioteka graficzna służąca do przetwarzania grafiki 
•	Visual Studio – środowisko programistyczne.
•	W{nr.} – wymaganie o numerze {nr.}
•	WF{nr.} – wymaganie funkcjonalne o numerze {nr.}
•	WNF{nr.} – wymaganie niefunkcjonalne o numerze {nr.}
•	WO{nr.} – wymaganie ogólne o numerze {nr.}
•	WFI{nr.} – wymaganie funkcjonalne interfejsu o numerze {nr.}
•	WŚD{nr.} – wymaganie na środowisko docelowe o numerze {nr.}
•	WPW{nr.} – wymaganie dotyczące procesu wytwarzania o numerze {nr.}
•	WWI{nr.} – wymaganie funkcjonalne dotyczące istniejącej infrastruktury o numerze {nr.}
•	Fps – (frames per seconds) ilość wyświetlanych klatek obrazu na sekundę.
•	Snake – obiekt, posługiwany w grze (wąż)
•	Monster – obiekt w grze (potwór)

2	Klienci i ich potrzeby
2.1	Klienci wewnętrzni
•	Mgr. Inż. Ewa Erdmann
2.2	Klienci zewnętrzni
•	Dr. Inż. Patryk Jasik 
3	Projekt w kontekście – udziałowcy i relacje z nimi
3.1	Udziałowcy 
•	 

KARTA UDZIAŁOWCA
Identyfikator:	•	UOB 01
Nazwa:	•	Aleksandra Ołtuszyk
Opis:	•	Jest to osoba odpowiedzialna za implementację i tworzenie algorytmów.  Programista, tester. Budowa aplikacji oraz dokumentacji technicznej.
Typ udziałowca:	•	Ożywiony bezpośredni
Punkt widzenia:	•	Kierownik projektu
Reprezentant:	•	Dokument specyfikacji wymagań systemowych
Ograniczenia:	•	Nie wpływa na tworzenie i wykonywanie testów do aplikacji.
Historia:	•	
Wymagania:	•	WF01, WF02, W03, WF04
•	





KARTA UDZIAŁOWCA
Identyfikator:	•	UNB 02
Nazwa:	•	Allegro5
Opis:	•	Biblioteka służąca do wyświetlania grafiki  
Typ udziałowca:	•	Nieożywiony, bezpośredni
Punkt widzenia:	•	Biblioteka graficzna.
Reprezentant:	•	Strona internetowa www.allegro.org
Ograniczenia:	•	Wpływa na budowę programu
Historia:	•	
Wymagania:	•	WF- wszystkie
•	



KARTA UDZIAŁOWCA
Identyfikator:	•	UNP 03
Nazwa:	•	Microsoft
Opis:	•	Dostarcza środowisko programistyczne visual studio wraz z pakietem do tworzenia aplikacji 
Typ udziałowca:	•	Nieożywiony, pośredni.
Punkt widzenia:	•	Deweloper środowiska programistycznego.
Reprezentant:	•	Strona internetowa www.microsoft.com
Ograniczenia:	•	Nie wpływa na działanie algorytmów
Historia:	•	
Wymagania:	•	WF – wszystkie, WI01, WI02
4	Wymagania
•	Ważny, średni, niski.
4.1	Wymagania ogólne
•	Użytkownik posiadający program „Snake - Gra” ze względu na budowę gry będzie musiał posiadać klawiaturę. Ruch węża jest sterowany za pomocą strzałek. Myszka nie jest obsługiwana. 
•	Gra będzie wydawana na podstawie freeware. 
4.2	Wymagania funkcjonalne
4.2.1	Funkcje/usługi
KARTA WYMAGANIA
Identyfikator:	•	WF01	Priorytet:	•	Ważny
Nazwa:	•	Graj i Koniec
Opis / uzasadnienie:	•	Użytkownik będzie miał możliwość wyboru zakładki graj, dzięki której przejdzie do nowej gry.
Zakładka koniec do wyjścia z gry
Dane wejściowe:	•	Waż do wyboru
Warunki początkowe:	Ilość punktów wyzerowana
Warunki końcowe:	Zdobyta ilość punktów przez użytkownika
Sytuacje wyjątkowe:	Nieprawidłowy format plików, bądź błąd przy odczycie 
Przy wystąpieniu wyżej wymienionego błędu nie można przejść do etapu graj
Efekty uboczne:	Program nie działa.
Czynności równoczesne:	•	Żadne.
Stabilność:	•	Nie można zmienić tego wymagania, ze względu na jego najwyższy priorytet.
Udziałowiec:	•	Aleksandra Ołtuszyk
Źródło:	•	Program napisany przez osobę za to odpowiedzialną
Odpowiedzialny:	•	Aleksandra Ołtuszyk
Wymagania powiązane:	•	
Historia zmian:	•	
•	

Identyfikator:	•	WF02	Priorytet:	•	Ważny
Nazwa:	•	Ranking
Opis / uzasadnienie:	•	Program ma prawidłowo wyświetlać ilość zdobytych punktów przez najlepsze 10 osób.
Dane wejściowe:	•	Ilość punktów
Warunki początkowe:	Ilość osób najlepszych. 
Warunki końcowe:	Wybrana ilość najlepszych 10 osób 
Sytuacje wyjątkowe:	Zle zliczane punkty
Efekty uboczne:	Wyświetlenie złej ilości osób bądź nieprawidłowe wyniki
Czynności równoczesne:	•	brak
Stabilność:	•	Nie można zmienić tego wymagania, ze względu na jego najwyższy priorytet.
Udziałowiec:	•	Aleksandra Ołtuszyk
Źródło:	•	Program napisany przez osobę za to odpowiedzialną
Odpowiedzialny:	•	Aleksandra Ołtuszyk
Wymagania powiązane:	•	WF01
Historia zmian:	•	
•	

Identyfikator:	•	WF03	Priorytet:	•	Ważny
Nazwa:	•	Wyświetlanie załadowanego obiektu czyli wybranego węża przez użytkownika 
Opis / uzasadnienie:	•	Użytkownik ma do wyboru węzą, którym chce się poruszać w czasie gry
Dane wejściowe:	•	Wybrane modele węża
Warunki początkowe:	
Warunki końcowe:	Model jest prawidłowo wyświetlony.
Sytuacje wyjątkowe:	Wybrany model jest nieprawidłowy
Efekty uboczne:	Model nie zostanie wyświetlony.
Czynności równoczesne:	•	Zerowanie się punktów na wejściu
Stabilność:	•	Nie można zmienić tego wymagania, ze względu na jego najwyższy priorytet.
Udziałowiec:	•	Aleksandra Ołtuszyk
Źródło:	•	Program napisany przez osobę za to odpowiedzialną
Odpowiedzialny:	•	Aleksandra Ołtuszyk
Wymagania powiązane:	•	W01
Historia zmian:	•	
•	

Identyfikator:	•	WF04	Priorytet:	•	Ważny
Nazwa:	•	Zapis ilości punktów przez użytkownika
Opis / uzasadnienie:	•	Użytkownik ma możliwość zobaczenia ilości zdobytych punktow
Dane wejściowe:	•	Punkty
Warunki początkowe:	
Warunki końcowe:	Wyświetlane ilości punktów 
Sytuacje wyjątkowe:	Niepoprawne wyświetlanie punktów
Efekty uboczne:	Zła ilość punktów łączy się ze złym wyświetlaniem rankingu
Czynności równoczesne:	•	Użytkownik może zdobywać nowe punkty oraz dalej kontynuować grę
Stabilność:	•	Wymaganie o priorytecie najwyższym więc musi być zrobione. 
Udziałowiec:	•	Aleksandra Ołtuszyk
Źródło:	•	Program napisany przez osobę za to odpowiedzialną
Odpowiedzialny:	•	Aleksandra Ołtuszyk
Wymagania powiązane:	•	WF01, WF02, WF03
Historia zmian:	•	
•	

Identyfikator:	•	WF05	Priorytet:	•	Ważny
Nazwa:	•	Zapis imienia przez użytkownika
Opis / uzasadnienie:	•	Użytkownik ma możliwość wpisania swojego imienia
Dane wejściowe:	•	imię
Warunki początkowe:	
Warunki końcowe:	Wyświetlane imienia
Sytuacje wyjątkowe:	Niepoprawne wyświetlanie imienia
Efekty uboczne:	Zła ilość punktów łączy się ze złym wyświetlaniem rankingu
Czynności równoczesne:	
Stabilność:	•	Wymaganie o priorytecie najwyższym więc musi być zrobione. 
Udziałowiec:	•	Aleksandra Ołtuszyk
Źródło:	•	Program napisany przez osobę za to odpowiedzialną
Odpowiedzialny:	•	Aleksandra Ołtuszyk
Wymagania powiązane:	•	WF01, WF02, WF03
Historia zmian:	•	

Istniejąca infrastruktura
•	
Identyfikator:	•	WII01	Priorytet:	•	Wysoki
Nazwa:	•	Wykorzystanie platformy Github jako repozytorium dla projektu.
Opis / uzasadnienie:	•	Twórcy aplikacji wykorzystują platformę Github ze względu na otwartość tej platformy oraz prostotę jej użytkowania i stabilność.
•	

Identyfikator:	•	WII02	Priorytet:	•	Wysoki
Nazwa:	•	Wykorzystanie środowiska programistycznego Visual Studio.
Opis / uzasadnienie:	•	Środowisko visual studio dostarcza niezbędnego środowiska developerskiego oraz bardzo przejrzystego środowiska programistycznego pozwalającego na wygodne tworzenie i zarządzanie projektem
•	
4.2.2	Interfejs z otoczeniem
Identyfikator:	•	WFI01	Priorytet:	•	Wysoki
Nazwa:	•	Prawidłowego działanie programu
Opis / uzasadnienie:	Program powinien działać prawidłowo według tego co robi użytkownik.
Aplikacja ta powinna zawierać następującą minimalną listę komponentów
1)	Przyciski
a)	Nowa Gra
b)	Ranking
c)	Koniec
Dane wejściowe:	•	Wczytany model.
Warunki początkowe:	Wokół komponentu  znajduję się ramka. Użytkownik na wstępie widzi szaro – biały napis
Warunki końcowe:	Po przesunięciu na wybrany komponent kolor tekstu zmienia się na czerwony 
Sytuacje wyjątkowe:	Zły napis.
Efekty uboczne:	Komponent nie jest wczytany. Zły zapis. 
Czynności równoczesne:	
Stabilność:	•	Brak zmian
Udziałowiec:	•	Aleksandra Ołtuszyk
Źródło:	
Odpowiedzialny:	•	Aleksandra Ołtuszyk
Wymagania powiązane:	•	WF01, WF02, WF03, WF04, 
Historia zmian:	•	
•	

Identyfikator:	•	WFI02	Priorytet:	•	Wysoki
Nazwa:	•	Kierowanie obiektem (wężem) za pomocą klawiatury
Opis / uzasadnienie:	•	Użytkownik ma możliwość poruszania się wybranym wężem za pomocą klawiatury

1)	Strzałka w górę – przesuń do góry
2)	Strzałka w dół – przesuń na dół
3)	Strzałka w lewo – przesuń w lewo
4)	Strzałka w prawo – przesuń w prawo
5)	ESC-  wyjście z gry
Czynności równoczesne:	•	Wyświetlana gra
Stabilność:	•	Wymaganie może zostać nieznacznie zmodyfikowane w przyszłości. 
Udziałowiec:	•	Aleksandra Ołtuszyk
Źródło:	•	
Odpowiedzialny:	•	Aleksandra Ołtuszyk
Wymagania powiązane:	•	WF01, WF02, WF03
Historia zmian:	•	

Identyfikator:	•	WFI03	Priorytet:	•	Wysoki
Nazwa:	•	Kierowanie obiektem (wężem) za pomocą myszki
Opis / uzasadnienie:	•	Użytkownik ma możliwość poruszania się wybranym wężem za pomocą myszy. 
Po kliknięciu w wybraną opcję, gra zachowuje się zgodnie z oczekiwaniem użytkownika Snake nie porusza się za pomocą myszy
Czynności równoczesne:	•	Wyświetlana gra
Stabilność:	•	Wymaganie może zostać nieznacznie zmodyfikowane w przyszłości. 
Udziałowiec:	•	Aleksandra Ołtuszyk
Źródło:	•	
Odpowiedzialny:	•	Aleksandra Ołtuszyk
Wymagania powiązane:	•	WF01, WF02, WF03
Historia zmian:	•	

4.3	Wymagania niefunkcjonalne
•	

Identyfikator:	•	WNF01	Priorytet:	•	Średni
Nazwa:	•	Szybkość programu
Opis / uzasadnienie:	•	Program ze względu na swoją prostotę będzie szybki w użyciu
Sytuacje wyjątkowe:	 Nie są zależne od programu
Stabilność:	•	Szybka
•	

Identyfikator:	•	WNF02	Priorytet:	•	Średni
Nazwa:	•	Łatwość użytkowania programu
Opis / uzasadnienie:	•	Program ze względu na swoją prostotę jest łatwy w użyciu.
Program mogą używać osoby powyżej 5 roku życia.
•	

4.4	Wymagania dziedzinowe
4.5	Wymagania na środowisko docelowe
Identyfikator:	•	WŚD01	Priorytet:	•	Ważny
Nazwa:	•	Wymagania dotyczące systemu.
Opis / uzasadnienie:	•	Do użytkowania aplikacji wymagane jest system operacyjny windows 7,8,8.1,10 32bit/64bit
•	

Identyfikator:	•	WŚD02	Priorytet:	•	Ważny
Nazwa:	•	Wymagania dotyczące środowiska sprzętowego.
Opis / uzasadnienie:	•	Wymagania zalecane:
•	Procesor:  intel core i5 5gen (lub inny obsługujący Allegro w wersji co najmniej 5)
•	Pamięć RAM: co najmniej 2GB
•	Karta graficzna: Nvidia GeForce 940m (lub inna obsługująca allegro)
•	Klawiatura
•	
•	Wymagania mogą się zmienić 
•	
4.6	Wymagania dotyczące procesu wytwarzania
Identyfikator:	•	WPW01	Priorytet:	•	Ważny
Nazwa:	•	Czas przeznaczony na projekt.
Opis / uzasadnienie:	•	Zakładany czas wykonania projektu posiadającego „kryteria akceptacji rozwiązania” podane poniżej wynosi maksymalnie 4 tygodnie. 
•	




Identyfikator:	•	WPW02	Priorytet:	•	Średni
Nazwa:	•	Cechy projektu.
Opis / uzasadnienie:	•	Projekt jest otwarty dla wszystkich. Jest możliwość zajrzenia do kodu źródłowego ze względu na zastosowane repozytorium plików GitHub. 
•	

5	Kryteria akceptacji rozwiązania	
•	Wczytanie gry
•	Wyświetlenie menu wraz z zaprogramowanymi komponentami
•	Wyświetlenie ilości punktów
•	Stworzenie modeli węza. Prawidłowe wyświetlenie w grze. Prawidłowa gra.
•	Wpisywanie przez użytkownika swojego imienia
•	Stworzenie rankingu
		

