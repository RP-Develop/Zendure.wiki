Folgende Einstellungen können für das Erstellen eines MQTT2 Device, welches die LOG Daten anzeigt, benutzt werden.

Bisher konnte ich die log_params_xxx, wie folgt in der jsonMap zuordnen. Bei den anderen habe ich bisher keine eindeutige Bedeutung gefunden. Vielleicht hat einer von euch noch ein gutes Auge.

### jsonMap
log_params_1:Batterie_Ladezustand<br/>
log_params_2:Batterie_Anzahl<br/>
log_params_3:Batterie_1_Ladezustand<br/>
log_params_4:Batterie_2_Ladezustand<br/>
log_params_5:Batterie_3_Ladezustand<br/>
log_params_6:Batterie_4_Ladezustand<br/>
log_params_7:Batterie_1_totalVol<br/>
log_params_8:Batterie_2_totalVol<br/>
log_params_9:Batterie_3_totalVol<br/>
log_params_10:Batterie_4_totalVol<br/>
log_params_11:Batterie_1_PowerFlow<br/>
log_params_12:Batterie_2_PowerFlow<br/>
log_params_13:Batterie_3_PowerFlow<br/>
log_params_14:Batterie_4_PowerFlow<br/>
log_params_15:Batterie_1_minVol<br/>
log_params_16:Batterie_2_minVol<br/>
log_params_17:Batterie_3_minVol<br/>
log_params_18:Batterie_4_minVol<br/>
log_params_19:Batterie_1_maxVol<br/>
log_params_20:Batterie_2_maxVol<br/>
log_params_21:Batterie_3_maxVol<br/>
log_params_22:Batterie_4_maxVol<br/>
log_params_35:Batterie_1_Temperatur<br/>
log_params_36:Batterie_2_Temperatur<br/>
log_params_37:Batterie_3_Temperatur<br/>
log_params_38:Batterie_4_Temperatur<br/>
log_params_48:outputPackPower<br/>
log_params_49:packInputPower<br/>

### readingList
.*/xxxxxx/xxxxxx/log:.* { json2nameValue($EVENT, '', $JSONMAP) }<br/>

### userReadings
Folgende Werte konnte ich noch aus den log_params analysieren. Über userReadings erzeugt, da die Werte teilweise noch betreffs Komma formatiert und der Strom aus Leistung und Spannung berechnet wurde.

Beispiel<br/>
Batterie Temperatur 1 - 26°C | 2 - 24°C | Busspannung 48.4 V<br/>
Output Power 290 W | Spannung 43.5 V | Strom 6.7 A<br/>
Solar 1 Power 146 W | Spannung 30.9 V | Strom 4.7 A<br/>
Solar 2 Power 0 W | Spannung 24.5 V | Strom 0.0 A<br/>

userReadings

outputHomePower:log_params_46.* {<br/>
    my $power = ReadingsNum($name,"log_params_46",0);<br/>
    return $power;<br/>
},<br/>
outputHomeVoltage:log_params_47.* {<br/>
    my $voltage = ReadingsNum($name,"log_params_47",0) / 10;<br/> 
    return sprintf("%.1f",$voltage);<br/>
},<br/>
outputHomeCurrent:(outputHomePower|outputHomeVoltage).* {<br/>
    my $voltage = ReadingsNum($name,"outputHomeVoltage",0);<br/> 
    my $power = ReadingsNum($name,"outputHomePower",0);<br/>
    if(($voltage == 0)||($power == 0)){<br/>
        return sprintf("%.1f",0);<br/>
    }<br/> 
    return sprintf("%.1f",($power / $voltage));<br/>
},<br/>
solarPower1:log_params_45.* {<br/>
    my $power = ReadingsNum($name,"log_params_45",0);<br/>
    return $power;<br/>
},<br/>
solarVoltage1:log_params_71.* {<br/>
    my $voltage = ReadingsNum($name,"log_params_71",0) / 10;<br/> 
    return sprintf("%.1f",$voltage);<br/>
},<br/>
solarCurrent1:(solarPower1|solarVoltage1).* {<br/>
    my $voltage = ReadingsNum($name,"solarVoltage1",0);<br/> 
    my $power = ReadingsNum($name,"solarPower1",0);<br/>
    if(($voltage == 0)||($power == 0)){<br/>
        return sprintf("%.1f",0);<br/>
    }<br/> 
    return sprintf("%.1f",($power / $voltage));<br/>
},<br/>
solarPower2:log_params_44.* {<br/>
    my $power = ReadingsNum($name,"log_params_44",0);<br/>
    return $power;<br/>
},<br/>
solarVoltage2:log_params_70.* {<br/>
    my $voltage = ReadingsNum($name,"log_params_70",0) / 10;<br/> 
    return sprintf("%.1f",$voltage);<br/>
},<br/>
solarCurrent2:(solarPower2|solarVoltage2).* {<br/>
    my $voltage = ReadingsNum($name,"solarVoltage2",0);<br/> 
    my $power = ReadingsNum($name,"solarPower2",0);<br/>
    if(($voltage == 0)||($power == 0)){<br/>
        return sprintf("%.1f",0);<br/>
    }<br/> 
    return sprintf("%.1f",($power / $voltage));<br/>
},<br/>
Batterie_Busspannung:log_params_43.* {<br/>
    my $voltage = ReadingsNum($name,"log_params_43",0) / 10;<br/>
    return sprintf("%.1f",$voltage);<br/>
}<br/>


