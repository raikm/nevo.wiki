# Table of Contents
1. [Vacuums](#vacuums)
2. [Weather](#weather)
3. [Package Tracker](#package-tracker)
4. [Todo Apps](#todoapps)
    1. [Things3](#things3)
5. [Plantsensors](#plantsensors)
6. [Homeautomation Backend](#homeautomation-backend)

----
## Vacuums
### Xiaomi Roborock

## Weather

## Package Tracker

### Request one package-number
```javascript

<!--Script-Code kann im unteren Bereich der Seite gesetzt werden, warten Sie, bis die Seite fertig geladen ist um diesen dann auszuführen.-->
<script type="text/javascript" src="//www.17track.net/externalcall.js"></script>
<script type="text/javascript">
function doTrack() {
    var num = 123456
    if(num===""){
        alert("Enter your number."); 
        return;
    }
    YQV5.trackSingle({
        //Erforderlich, die Container ID des Inhalte-Anbieters bestimmen.
        YQ_ContainerId:"YQContainer",
        //Optional, geben Sie Verfolgungsergebnis Höhe an, max Höhe 800px, Standard ist 560px.
        YQ_Height:560,
        //Optional - wählen Sie den Zusteller aus, standardmäßig wird dieser automatisch erkannt.
        YQ_Fc:"0",
        //Optional, geben Sie die Benutzer Interface-Sprache an, die Standardsprache wird automatisch basierend auf den Browser-Einstellungen erkannt.
        YQ_Lang:"en",
        //Erforderlich, geben Sie die Nummer an, die abgefragt werden soll.
        YQ_Num:num
    });
}
</script>
```
### Request multiple package-numbers
```javascript
<!--Behälter ist zur Verwendung für die Anzeige des Verfolgung-Eingabefelds.-->
<div id="YQContainer"></div>

<!--Script-Code kann im unteren Bereich der Seite gesetzt werden, warten Sie, bis die Seite fertig geladen ist um diesen dann auszuführen.-->
<script type="text/javascript" src="//www.17track.net/externalcall.js"></script>
<script type="text/javascript">
YQV5.trackMulti({
    //Erforderlich, die Container ID des Inhalte-Anbieters bestimmen.
    YQ_ContainerId:"YQContainer",
    //Optional, geben Sie Verfolgungsergebnis Höhe an, max Höhe 800px, Standard ist 560px.
    YQ_Height:560,
    //Optional, geben Sie die Benutzer Interface-Sprache an, die Standardsprache wird automatisch basierend auf den Browser-Einstellungen erkannt.
    YQ_Lang:"en"
});
</script>
```

## TodoApps
### Things3

## Plantsensors
### Xiaomi Plantsensors

## Homeautomation Backend
### openhab

link to more details for openhab