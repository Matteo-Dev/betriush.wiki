# Verarbeiten von Requests mit Route-Parameter und Request-Body, Serving von statischen (und dynamischen) Html-Dateien

Routes (z.B. “/index”, “/home”, …) werden in sogenannten Controller-Klassen (markiert mit der `@Controller` Annotation), über `@<Request-Type>Mapping(<Route>)` Annotations mit Funktionen verknüpft.

Um so z.B. ein Get-Request auf der Route <Route> zu verarbeiten, muss eine Funktion der entsprechenden Controller-Klasse mit der Annotation `@GetMapping(”<Route>”)` verstehen werden. Analog funktioniert es für Post-Requests mit `@PostMapping(”<Route>”)`.

Dabei können die verknüpften Funktionen beliebig benannt werden und eine beliebige Anzahl an Parametern fordern. So ist die folgende Controller-Klasse ein valides Beispiel für Get- und Post-Request Handling:

```java
@Controller
public class GreetingController {

    @GetMapping("/greeting")
    public String greeting() {
        return "greeting";
    }

    @PostMapping("/greeting")
    public String greetingPost(){
        return "greeting";
    }
}
```

In beiden Fällen mit einem Get-, bzw. Post-Request auf die Route `/greeting` antwortet der Server in diesem Fall also mit der Zeichenfolge “greeting” (außer `thymeleaf` ist installiert und aktiviert - ist beim letzten Commit von betriush der Fall).

Nun müssen bei den meisten Requests jedoch noch zusätzlich Daten übertragen werden. Dies geschieht in den häufigsten Fällen über Route-Parameter oder einen Request-Body. 

Um auf den Wert eines Route-Parameters zugreifen zu können, verknüpft man dessen Namen <rp-name> über die Annotation `@RequestParam(name: <rp-name>, required=<true,false>, defaultValue=…)` mit einem Parameter der entsprechenden Handling-Funktion. Heißt in der Praxis: Will man den Wert des Route-Parameters “smash” aus einem Get-Request auf die Route `/greeting?smash=ultimate` auslesen will, so übergibt man der über @GetMapping verknüpften Methode einen Parameter eines bestimmten Typs (um es einfach zu halten, zunächst einmal einen `String`). Dann kann die Funktion greeting aus dem obigen Beispiel wie folgt angepasst werden:

```java
@GetMapping("/greeting")
public String greeting(@RequestParam(name="smash", required=false, defaultValue="yes") smash) {
    System.out.println(smash);
		return "greeting";
}
```

Wird nun auf die obige URL ein Get-Request geschickt, so erscheint auf der Konsole `ultimate`.