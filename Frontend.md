### Allgemeine Anforderungen und Entscheidungen
Von Anfang an war es uns wichtig, dass die App von überall aus zugängig ist und der Nutzer von allen ihm zu verfügung stehenden Geräten an jedem Ort auf seine Verträge zugreifen kann. Aus diesem Grund haben wir uns entschieden eine plattformunabhängige App zu schreiben. Um dem Nutzer auch eine offline-Version für das Smartphone liefern zu können, war es uns zusätzlich wichtig eine native App, die im App-Store heruntergeladen werden kann, anzubieten. Das Framework, welches diese Anforderung unserer Meinung nach am Besten erfüllt, ist [Flutter](https://flutter.dev/). Zusätzlich bietet [pub.dev](https://pub.dev/) eine Vielzahl von Packages um die Programmierung zu erleichtern. Bei Flutter handelt es sich um ein sehr modernes Entwicklungstool welches eine große Community bietet und viele Probleme und Themen in offenen Diskussion behandelt. Auch die Dokumentation der im Framework enthaltenen Funktionen ist zentral über folgenden [Link](https://docs.flutter.dev/development/ui/widgets) erreichbar und sehr ausführlich. Zusätzlich ist eine einfache Integration der auf [Google Fonts](https://fonts.google.com) zur Verfügung stehenden Elemente, wie Schriftarten oder Icons, möglich. 

### Flutter
Das Frontend wird in [Flutter](https://flutter.dev/) implementiert. Flutter ermöglicht es den Entwicklern Apps für alle Plattformen und Bildschirmgrößen aus einer Codebasis zu generieren. Das vereinfacht und verschnellert den Entwicklungsprozess, da nur diese eine Codebasis entwickelt werden muss. Durch die Integration von Android Studio kann das Verhalten der App auf einem echten Smartphone simuliert werden. Die Anleitung zur Installation ist [hier](https://docs.flutter.dev/get-started/install) verlinkt.

### Packages
Die Webseite [pub.dev](https://pub.dev/) bietet eine große Unterstützung für Flutter-Projekte. Hier können EntwicklerInnen eigenentwickelte Widgets oder Packages in Form von Packages der Allgemeinheit zur Verfügung stellen. Auf diese Weise können viele Appkomponenten übernommen werden und müssen nicht von jedem/r EntwicklerIn neu implementiert werden.
Wir haben für das Frontend des CTFL-Vertragsmanagers folgende Packages genutzt:
- [table_calendar 3.0.3](https://pub.dev/packages/table_calendar)
- [flutter_launcher_icons 0.9.2](https://pub.dev/packages/flutter_launcher_icons)
- [flutter_native_splash 1.3.3](https://pub.dev/packages/flutter_native_splash)
- [introduction_screen 2.1.0](https://pub.dev/packages/introduction_screen)
- [flutter_login 3.1.0](https://pub.dev/packages/flutter_login)
- [path_provider 2.0.8](https://pub.dev/packages/path_provider)
- [http 0.13.4](https://pub.dev/packages/http)
- [dropdown_plus 0.0.9](https://pub.dev/packages/dropdown_plus)
- [hive 2.0.5](https://pub.dev/packages/hive)
- [hive_flutter 1.1.0](https://pub.dev/packages/hive_flutter)
- [provider 6.0.2](https://pub.dev/packages/provider)
- [datetime_picker_formfield 2.0.0](https://pub.dev/packages/datetime_picker_formfield)

### Lokale Hive Datenbank
Bei [Hive](https://pub.dev/packages/hive) handelt es sich um Package in [pub.dev](https://pub.dev/) welches eine lokale Datenbank auf einem Endgerät erstellt und verwaltet. Wir haben in dieser Datenbank die angelegten Verträge und Labels abgespeichert. Auf diese Weise kann sich der Nutzer auch ohne Internetverbindung seine Verträge anschauen. Das Erstellen, Bearbeiten und Löschen von Verträgen ist im offline-Modus jedoch nicht möglich. Beim Starten der App wird die Hive-Datenbank mit den Daten aus dem Backend abgeglichen und aktualisiert. Zur Applaufzeit werden die Verträge aus der Hive-Datenbank angezeigt. Ein Zugriff auf das Backend erfolgt dann nur noch bei Erstellen, Bearbeiten und Löschen von Verträgen bzw bei Veränderung der Login-Daten.