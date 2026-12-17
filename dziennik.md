# Dziennik weryfikacji — notatnik

## 2026-12-03 — budowa 2 (Zadanie 3.2): co zostało przyjęte bez sprawdzenia (wpis wsteczny)
- Sprawdzone: `dotnet build` przeszedł z 0 błędami i 0 ostrzeżeniami po każdej rundzie oraz po dodaniu obsługi błędu zapisu.
- Sprawdzone: zapisywanie 2 nowych notatek w rundach 1–5 i powtórce rundy 1, zapis 5 kolejnych notatek w rundzie 4 oraz błąd zapisu na `notatki.md` tylko do odczytu.
- Nie wiadomo (przyjęte bez uruchomienia w GUI): czy kliknięcie starszej notatki na liście `NotesListBox`, jej edycja i ponowny zapis poprawnie aktualizują jej pozycję i treść w `notatki.md`.
- Nie wiadomo (przyjęte bez uruchomienia w GUI): czy przycisk `Usuń` (`DeleteButton_Click`) usuwa wybraną notatkę z `notatki.md` i odświeża listę bez błędów.
- Nie wiadomo (przyjęte bez sprawdzenia): co się stanie w `NotesStorage.Load()`, gdy w treści notatki znajdzie się linia wyglądająca jak nagłówek `## 2026-... — ...` lub gdy plik `notatki.md` jest uszkodzony albo zablokowany przez inny proces.

## 2026-12-17 — weryfikacja notatnika (Zadanie 3.4)
- Sprawdzone: `dotnet build` → `0 błędów`, `0 ostrzeżeń` (Avalonia `12.2.1`, `net10.0`).
- Sprawdzone: aplikacja uruchamia się, po zapisie 5 notatek i restarcie wczytuje `Wczytano notatek: 5.`, dopisuje 6. notatkę w tej samej minucie (`09:51`) bez utraty poprzednich, a przy `notatki.md` tylko do odczytu wyświetla w `StatusText` komunikat `Nie udało się zapisać: Access to the path is denied.` bez zamknięcia okna.
- Sprawdzone: plik `notatki.md` po 6. zapisie ma dokładnie 6 wpisów w formacie `## yyyy-MM-dd HH:mm — Tytuł`, najnowsza notatka jest na górze, między wpisami jest pusta linia, wieloliniowa treść i polskie znaki (`ąęćłńóśźż`, `—`) są zachowane bezpośrednio.
- Nie wiadomo: jak zachowuje się w uruchomionym GUI ręczna edycja istniejącej notatki z listy, usunięcie notatki przyciskiem `Usuń` oraz zapis przy pliku `notatki.md` zablokowanym do odczytu/zapisu przez inny program.

## Sprawdzona nazwa z projektu w dokumentacji
- **Nazwa z kodu (`MainWindow.axaml.cs`):** `ObservableCollection<T>` (`System.Collections.ObjectModel.ObservableCollection<NoteItem>`)
- **Źródło:** [ObservableCollection\<T\> Class (System.Collections.ObjectModel) — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel.observablecollection-1) (data odczytania: `2026-12-17`)
- **Co robi:** Implementuje interfejsy `INotifyCollectionChanged` oraz `INotifyPropertyChanged`, dzięki czemu automatycznie powiadamia powiązaną kontrolkę UI (`NotesListBox`) o dodaniu, usunięciu lub przesunięciu elementów na liście (nie śledzi jednak sama zmian właściwości wewnątrz poszczególnych obiektów `NoteItem`).
