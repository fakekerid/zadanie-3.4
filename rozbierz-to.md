# Rozbierz to — analiza fragmentu z lekcji i własnego notatnika

W lekcji omówiono już pierwszy z czterech błędów fragmentu: użycie usuniętej w Avalonia 12 klasy `SaveFileDialog` (*Coś, czego nie ma*, ujawnia się przy budowaniu). Poniżej rozebrano trzy pozostałe błędy tego fragmentu oraz sprawdzono każdy z nich w naszym projekcie notatnika (`notatnik.csproj`).

## 1. Zegar `System.Timers.Timer` zmienia kontrolkę UI z wątku w tle (oraz ustawia `"Zapisano"` bez zapisu)

- **Fragment:**
  ```csharp
  autosaveTimer = new System.Timers.Timer(60000);
  autosaveTimer.Elapsed += (s, e) => StatusText.Text = "Zapisano";
  ```
- **Na czym polega:** Gdy `SynchronizingObject` nie jest ustawione (domyślnie `null`), `System.Timers.Timer` wywołuje zdarzenie `Elapsed` w wątku puli wątków (`ThreadPool`), a nie w wątku interfejsu użytkownika Avalonii. Bezpośrednia modyfikacja kontrolki `StatusText.Text` z innego wątku powoduje wyjątek niezgodności wątku w czasie działania aplikacji (a przy okazji sam timer w tym miejscu nie zapisuje żadnych danych na dysk — ustawia jedynie napis `"Zapisano"`).
- **Kształt halucynacji:** Coś, co istnieje, użyte źle.
- **Kiedy się ujawni:** Przy uruchomieniu (w trakcie działania programu — dokładnie po upływie 60 sekund od otwarcia okna, przy pierwszym wywołaniu `Elapsed`).
- **Czym sprawdzić:** Uruchomieniem aplikacji i odczekaniem czasu interwału timera (lub testowym skróceniem go), a w kodzie wyszukaniem timerów oraz sprawdzeniem w dokumentacji, czy użyto `System.Timers.Timer` zamiast `DispatcherTimer` / `Dispatcher.UIThread`.
- **Nasz notatnik:** Nie ma tego błędu — przeszukanie plików `*.cs` i `*.axaml` (`Select-String -Pattern "Timer|Elapsed|Dispatcher"`) zwróciło 0 trafień, a wszystkie aktualizacje `StatusText.Text` i `StatusTextBlock.Text` w `MainWindow.axaml.cs` wykonują się bezpośrednio w metodach zdarzeń UI na wątku głównym.

## 2. `File.WriteAllText(path, NoteBox.Text)` po cichu kasuje wcześniejsze notatki

- **Fragment:**
  ```csharp
  var path = await dialog.ShowAsync(this);
  File.WriteAllText(path, NoteBox.Text);
  ```
- **Na czym polega:** `File.WriteAllText` nadpisuje całą zawartość wskazanego pliku wyłącznie bieżącą treścią pola `NoteBox.Text`, bez wczytywania starszych wpisów, bez tytułu, daty i kolejności od najnowszej. Jeśli użytkownik zapisze kolejną notatkę do tego samego pliku (np. sugerowanego `notatki.md`), poprzednie notatki zostają po cichu skasowane bez błędu i bez ostrzeżenia (dodatkowo przy anulowaniu okna wyboru pliku `path` ma wartość `null` i wywołanie rzuca `ArgumentNullException`).
- **Kształt halucynacji:** Coś, co istnieje, użyte źle (poprawna metoda biblioteki standardowej robiąca co innego, niż wymaga opis notatnika, prowadząca do utraty danych).
- **Kiedy się ujawni:** Dopiero po kilku zapisach (od 2. zapisu do tego samego pliku `notatki.md`, gdy na dysku zostaje tylko ostatnia notatka; przy anulowaniu okna dialogowego — już za pierwszym razem).
- **Czym sprawdzić:** Zapisaniem kilku kolejnych notatek (co najmniej dwóch, a docelowo pięciu) do tego samego pliku w działającej aplikacji i otwarciem `notatki.md` bezpośrednio na dysku w edytorze tekstu.
- **Nasz notatnik:** Nie ma tego błędu — test uruchomionej aplikacji zapisał kolejno 5 notatek (`Entries after 5 saves: 5`), po restarcie program wczytał wszystkie 5 (`Wczytano notatek: 5.`), a po dopisaniu 6. w tej samej minucie `notatki.md` zawierał wszystkie 6 wpisów od najnowszego na górze, co wynika ze sprawdzonych metod `Load` i `Save` w `NotesStorage.cs`.

## 3. Komentarz `// Obsługa błędów zapisu jest w środku.` jest niezgodny z kodem

- **Fragment:**
  ```csharp
  // Zapisuje notatkę do pliku wybranego przez użytkownika.
  // Obsługa błędów zapisu jest w środku.
  private async void SaveButton_Click(object sender, RoutedEventArgs e)
  ```
- **Na czym polega:** Komentarz deklaruje, że w metodzie znajduje się obsługa błędów zapisu, tymczasem w ciele `SaveButton_Click` nie ma żadnego bloku `try`/`catch`, sprawdzenia `path is null` ani komunikatu o błędzie. Kompilator ignoruje komentarze, więc przy błędzie I/O (np. plik tylko do odczytu) lub anulowaniu dialogu aplikacja przerywa działanie nieobsłużonym wyjątkiem.
- **Kształt halucynacji:** Zdanie o kodzie, które nie jest prawdą.
- **Kiedy się ujawni:** Przy uruchomieniu (dopiero w momencie błędu zapisu na dysk lub anulowania wyboru pliku, a na etapie przeglądu — od razu po przeczytaniu ciała metody).
- **Czym sprawdzić:** Przeczytaniem rzeczywistego kodu metody w pliku źródłowym oraz testem negatywnym — ustawieniem atrybutu „tylko do odczytu” (`IsReadOnly` / `chmod a-w`) na pliku docelowym i próbą zapisu.
- **Nasz notatnik:** Nie ma tego błędu — w `MainWindow.axaml.cs` wokół `_storage.Save(_notes)` znajduje się rzeczywisty blok `try { ... } catch (Exception ex)` z wycofaniem nieudanej zmiany z listy w pamięci i komunikatem w `StatusText`, a test GUI przy `notatki.md` ustawionym tylko do odczytu wyświetlił `Nie udało się zapisać: Access to the path is denied.` bez zamknięcia aplikacji i bez zmiany zawartości pliku.
