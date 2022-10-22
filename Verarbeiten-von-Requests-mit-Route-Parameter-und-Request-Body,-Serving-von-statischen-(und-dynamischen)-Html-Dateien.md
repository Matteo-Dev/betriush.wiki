# Verarbeiten von Requests mit Route-Parameter und Request-Body, Serving von statischen (und dynamischen) Html-Dateien

# Allgemeines Verarbeiten von Requests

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

In beiden Fällen mit einem Get-, bzw. Post-Request auf die Route `/greeting` antwortet der Server in diesem Fall also mit der Zeichenfolge “greeting” (außer `thymeleaf` ist installiert und aktiviert - ist beim letzten Commit von betriush der Fall, aber dazu später mehr).

Nun müssen bei den meisten Requests jedoch noch zusätzlich Daten übertragen werden. Dies geschieht in den häufigsten Fällen über Route-Parameter oder einen Request-Body. 

# Verarbeitung von Route-Parametern

Um auf den Wert eines Route-Parameters zugreifen zu können, verknüpft man dessen Namen <rp-name> über die Annotation `@RequestParam(name: <rp-name>, required=<true,false>, defaultValue=…)` mit einem Parameter der entsprechenden Handling-Funktion. Heißt in der Praxis: Will man den Wert des Route-Parameters “smash” aus einem Get-Request auf die Route `/greeting?smash=ultimate` auslesen will, so übergibt man der über `@GetMapping` verknüpften Methode einen Parameter eines bestimmten Typs (um es einfach zu halten, zunächst einmal einen `String` - alles andere ist auch in diesem Fall bisher nicht wirklich sinnvoll). Dann kann die Funktion greeting aus dem obigen Beispiel wie folgt angepasst werden:

```java
@GetMapping("/greeting")
public String greeting(@RequestParam(name="smash", required=false, defaultValue="yes") smash) {
    System.out.println(smash);
		return "greeting";
}
```

Wird nun auf die obige URL ein Get-Request geschickt, so erscheint auf der Konsole `ultimate`. Würde der Parameter `required` der `@RequestParam` Annotation nicht auf false gesetzt werden, so resultiert ein nicht-angeben des Route-Parameters (d.h. z.B. Get-Request auf die Route `/greeting`) in einem internen Server-Error.

Zwar erweisen sich Route-Parameter in vielen Fällen als nützlich, jedoch werden sie mit wachsender Anzahl immer aufwändiger im Handling.

Deshalb lohnt es sich gerade bei Requests, die viele extra Information übermitteln sollen, einen Request-Body an das Request anzuhängen.

# Verarbeitung eines Request-Bodys

Nun kommt ein sehr interessantes Feature von Spring ins Spiel. Request-Bodys sind im JSON-Format geschrieben, sehen also z.B. wie folgt aus

```json
{
	"smash": "ultimate",
	"smashCounter": 500,
	"smashable": true
}
```

Wer schon einmal mit Javascript, bzw. Typescript gearbeitet hat, versteht dieses Konstrukt sofort als Objekt mit den Properties `smash`, `smashCounter` und `smashable`. Nun wäre es extrem praktisch, wenn ein Request-Body in unserem Backend nicht als einfacher String (im Fall des Beispiels also `“{’smash:’ultimate’, ‘smashCounter’: 500, ‘smashable’: true}”`) immer neu von uns manuell in ein Java-Objekt umgewandelt werden müsste, sondern wenn wir ein erwartetes Schema für einen Request-Body vorschreiben könnten und der empfangene Body automatisch in ein Objekt dieses Schemas umgewandelt wird. 

Genau das ermöglicht Spring. 

Um zunächst jedoch