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

In beiden Fällen mit einem Get-, bzw. Post-Request auf die Route `/greeting` antwortet der Server in diesem Fall also mit der Zeichenfolge “greeting” (außer `thymeleaf` ist installiert und aktiviert - das ist beim letzten Commit von betriush der Fall. Dann muss als Annotation-Parameter zusätzlich `produces = "text/plain"` eingefügt werden. Also wird `@GetMapping(”greeting”)` zu `@GetMapping(”greeting”, produces=”text/plain”)`. Zudem muss noch die Annotation `@ResponseBody` hinzugefügt werden.)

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

Um mit dem obigen JSON-Objekt in unserem Java-Backend einfach hantieren zu können, wollen wir mit diesem so umgehen können, als wäre es ein Objekt (also eine Instanz) der folgenden Klasse `Smash`

```java
public class Smash {
		private final String smash;
		private final int smashCounter;
		private final boolean smashable;

		public Smash(String smash, int smashCounter, boolean smashable){
				this.smash = smash;
				this.smashCounter = smashCounter;
				this.smashable = smashable;
		}

		public String getSmash() { return smash; }
		public int getSmashCounter() { return smashCounter; }
		public boolean smashable() { return smashable; }

		@Override
    public String toString() {
        return "Smash{" +
                "smash='" + smash + '\'' +
                ", smashCounter=" + smashCounter +
                ", smashable=" + smashable +
                '}';
    }
}
```

Um nun tatsächlich einen Request-Body auf obige Art verarbeiten zu können, erstellen wir (der Übersichtlichkeit halber) eine neue Controller Klasse. Diese beinhaltet einen Handler für Post-Requests auf /smash. Um den zugehörigen Request-Body als Smash-Objekt behandeln zu können, muss ein Parameter des Typs Smash mit beliebigem Namen (hier body) mit der `@RequestBody` Annotation versehen werden.

```java
@Controller
public class SmashController {

    @PostMapping("/smash", produces="text/plain")
		@ResponseBody
    public String smash(@RequestBody Smash body){
				System.out.println(body);
        return "Get smashed";
    }
}
```

Nun möchte man ja nicht nur die ganze Zeit mit einer einfachen Zeichenkette auf ein Request antworten, sondern gerade bei Post-Requests mit einem Response-Body oder bei Get-Requests mit einer HTML-Datei.

# Auf ein Request mit einem Response-Body antworten

Ist Thymeleaf installiert und aktiviert, so versucht Spring (sofern keine `@ResponseBody` Annotation mit der Handling-Methode verknüpft ist) automatisch eine Template-Datei mit dem Dateinamen, der dem zurückgegebenen String der Methods gleicht, zu laden. Dabei muss eine solche Datei im Verzeichnis `../resources/templates` vorliegen. Hierzu allerdings mehr im nächsten Abschnitt.

Damit nun dieser Automatismus nicht passiert, muss die entsprechende Handling-Methode mit einer `@ResponseBody` Annotation versehen werden (siehe letztes Beispiel aus dem vorausgegangenen Abschnitt). Dann antwortet der Server eben mit genau dem Objekt, das zurückgegeben wird. Um das Beispiel SmashController wieder aufzugreifen:

```java
@Controller
public class SmashController {

    @PostMapping("/smash", produces="text/plain")
		@ResponseBody
    public String smash(@RequestBody Smash body){
				System.out.println(body);
        return "Get smashed";
    }
}
```

Hier antwortet der Server auf eine Post-Request auf `/smash` mit der Zeichenfolge “Get smashed”. 

Alternativ möchte man allerdings häufig (gerade bei Post-Requests) ein ganzes JSON-Objekt als Antwort zurückschicken, v.a. wenn man unkompliziert mehrere verschiedene Informationen gleichzeitig übermitteln möchte. Auch hier ist das Konzept von Spring sehr ähnlich zu dem, mit welchem ein Request-Body verarbeitet wird. Um z.B. im obigen Beispiel an Stelle eines Strings mit einem JSON-Objekt nach dem Schema der Klasse Smash zu antworten, muss die smash Methode wie folgt modifiziert werden:

```java
@Controller
public class SmashController {

    @PostMapping("/smash", produces="application/json")
		@ResponseBody
    public Smash smash(@RequestBody Smash body){
				System.out.println(body);
        return body;
    }
}
```

In diesem Fall antwortet der Server auf eine Post-Request auf /smash, der ein Request-Body angehängt ist, genau mit diesem Request-Body. 

Dieses Prinzip lässt sich dann ganz einfach auf jedes andere Schema, also jede andere Klasse übertragen.

# HTML-Rendering mit Thymeleaf
(in the making)
Mehr zu Thymeleaf in der zugehörigen Dokumentation: [https://www.thymeleaf.org/doc/articles/standarddialect5minutes.html](https://www.thymeleaf.org/doc/articles/standarddialect5minutes.html)