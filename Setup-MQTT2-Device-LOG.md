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

### readingList
.*/xxxxxx/xxxxxx/log:.* { json2nameValue($EVENT, '', $JSONMAP) }<br/>


