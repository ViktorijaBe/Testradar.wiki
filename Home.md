# Förderradar

Der Förderradar ist ein Scraper auf Ruby-Basis, der bestimmte Seiten nach Förderausschreibungen durchsucht. 

Das große Ziel ist, diesen zu einem Crawler weiter zu entwickeln, der später unter Verwendung bestimmter Keywords selbstständige Entscheidungen treffen kann, ob eine Förderausschreibung für das Unternehmen relevant ist oder nicht.




## Vorgegebene Quellen

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-e3zv{font-weight:bold}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">Name</th>
    <th class="tg-031e">Link</th>
  </tr>
  <tr>
    <td class="tg-e3zv">BMBF</td>
    <td class="tg-031e">http://www.bmbf.de/foerderungen/677.php</td>
  </tr>
  <tr>
    <td class="tg-e3zv">BMWi</td>
    <td class="tg-031e">http://www.bmwi.de/DE/Service/ausschreibungen.html</td>
  </tr>
  <tr>
    <td class="tg-e3zv">BMUB</td>
    <td class="tg-031e">http://www.bmub.bund.de/bmub/ausschreibungen/vergabeverfahren/</td>
  </tr>
  <tr>
    <td class="tg-e3zv">BBSR</td>
    <td class="tg-031e">http://www.bbsr.bund.de/BBSR/DE/Aktuell/Forschungsprojekte/forschungsprojekte_node.html</td>
  </tr>
  <tr>
    <td class="tg-e3zv">PtJ</td>
    <td class="tg-031e">https://www.ptj.de/news</td>
  </tr>
  <tr>
    <td class="tg-e3zv">VDE/VDI</td>
    <td class="tg-031e">http://www.vdivde-it.de/news</td>
  </tr>
  <tr>
    <td class="tg-e3zv">NKS Verkehr</td>
    <td class="tg-031e">http://www.nks-verkehr.eu/</td>
  </tr>
  <tr>
    <td class="tg-e3zv">NKS Umwelt</td>
    <td class="tg-031e">https://www.nks-umwelt.de/index.php?index=64</td>
  </tr>
  <tr>
    <td class="tg-e3zv">NKS Energie</td>
    <td class="tg-031e">https://www.nks-energie.de/Aktuelles_NKS_Newsservice</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Horizon 2020</td>
    <td class="tg-031e">http://ec.europa.eu/programmes/horizon2020/en/newsroom/550/</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Förderdatenbank</td>
    <td class="tg-031e">http://www.foerderdatenbank.de/Foerder-DB/Navigation/Aktuelles/nachrichten.html</td>
  </tr>
  <tr>
    <td class="tg-e3zv">eMo</td>
    <td class="tg-031e">http://www.emo-berlin.de/de/service/foerderung/</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Research &amp; Innovation</td>
    <td class="tg-031e">http://ec.europa.eu/research/participants/portal/desktop/en/opportunities/h2020/call_updates.html</td>
  </tr>
  <tr>
    <td class="tg-e3zv">IBB</td>
    <td class="tg-031e">http://www.ibb.de/Foerderangebote.aspx</td>
  </tr>
</table>



## Arbeitsansatz

Anfangs habe ich versucht den Förderradar mit dem Ruby-Gem Wombat zu entwickeln. Nach den ersten Versuchen in einer Testumgebung wurde schnell klar, dass es kein richtiger Ansatz für den Förderradar ist. Die Ergebnisse wurden alle in einer Zeile ausgeben, die man auch nicht formatieren konnte.

Bei einem weiteren Versuch den Förderradar zu programmieren habe ich mich für das Ruby-Gem Nokogiri entschieden. Die eigens definierte Ausgabe von Nokogiri ist besser, jedoch sind die Quellseiten so formatiert, dass mann sich keine einheitliche Ergebnisse ausliefern lassen kann.



## Probleme bei der Entwicklung

Während der Entwicklung sind sowohl inhaltliche, als auch programmiertechnische Probleme aufgetaucht.

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-s6z2{text-align:center}
.tg .tg-asmn{font-weight:bold;font-size:18px;text-align:center}
.tg .tg-30rh{font-style:italic;text-align:center}
</style>
<table class="tg">
  <tr>
    <th class="tg-asmn">Quelle</th>
    <th class="tg-asmn">inhaltlich</th>
    <th class="tg-asmn">programmiertechnisch</th>
    <th class="tg-asmn">möglicher Lösungsansatz</th>
  </tr>
  <tr>
    <td class="tg-30rh">BMBF</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">-</td>
  </tr>
  <tr>
    <td class="tg-30rh">BMWi</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">• Behörde<br>und Frist haben selbe Bezeichnung</td>
    <td class="tg-s6z2">• vllt über CSS-Path versuchen</td>
  </tr>
  <tr>
    <td class="tg-30rh">BMUB</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">• keine aktuellen Ausschreibungen, also auch,keine Programmierung erstmal möglich</td>
    <td class="tg-s6z2">-</td>
  </tr>
  <tr>
    <td class="tg-30rh">BBSR</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">• keine class-Attribute<br>• einzelne Elemente in &lt;tr&gt;</td>
    <td class="tg-s6z2">• Tabelle komplett abbilden lassen</td>
  </tr>
  <tr>
    <td class="tg-30rh">PtJ</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">-</td>
  </tr>
  <tr>
    <td class="tg-30rh">VDE/VDI</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">-</td>
  </tr>
  <tr>
    <td class="tg-30rh">NKS Verkehr</td>
    <td class="tg-s6z2">• News, nicht nur Ausschreibungen <br>• nur ein Bericht bei News(weiß nicht, ob aktuell oder immer)</td>
    <td class="tg-s6z2">• Klassen haben dieselbe Bezeichnug</td>
    <td class="tg-s6z2">• vllt über CSS-Path versuchen</td>
  </tr>
  <tr>
    <td class="tg-30rh">NKS Umwelt</td>
    <td class="tg-s6z2">• Verweis<br>auf Horizon 2020, wäre doppelte Arbeit</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">-</td>
  </tr>
  <tr>
    <td class="tg-30rh">NKS Energie</td>
    <td class="tg-s6z2">• Verweis<br>auf Horizon 2020, wäre doppelte Arbeit</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">-</td>
  </tr>
  <tr>
    <td class="tg-30rh">Horizon 2020</td>
    <td class="tg-s6z2">• Unterpunkt von Research &amp; Innovation, wiederholte Arbeit</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">-</td>
  </tr>
  <tr>
    <td class="tg-30rh">Förderdatenbank</td>
    <td class="tg-s6z2">• Filter müssen gesetzt werden</td>
    <td class="tg-s6z2">• durch Filtersetzung keine Veränderung des Links</td>
    <td class="tg-s6z2">• Programm,<br>welches Filter setzen kann modellieren</td>
  </tr>
  <tr>
    <td class="tg-30rh">eMo</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">• jede Abteilung auf der Seite gleich benannt<br>• jedes Textelement auch gleich benannt</td>
    <td class="tg-s6z2">• evtl ein Programm, welches die Elemente differenzieren kann</td>
  </tr>
  <tr>
    <td class="tg-30rh">Research &amp; Innovation</td>
    <td class="tg-s6z2">• mehrere Tabellenseiten</td>
    <td class="tg-s6z2">• durch Anklicken einer anderen Tabellenseite keine Änderung des Links</td>
    <td class="tg-s6z2">• evtl ein Programm, welches die Seiten anklicken kann</td>
  </tr>
  <tr>
    <td class="tg-30rh">IBB</td>
    <td class="tg-s6z2">• Filtersetzung bei Ausschreibungen zwingend<br>notwendig<br>• untere<br>Bereich hat nicht wirklich Förderinformationen</td>
    <td class="tg-s6z2">-</td>
    <td class="tg-s6z2">• Modellierung eines Programms mit Filtersetzung</td>
  </tr>
</table>





**Das Projekt wurde nicht beendet.**