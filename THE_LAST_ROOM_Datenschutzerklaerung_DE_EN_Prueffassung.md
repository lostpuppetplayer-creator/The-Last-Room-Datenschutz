# Datenschutzerklärung – THE LAST ROOM

**Stand: 28. November 2026 / Updated: 28 November 2026**

## 1. Verantwortliche Stelle

Verantwortlich für die Datenverarbeitung im Android-Spiel THE LAST ROOM ist:

**Romina Wendlinger (LostPuppetPlayer)**  
Breslauer Str. 6  
83301 Traunreut, Deutschland  
E-Mail: [lostpuppetplayer@gmail.com](mailto:lostpuppetplayer@gmail.com)

## 2. Spiel und verarbeitete Daten

THE LAST ROOM ist ein textbasiertes Horrorspiel für Android. Es ist kein Benutzerkonto erforderlich. Die App greift nicht auf Mikrofon, Kamera oder Kontakte zu.

Für den Spielbeginn muss ein Spielername eingegeben werden. Ein amtlicher Name ist nicht erforderlich; ein frei gewählter Spielname ist möglich, wenn er die Eingaberegeln erfüllt. Der eingegebene Name kann auch dann ein personenbezogenes Datum sein, wenn er nicht der bürgerliche Name ist.

Im Rahmen der Sprachfunktion werden insbesondere der eingegebene Spielername, die daraus erzeugte Sprachausgabe sowie technisch notwendige Verbindungsdaten verarbeitet. Rätselentscheidungen und der laufende Spielablauf werden in der untersuchten App-Version im Wesentlichen im Spiel selbst verarbeitet; wir haben keine gesonderte Übertragung dieser Angaben an den Romina-Sprachserver festgestellt.

## 3. Rominas persönliches Namensflüstern

**Sobald ein neues Spiel mit einem eingegebenen Namen gestartet wird, übermittelt die App diesen Namen automatisch per HTTPS** an unseren Cloudflare-Worker unter:

`https://the-last-room-romina.lostpuppetplayer.workers.dev/speak`

Der Server prüft, ob für diesen Namen bereits eine passende Sprachaufnahme vorhanden ist. Dafür wird aus dem normalisierten Namen ein SHA-256-Hashwert als Cache-Schlüssel gebildet. Bei einem vorhandenen Cache-Eintrag erhält die App die gespeicherte Aufnahme. Anderenfalls sendet der Sprachserver den Namen zusammen mit kurzen Regieanweisungen für eine geflüsterte Stimme an **ElevenLabs**, um eine Audioaufnahme zu erzeugen. Das Audio wird an die App zurückgegeben; Romina kann es zu einem späteren Zeitpunkt im Spiel abspielen.

Der Name wird daher **schon zum Spielstart übertragen, nicht erst beim Abspielen**. Die Hashbildung verhindert nicht zwingend eine Zuordnung: insbesondere kurze oder häufige Vornamen können anhand von Vergleichswerten erkannt werden. Die an ElevenLabs übergebene Texteingabe enthält den Namen im Klartext.

## 4. Begrenzung von Anfragen und Sicherheit

Zum Schutz des Sprachdienstes vor übermäßiger Nutzung werden bei der Neugenerierung eines Namens technische Verbindungsdaten verarbeitet. Der Worker erhält von Cloudflare die IP-Adresse, berechnet daraus einen SHA-256-Hash und führt einen Tageszähler. Pro IP-Adresse sind technisch höchstens zehn **neue** Namensgenerierungen an einem UTC-Kalendertag vorgesehen. Bereits vorhandene Aufnahmen können ohne Neugenerierung abgerufen werden.

Während einer laufenden Generierung wird außerdem vorübergehend ein auf dem Namens-Hash basierender Sperreintrag geführt, um gleichzeitige doppelte Generierungen zu begrenzen. Die Sperrfrist beträgt ungefähr zehn Minuten; die Bereinigung erfolgt durch den Cloudflare-Durable-Object-Mechanismus. Cloudflare kann als Infrastrukturbetreiber die vollständige IP-Adresse und weitere Verbindungsinformationen für die technische Bereitstellung verarbeiten.

## 5. Zwecke und Rechtsgrundlagen

Die Verarbeitung des Spielernamens dient der personalisierten Namensansprache als Bestandteil der angebotenen Spielhandlung. **Als mögliche Rechtsgrundlage kommt Art. 6 Abs. 1 lit. b DSGVO infrage, soweit diese Verarbeitung für die konkret angebotene Leistung objektiv erforderlich ist.** Die verpflichtende Eingabe allein reicht zur Begründung dieser Notwendigkeit nicht aus. Die endgültige rechtliche Einordnung der automatischen Übermittlung – insbesondere an den externen Sprachdienst – muss vor Veröffentlichung bestätigt werden. Sollte eine Einwilligung nach Art. 6 Abs. 1 lit. a DSGVO erforderlich sein, muss die App sie vor der Übertragung wirksam einholen.

Die zeitlich begrenzte Verarbeitung von Hashwerten und Zählern zur Abwehr missbräuchlicher Anfragen dient der Sicherung des Sprachdienstes und kann auf das berechtigte Interesse an einem stabilen, vor Missbrauch geschützten Betrieb gestützt werden (Art. 6 Abs. 1 lit. f DSGVO), vorbehaltlich der notwendigen Interessenabwägung.

## 6. Empfänger und Verarbeitung außerhalb des EWR

Wir setzen für die Sprachfunktion folgende Anbieter ein:

- **Cloudflare:** Betrieb des Workers, Zwischenspeicherung von erzeugten Audiodateien in Workers KV und Zähler-/Sperrfunktionen in einem Durable Object. Datenschutzinformationen: [Cloudflare](https://www.cloudflare.com/privacypolicy/) und [Cloudflare-Datenverarbeitungsvereinbarung](https://www.cloudflare.com/cloudflare-customer-dpa/).
- **ElevenLabs:** Erstellung einer neuen Sprachaufnahme, sofern kein Cache-Treffer vorliegt. Dazu erhält ElevenLabs den eingegebenen Namen als Bestandteil der Texteingabe. Datenschutzinformationen: [ElevenLabs](https://elevenlabs.io/privacy-policy) und [Datenverarbeitungsvereinbarung](https://elevenlabs.io/dpa).

Bei der Nutzung dieser internationalen Dienstleister **können personenbezogene Daten außerhalb des Europäischen Wirtschaftsraums verarbeitet werden**. Die konkret eingesetzten Vertragsbedingungen, Unterauftragsverarbeiter, Verarbeitungsregionen und anwendbaren Schutzmechanismen (zum Beispiel Angemessenheitsbeschluss oder Standardvertragsklauseln) werden vor Veröffentlichung anhand unserer tatsächlich genutzten Konten und Vereinbarungen abschließend geprüft. Diese Datenschutzerklärung behauptet keine ausschließlich europäische Speicherung.

## 7. Speicherdauer und Löschung

**Cloudflare-Cache für Sprachaufnahmen:** Mit der am 28. November 2026 bereitgestellten Worker-Version werden neu erzeugte Audiodateien für **30 Tage** in Workers KV gespeichert und anschließend automatisch zum Ablauf vorgesehen. Vorher gespeicherte Aufnahmen erhalten beim erneuten Abruf ebenfalls eine 30-Tage-Ablauffrist. **Ältere Aufnahmen, die nicht erneut abgerufen werden, können noch ohne Ablauffrist vorhanden sein und müssen gesondert bereinigt werden.**

**Missbrauchsschutz:** Temporäre Sperreinträge laufen nach ungefähr zehn Minuten ab und werden durch geplante Bereinigung gelöscht. IP-bezogene Tageszähler werden nach dem jeweiligen UTC-Tageswechsel bereinigt; die tatsächliche Ausführung kann sich technisch verzögern.

**Protokolle und ElevenLabs:** Die Aufbewahrungszeiten von Cloudflare-Verbindungs-/Fehlerprotokollen und etwaigen bei ElevenLabs gespeicherten Eingaben oder Generierungsdaten ergeben sich nicht abschließend aus unserem Worker-Code. Diese Fristen und die verfügbaren Löschmöglichkeiten werden anhand der aktivierten Anbieterprodukte und Einstellungen noch geprüft. Wir können daher derzeit **nicht bestätigen, dass sämtliche Daten nach 30 Tagen gelöscht werden**.

Betroffene können sich bei Auskunfts- oder Löschanfragen an die oben angegebene Kontaktadresse wenden. Die Umsetzung erfolgt im rechtlich und technisch möglichen Umfang.

## 8. Externe YouTube-Videos

Nach bestimmten Spielenden kann THE LAST ROOM externe Links zu Videos bei YouTube anzeigen. Die Videos werden erst geöffnet, wenn der Spieler den jeweiligen Link auswählt. Nach dem Aufruf ist Google/YouTube für die dortige Datenverarbeitung nach den eigenen Datenschutzbestimmungen verantwortlich. Siehe [Google-Datenschutzerklärung](https://policies.google.com/privacy).

## 9. Sicherheit

Die Übertragung zwischen App und Romina-Worker sowie zwischen Worker und ElevenLabs erfolgt über HTTPS. Für direkte Audioantworten setzt der Worker einen `Cache-Control: private, no-store`-Header. Der Schutz der Cloudflare-Speicher und die Behandlung von Protokollen richten sich zusätzlich nach den eingesetzten Anbieter- und Kontoeinstellungen. Ein vollständiger Schutz vor sämtlichen Risiken kann nicht garantiert werden.

## 10. Rechte betroffener Personen

Nach Maßgabe der gesetzlichen Voraussetzungen bestehen insbesondere die Rechte auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16), Löschung (Art. 17), Einschränkung der Verarbeitung (Art. 18), Datenübertragbarkeit (Art. 20) und Widerspruch (Art. 21). Beruht eine Verarbeitung auf Einwilligung, kann sie mit Wirkung für die Zukunft widerrufen werden (Art. 7 Abs. 3).

Bitte richte Anfragen an [lostpuppetplayer@gmail.com](mailto:lostpuppetplayer@gmail.com). Außerdem besteht das Recht auf Beschwerde bei einer zuständigen Datenschutzaufsichtsbehörde, etwa dem [Bayerischen Landesamt für Datenschutzaufsicht](https://www.lda.bayern.de/).

## 11. Änderungen

Wir passen diese Datenschutzerklärung an, wenn wir das Spiel, die Sprachfunktion, eingesetzte Dienstleister oder unsere Datenverarbeitung ändern. Die jeweils aktualisierte Fassung soll über eine dauerhaft erreichbare öffentliche Adresse und innerhalb der App verfügbar sein.


---

# Privacy Policy – THE LAST ROOM

**Stand: 28. November 2026 / Updated: 28 November 2026**

## 1. Controller and contact

The controller for the Android game THE LAST ROOM is:

**Romina Wendlinger (LostPuppetPlayer)**  
Breslauer Str. 6  
83301 Traunreut, Germany  
Email: [lostpuppetplayer@gmail.com](mailto:lostpuppetplayer@gmail.com)

## 2. Game and information processed

THE LAST ROOM is a text-based horror game for Android. It does not require user registration or access to the microphone, camera, or contacts.

Players must enter a player name to start the game. A legal name is not required: a chosen name can be used if it meets the input rules. Such a name can still constitute personal data.

For the name whisper feature, the game processes the entered name, the resulting speech audio, and technically necessary connection information. In the reviewed version, puzzle decisions and game progress are mostly processed within the game; we did not identify a separate transfer of these details to the Romina voice server.

## 3. Romina’s personalized name whisper

**When a new game starts with an entered name, the app automatically transmits the name over HTTPS** to our Cloudflare Worker at:

`https://the-last-room-romina.lostpuppetplayer.workers.dev/speak`

The server checks whether audio for the entered name is already cached, using a SHA-256 hash of the normalized name as the cache key. If a matching recording is available, the app receives that recording. Otherwise, the server sends the name together with brief whisper-style instructions to **ElevenLabs** to generate audio. The resulting audio is returned to the app and may be played later in the story.

The name is therefore transmitted **when the game starts, not only when the whisper is played**. A hash of a short or common name is not necessarily anonymous and can sometimes be matched using comparison values. The text sent to ElevenLabs includes the name in readable form.

## 4. Request limits and security

To protect the voice service from excessive use, technical connection data is processed when a new name is generated. Cloudflare provides the IP address to the Worker. The Worker calculates a SHA-256 hash of the IP address and maintains a daily counter. Up to ten **new** name generations are permitted per IP address per UTC calendar day. Existing cached recordings can be retrieved without new synthesis.

A temporary lock keyed by the name hash also helps prevent simultaneous duplicate generation. The lock period is approximately ten minutes, after which Cloudflare Durable Object cleanup removes the entry. Cloudflare may process full IP addresses and related connection information to operate its infrastructure.

## 5. Purposes and legal bases

The player name is processed to provide personalized voice dialogue as part of the game. **Article 6(1)(b) GDPR may apply to the extent that the processing is objectively necessary for the specific game service offered.** Mandatory name entry alone does not establish such necessity. The applicable legal basis for the automatic transmission, particularly to an external synthesis provider, must be finally confirmed before release. If consent under Article 6(1)(a) GDPR is required, the app must obtain valid consent before transmitting the name.

Temporary hashes and usage counters used to protect the service against abuse may be based on our legitimate interest in reliable and secure operation under Article 6(1)(f) GDPR, subject to the required balancing assessment.

## 6. Recipients and international processing

We use the following providers for this feature:

- **Cloudflare:** Hosting the Worker, storing generated audio in Workers KV, and maintaining rate-limit counters and temporary locks in a Durable Object. See [Cloudflare Privacy Policy](https://www.cloudflare.com/privacypolicy/) and [Cloudflare Data Processing Addendum](https://www.cloudflare.com/cloudflare-customer-dpa/).
- **ElevenLabs:** Generating a new voice recording where no cached audio exists. ElevenLabs receives the entered name as part of the synthesis text. See [ElevenLabs Privacy Policy](https://elevenlabs.io/privacy-policy) and [Data Processing Addendum](https://elevenlabs.io/dpa).

These international providers **may process personal data outside the European Economic Area**. The specific agreements, subprocessors, processing regions and applicable transfer safeguards (such as an adequacy decision or standard contractual clauses) must be verified for the accounts actually used before release. We do not claim that all data remains in Europe.

## 7. Retention and deletion

**Cloudflare audio cache:** Under the Worker version deployed on 28 November 2026, newly generated audio is placed in Workers KV with an automatic expiration period of **30 days**. Previously cached audio receives a 30-day expiration period when accessed again. **Older recordings that are never accessed again may still lack an expiration date and require separate cleanup.**

**Abuse prevention:** Temporary locks expire after about ten minutes and are removed through scheduled cleanup. IP-related daily counters are cleaned up after the relevant UTC day ends; execution may be delayed for technical reasons.

**Service logs and ElevenLabs:** The exact retention periods for Cloudflare connection/error logs and any inputs or generation records held by ElevenLabs cannot be determined from the Worker source alone. These settings and deletion mechanisms are still being verified with the providers. Accordingly, we **cannot confirm that all personal data is deleted after 30 days**.

Requests for access or deletion can be directed to the contact above and will be handled as required by law and to the extent technically possible.

## 8. External YouTube links

After certain game endings, THE LAST ROOM may display links to videos on YouTube. A video is opened only if the player selects the relevant link. Once YouTube is opened, Google/YouTube processes data under its own privacy terms. See the [Google Privacy Policy](https://policies.google.com/privacy).

## 9. Security

Connections between the app and the Romina Worker, and between the Worker and ElevenLabs, use HTTPS. The Worker returns audio with a `Cache-Control: private, no-store` response header. Other protections and logging practices depend on the Cloudflare services and account settings in use. No technical system can guarantee complete security.

## 10. Your rights

Subject to applicable law, individuals have rights to access (GDPR Art. 15), rectification (Art. 16), erasure (Art. 17), restriction of processing (Art. 18), portability (Art. 20), and objection (Art. 21). Where processing relies on consent, that consent can be withdrawn for the future (Art. 7(3)).

Please contact [lostpuppetplayer@gmail.com](mailto:lostpuppetplayer@gmail.com). You may also lodge a complaint with a competent data protection authority, for example the [Bavarian Data Protection Supervisory Authority](https://www.lda.bayern.de/).

## 11. Changes

We will update this policy if the game, voice feature, service providers or data processing changes. The current version should be available at a permanent public URL and from within the app.
