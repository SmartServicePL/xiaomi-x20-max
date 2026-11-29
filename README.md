<div align="center">

<img src="custom_components/xiaomi_x20_max/brand/icon@2x.png" alt="X20 Max (Smart Service)" width="160">

# X20 Max (Smart Service)

### Nieoficjalna integracja Home Assistant dla robota sprzątającego X20 Max (`xiaomi.vacuum.d109gl`) ze stacją Omni.

<br>

[![Otwórz w HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=SmartServicePL&repository=xiaomi-x20-max&category=integration)

[![Wersja](https://img.shields.io/github/v/release/SmartServicePL/xiaomi-x20-max?style=flat-square&label=wersja)](https://github.com/SmartServicePL/xiaomi-x20-max/releases)
[![HACS](https://img.shields.io/badge/HACS-Custom-41bdf5?style=flat-square)](https://hacs.xyz/)
![Home Assistant](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FSmartServicePL%2Fxiaomi-x20-max%2Fmain%2Fhacs.json&query=%24.homeassistant&label=Home%20Assistant&color=41bdf5&style=flat-square&logo=homeassistant&logoColor=white)

**Polski** · [English](README.en.md)

</div>

---

> [!NOTE]
> Integracja nie jest powiązana z Xiaomi ani przez nią wspierana. Korzysta z klienta OAuth oficjalnej integracji Xiaomi Home i jest udostępniana wyłącznie do prywatnego, niekomercyjnego użytku z Home Assistant (zob. [LICENSE_XIAOMI.md](LICENSE_XIAOMI.md)). Nazwy produktów służą tylko do wskazania obsługiwanego urządzenia.

## Co robi

- **Sterowanie odkurzaczem:** start, pauza, stop, lokalizacja, powrót do stacji; tryb pracy, moc ssania, ilość wody, 1–3 przejazdy i wybór trasy.
- **Sprzątanie pomieszczeń** po ID albo nazwie z aktualnej mapy (`xiaomi_x20_max.clean_rooms`) oraz obszarów Home Assistant (`vacuum.clean_area`). Akcja czeka na potwierdzenie startu i zgłasza błąd, gdy robot nie ruszy.
- **Stacja Omni:** opróżnianie, mycie i suszenie mopów oraz pozostałe akcje stacji.
- **Stan robota:** bateria, historia, błędy, trwałość materiałów eksploatacyjnych, sensor aktualnego pomieszczenia (gdy robot udostępnia pozycję).
- **Ustawienia:** dywany, omijanie przeszkód, detergent, tryb DND; przyciski mapowania i zerowania liczników.
- **Blueprint powiadomień serwisowych** (stacja, błędy, brak odpowiedzi robota, detergent, mopy, filtr, szczotki, worek), po polsku lub angielsku.

## Wymagania

- Home Assistant w wersji podanej na znaczku wyżej lub nowszej;
- robot X20 Max (`xiaomi.vacuum.d109gl`) dodany do aplikacji Xiaomi Home;
- oficjalna integracja **Xiaomi Home** skonfigurowana w Home Assistant dla tego samego konta i regionu (dostarcza pierwszy grant OAuth);
- dostęp Home Assistant do `*.ha.api.io.mi.com` (integracja działa przez chmurę Xiaomi).

## Instalacja

### HACS

1. Kliknij **Otwórz w HACS** (przycisk wyżej) albo w HACS dodaj `https://github.com/SmartServicePL/xiaomi-x20-max` jako niestandardowe repozytorium typu **Integracja**.
2. Zainstaluj **X20 Max (Smart Service)** i uruchom ponownie Home Assistant.

### Ręcznie

Skopiuj katalog `custom_components/xiaomi_x20_max` do katalogu `custom_components` w konfiguracji Home Assistant i uruchom Home Assistant ponownie.

## Konfiguracja

1. **Ustawienia → Urządzenia i usługi → Dodaj integrację** → **X20 Max (Smart Service)** → wybierz robota.
2. Jeśli pojawi się błąd OAuth, najpierw skonfiguruj lub przeładuj oficjalną integrację Xiaomi Home i spróbuj ponownie.
3. Gdy Xiaomi odrzuci poświadczenia, integracja najpierw sama pobiera nowsze z Xiaomi Home. Jeśli to niemożliwe, Home Assistant pokaże **Ponowne uwierzytelnienie**: zaloguj się ponownie w Xiaomi Home (to samo konto i region), a potem zatwierdź ponowne uwierzytelnienie X20 Max.

<details>
<summary>Przykład: sprzątanie pomieszczeń</summary>

```yaml
action: xiaomi_x20_max.clean_rooms
data:
  entity_id: vacuum.moj_x20_max_sterowanie
  rooms:
    - Kuchnia
    - 10
  mode: vacuum_and_mop
  suction: turbo
  water_level: medium
  passes: 2
  route: careful
```

- ID i nazwy pomieszczeń są w sensorze **Pomieszczenia** i w atrybutach odkurzacza. ID są sprawdzane z aktywną mapą; bez wczytanej mapy akcja kończy się błędem.
- Akcja do 5 minut sprawdza, czy sprzątanie ruszyło (przy mopowaniu robot najpierw myje mopy w stacji). Błąd podaje status MIoT i kody usterek.
- Robot zawsze zaczyna od pomieszczenia ze stacją, więc podawaj je na początku.
- `mode`, `suction`, `water_level`, `passes` i `route` zmieniają globalne ustawienia robota i zostają po sprzątaniu. Podawaj je jawnie w każdej automatyzacji.
- Obszary Home Assistant przypisujesz do pomieszczeń robota w ustawieniach encji odkurzacza. Po zmianie mapy Home Assistant pokaże zgłoszenie naprawy.

Akcje stacji (`xiaomi_x20_max.station_action`): `empty`, `wash_mops`, `dry_mops`, `leave_station`, `stop_washing`, `stop_drying`, `return_to_wash`.

</details>

**Blueprint powiadomień:** [Importuj blueprint](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSmartServicePL%2Fxiaomi-x20-max%2Fblob%2Fmain%2Fblueprints%2Fautomation%2FSmartServicePL%2Fx20_max_maintenance.yaml). Utwórz jedną automatyzację na robota i wybierz własną akcję powiadomienia. Powiadomienia przychodzą tylko przy rzeczywistych zmianach.

### Prywatność

Integracja jednorazowo importuje grant OAuth oficjalnej integracji Xiaomi Home i dalej odświeża go sama. Nie zapisuje hasła konta ani lokalnych tokenów urządzeń. Poświadczenia zostają w Home Assistant i trafiają tylko do chmury Xiaomi. Diagnostyka ukrywa identyfikator urządzenia w chmurze i nazwy pomieszczeń.

### Ograniczenia

- Komunikacja przez chmurę Xiaomi; jedno konto i region Xiaomi na instalację Home Assistant.
- Robot jest niedostępny, gdy chmura Xiaomi nie odpowiada przez 3 minuty albo zgłasza robota jako offline (sprawdzane co 5 minut).
- Aktualne pomieszczenie tylko wtedy, gdy chmura zwraca pozycję robota; w przeciwnym razie `Nieznane`.
- Brak rysowania mapy; brak procentowego poziomu czystej i brudnej wody.
- Przyciski **Usuń mapę**, **Automatycznie podziel pomieszczenia** i **Rozpocznij szybkie mapowanie** są domyślnie wyłączone, bo zmieniają ID pomieszczeń używane w automatyzacjach.
- Kody usterek nie mają oficjalnej listy; opis dostają tylko kody o znanym znaczeniu. `fault_code` zostaje po ustąpieniu usterki (tylko do diagnostyki).
- Część właściwości MIoT jest nieudokumentowana i może się zmienić z oprogramowaniem robota.

> [!CAUTION]
> Usługi `set_property` i `execute_action` są dla zaawansowanych użytkowników. Błędne wartości mogą zmienić mapy lub ustawienia urządzenia.

## Wsparcie

- Błędy i propozycje: [zgłoszenia na GitHubie](https://github.com/SmartServicePL/xiaomi-x20-max/issues). Dołącz diagnostykę Home Assistant; nigdy nie dołączaj plików `.storage` ani tokenów.
- Sprawy bezpieczeństwa: zob. [SECURITY.md](SECURITY.md).
- Kontakt: [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)

## Licencja i zastrzeżenia

Kod integracji na licencji MIT, zob. [LICENSE](LICENSE). Projekt nie jest powiązany z Xiaomi. Interfejs chmury Xiaomi jest używany wyłącznie w prywatnych, niekomercyjnych instalacjach Home Assistant na warunkach [LICENSE_XIAOMI.md](LICENSE_XIAOMI.md).

---

<div align="center">

**[smartservice.net.pl](https://smartservice.net.pl)** · [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)

<sub>Kod na licencji MIT; interfejs Xiaomi na licencji Xiaomi Home, tylko do użytku prywatnego i niekomercyjnego. © Smart Service Tczew.</sub>

</div>
