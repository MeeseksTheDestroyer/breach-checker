# Zadanie 9

## 1. Metryki usługi `log`

Linie `log_attempts_total` z wyniku `wget`:

log_attempts_total{found="false"} 2.0
log_attempts_total{found="true"} 1.0


Wartości z panelu w Grafanie (Table view):

- `found="true"`: TODO
- `found="false"`: TODO

Etykietą licznika jest tylko `found`, bo prefiks skrótu mówi coś o sprawdzanym haśle: w metrykach trafiłby do Prometheusa i Grafany, gdzie widzi go każdy z dostępem do monitoringu, a pięć znaków SHA-1 popularnego hasła łatwo dopasować (np. `7c4a8` pasuje do skrótu hasła `123456`). Drugi powód to liczba szeregów czasowych: każda wartość etykiety tworzy w Prometheusie osobny szereg, więc `found` daje 2 szeregi, a `hash_prefix` ma 16^5, czyli ok. 1 mln możliwych wartości (razy 2 dla `found`), co zapchałoby pamięć i dysk Prometheusa. Licznik istnieje tylko w pamięci procesu w kontenerze, więc gdy `docker compose up -d --build log` zbuduje zmieniony obraz, Compose tworzy nowy kontener i licznik zaczyna od zera (Prometheus traktuje to jako reset licznika, który `rate()` i `increase()` uwzględniają). Jeśli obraz się nie zmienił, Compose zostawia działający kontener i licznik zostaje.

## 2. Usługa `log` w pipeline

Zielone uruchomienie workflow z jobem `build-log`: TODO: link

Wynik kroku `Usługa log zapisała próbę` z logu joba `verify`:


Backend celowo łapie błędy usługi `log` (`send_to_log`), więc odpowiedź `"found": true` przyjdzie nawet wtedy, gdy obraz `log` z rejestru nie działa albo backend nie może się z nim połączyć. Dopiero wpis z prefiksem `7c4a8` w logu usługi `log` potwierdza, że ten obraz wystartował i odebrał próbę od backendu przez sieć Compose.

## 3. Cache - szybko, ale nieaktualnie

Skrót hasła `Kot-w-Kapeluszu-2026`: `bc45408273d7e1914b741c3407b0b559764f7876`.

1. Sprawdzenie skrótu, którego nie ma w bazie:


{
  "found": false
}


2. Dodanie skrótu do bazy i ponowne sprawdzenie (to samo polecenie `curl`):


INSERT 0 1

3. Czas życia klucza w Redisie:

(integer) 268


4. Usunięcie klucza i ponowne sprawdzenie:

(integer) 1


5. Sprawdzenie przy zatrzymanym Redisie:

{
  "found": true
}
 czas: 0.028324s

6. Linie `check: hash=...` z logów backendu (potem `docker compose start redis`):




Backend odpowiadał `false`, bo pierwsze sprawdzenie zapisało w Redisie wynik `"0"` na 300 sekund, a `find_cached` przy trafieniu w cache w ogóle nie pyta bazy, więc `INSERT` nie zmieniał odpowiedzi aż do wygaśnięcia albo usunięcia klucza. Można to naprawić, usuwając klucz z Redisa w tym samym miejscu, w którym skrót jest dodawany do bazy (unieważnienie cache przy zmianie danych), albo nie zapisując w cache wyników `false` lub dając im dużo krótszy TTL, bo w bazie wycieków skróty tylko przybywają, więc przeterminować może się właśnie wynik `false`. Bez `except redis.RedisError` błąd połączenia z zatrzymanym Redisem wyszedłby z `find_cached` i `check`, backend zwróciłby błąd 500 i nie dałoby się sprawdzić żadnego hasła, choć baza działa - awaria pomocniczego cache wyłączyłaby całą usługę.