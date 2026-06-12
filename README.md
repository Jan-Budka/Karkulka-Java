# Adventura Karkulka (JavaFX)

Tento repozitář obsahuje sestavenou Java aplikaci (adventuru) s grafickým rozhraním v JavaFX.
Projekt vznikl v rámci semestrální práce na VŠE.

## 🚀 Jak aplikaci spustit na Windows

Aplikace se skládá z přeložených `.class` souborů (a FXML grafik) a k běhu vyžaduje Javu 17+ a externí knihovny JavaFX.

Předpokladem je mít nainstalovanou **Javu** (např. Microsoft OpenJDK 17) a stažené **JavaFX Windows SDK**.

### Příklad spuštění:

Pokud máte stáhnuté knihovny JavaFX ve složce `javafx-sdk-17.0.10/lib`, můžete adventuru spustit takto:

```powershell
java --module-path "javafx-sdk-17.0.10\lib;cz.vse.adv_kark_budj10" -m cz.vse.adv_kark_budj10/cz.vse.adv_kark_budj10.main.Start
```

Tím se nahrají potřebné knihovny (`javafx.controls`, `javafx.fxml` atd.) a nastartuje se hlavní třída s GUI aplikací.
