Grundlegend wird für die Entwicklung der App [React Native](https://facebook.github.io/react-native/) verwendet, welches mittels [Expo](https://expo.io/) getestet und verwendet werden kann. Darüber hinaus werden einige andere Node Module verwendet um die App sowohl funktional als auch optisch aufzuwerten:
* [apollo-fetch](https://github.com/apollographql/apollo-fetch)\
Apollo-fetch ist ein Client-Modul für GraphQL welches es erlaubt Queries und Mutations an einen Server zu senden und dessen Antwort zu empfangen.
* [Native Base](https://nativebase.io/)\
Native Base bietet eine Vielzahl von Elementen, von denen hauptsächlich Cards genutzt werden. Zwar werden viele Aspekte der Cards im [News Feed](https://github.com/NicoPop91/GrafNews/wiki/Dashboard-News-Feed) selbst gestaltet, bildet Native Base die Basis. Im Zusammenhang mit den Cards wird ebenfalls die vom Module bereitgestellte Thumbnail-Komponente verwendet.
* [react-native-device-detection](https://www.npmjs.com/package/react-native-device-detection)\
Es handelt sich hierbei um ein kleines aber sehr nützliches Modul welches es einem erlaubt die folgenden Informationen auszulesen:
  * Pixeldichte
  * Horizontale Pixel
  * Vertikale Pixel
  * Betriebssystem (iOS/Android)
  * Gerätetyp (Smartphone/Tablet/iPhoneX)
* [React Native Elements](https://react-native-training.github.io/react-native-elements/)\
React Native Elements mag nicht das mächtigste UI-Framework sein, doch bietet es einige Komponenten deren Verwendung sich in der App anbieten. So werden von diesem Framework die Listen-, die Button- sowie Icon- bzw. SocialIcon-Komponenten verwendet.
* [react-native-segmented-control-tab](https://github.com/kirankalyan5/react-native-segmented-control-tab)\
Dieses Modul bietet eine Komponente die es erlaubt ein Tab Kontrolle einzubauen, die es erlaubt auf einem Bildschirm zwischen mehreren Ansichten zu wechseln. Sie wird im [News Feed](https://github.com/NicoPop91/GrafNews/wiki/Dashboard-News-Feed) (Wechsel zwischen Fake News und Real News) und in den [Einstellungen](https://github.com/NicoPop91/GrafNews/wiki/Einstellungen) (Wechsel zwischen Subscriptions und Information) verwendet.
* [react-native-storage](https://github.com/sunnylqm/react-native-storage)\
Mit react-native-storage kann man Daten persistent und lokal auf dem mobilen Gerät abspeichern. Das bedeutet, dass Daten, wie zum Beispiel die Subscriptions, auch noch vorhanden sind, wenn die Applikation geschlossen und erneut wieder geöffnet wurde.
* [tcomb-form-native](https://github.com/gcanti/tcomb-form-native)\
Tcomb-form-native ist ein nützliches Modul, wenn es um das erstellen von Formularen geht. Mit dem Modul ist es möglich eine Vielzahl von verschiedene Formularfelder zu erstellen. Dazu zählen u.a. Text-, Datums- oder Boolean-Felder. Damit lassen sich schnell gut aussehende Formulare erstellen, die sich zudem leicht invidualisieren lassen und eine automatische Fehlererkennung bieten.