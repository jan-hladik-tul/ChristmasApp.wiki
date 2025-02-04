# Vánoční hra

## Úvod

Jedná se o jednoduchou hru, ve které hráč ovládá saně (nebo tedy SantaMobile) umístěné na spodní části obrazovky. Úkolem hráče je chytat padající dárky, které přispívají ke zvyšování bodů. Ve hře se také objevují vzácné power-upy, které dočasně zvýší bodovou hodnotu každého chyceného dárku (2× multiplier po dobu 5 sekund). Hra běží po předem stanovenou dobu ( 60 sekund) a po vypršení času se zobrazí finální skóre hráče. Vzhled hry byl inspirován "ošklivými" vánočními svetry, proto zvolené barevné kombinace nemusí lahodit oku. 

## Struktura Aplikace

- **GameView** – Zajišťuje herní smyčku, vykreslování herních objektů (dárky, košík, pozadí, power-upy) a jejich logiku (pohyb, kolize).
- **MainActivity** – Hlavní aktivita, ve které je `GameView` vloženo do layoutu. Dále zde běží časovač, který sleduje zbývající čas hry, a tlačítko pro změnu rychlosti hry.
- **ScoreActivity** – Aktivita, která se spustí po skončení hry a zobrazí finální skóre hráče.
- **WelcomeActivity** (volitelně) – Úvodní obrazovka s uvítacím textem a tlačítkem „Play“, která umožňuje přechod do hry.

## Postup Implementace

### Krok 1: Vytvoření projektu

1. Otevřete Android Studio a vytvořte nový projekt s prázdnou aktivitou.
2. Nastavte jazyk projektu na Kotlin.
3. Ujistěte se, že používáte vhodné téma (např. `Theme.AppCompat` nebo odvozené).

### Krok 2: Vytvoření herního view (GameView)

1. **Vytvoření třídy `GameView.kt`**  
   Vytvořte novou třídu `GameView`, která dědí ze třídy `SurfaceView` a implementuje `SurfaceHolder.Callback` a `Runnable`.

2. **Herní smyčka a vykreslování**  
   - Implementujte metodu `run()`, ve které získáte `Canvas` pomocí `holder.lockCanvas()`.
   - Aktualizujte herní logiku – pohyb dárků, kontrolu kolizí, spawn power-upů.
   - Vykreslete všechny herní prvky (pozadí, dárky, košík, power-upy, skóre).
   - Uvolněte `Canvas` metodou `holder.unlockCanvasAndPost()`.

3. **Implementace dotykové obsluhy**  
   Přepište metodu `onTouchEvent()`, aby košík sledoval polohu dotyku a zůstal v rámci obrazovky.

4. **Implementace power-upů**  
   - Definujte datovou třídu `PowerUp` pro reprezentaci power-up objektu.
   - V metodě `updateGame()` náhodně spawnujte power-upy s nízkou pravděpodobností (např. 0,1–0,2 % šance na frame tak, aby bylo během 60 sekund zhruba 4 power-upy).
   - Při kolizi s košíkem aktivujte funkci, která dočasně zvýší hodnotu bodů za chycený dárek (např. multiplier 2× po dobu 5 sekund).
   - K resetování multiplieru využijte `Handler` s metodou `postDelayed()`.

5. **Načítání grafických prvků**  
   Načtěte další grafické prvky (dárky, košík/saně, pozadí) pomocí `ContextCompat.getDrawable()` a převedete je na bitmapy (metodou `toBitmap()`).

### Krok 3: Implementace MainActivity

1. **Vytvoření layoutu (`activity_main.xml`)**  
   Vytvořte soubor s layoutem, který obsahuje například `FrameLayout`, do kterého se programově vloží `GameView` a překryvné prvky:
   - `TextView` pro zobrazení zbývajícího času.
   - Tlačítko pro změnu rychlosti hry.

2. **Inicializace GameView**  
   V metodě `onCreate()` v `MainActivity` načtěte `GameView`, vložte jej do kontejneru a nastavte obsluhu tlačítka pro změnu rychlosti.

3. **Implementace časovače**  
   Použijte `CountDownTimer`, který:
   - Aktualizuje `TextView` s časem zbývajícím do konce hry.
   - Po vypršení času pozastaví hru (voláním `gameView.pause()`) a spustí `ScoreActivity` s předáním finálního skóre.

### Krok 4: Implementace ScoreActivity

1. **Vytvoření `ScoreActivity.kt` a layoutu (`activity_score.xml`)**  
   Vytvořte novou aktivitu, která zobrazí finální skóre hráče.

2. **Zobrazení skóre a tlačítko „Play Again“**  
   V layoutu umístěte `TextView` pro skóre a tlačítko pro opětovné spuštění hry. Po kliknutí tlačítka restartujte hru (např. spuštěním `MainActivity` nebo `WelcomeActivity`).

### Krok 5: Přidání dalších vylepšení

1. **Zvukové efekty a hudba**  
   Přidejte zvukové efekty při chytání dárků, spuštění power-upu nebo při skončení hry pomocí třídy `SoundPool` nebo `MediaPlayer`.

2. **Animace**  
   Přidejte animace pro pohyb dárků nebo efekty při chytání power-upu.

3. **Nastavení obtížnosti**  
   Postupně zvyšujte rychlost padajících dárků nebo zvyšujte spawn rate, aby se hra stala obtížnější s postupem času.

4. **Ukládání high-score**  
   Pomocí `SharedPreferences` uložte nejlepší dosažené skóre a zobrazte ho v `ScoreActivity`.

## Závěr

Tento WIKI tutoriál popisuje kompletní postup implementace vánoční hry, ve které hráč sbírá padající dárky, získává body a využívá vzácné power-upy ke zvýšení bodové hodnoty. Projekt kombinuje práci se `SurfaceView`, herní smyčkou, detekcí kolizí, časovači a správou Android aktivit. Díky tomuto návodu získáte základ, na kterém můžete dále stavět a přidávat další vylepšení, jako jsou zvukové efekty, animace či online žebříčky.

Tento tutoriál, stejně tak jako hra samotná, je určen pro získání zkoušky z předmětu PMA.




