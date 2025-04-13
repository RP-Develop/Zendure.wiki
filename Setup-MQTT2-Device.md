Folgende Einstellungen werden beim ersten Erstellen des MQTT2 Client für das MQTT2 Device automatisch angelegt, können aber auch für bestehenden Devices benutzt werden:

### jsonMap
properties_acMode:acMode<br/>
properties_autoModel:autoModel<br/>
properties_autoRecover:autoRecover<br/>
properties_blueOta:blueOta<br/>
properties_buzzerSwitch:buzzerSwitch<br/>
properties_electricLevel:electricLevel<br/>
properties_gridPower:gridPower<br/>
properties_heatState:heatState<br/>
properties_hubState:hubState<br/>
properties_inputLimit:inputLimit<br/>
properties_inputMode:inputMode<br/>
properties_inverseMaxPower:inverseMaxPower<br/>
properties_masterSoftVersion:masterSoftVersion<br/>
properties_masterSwitch:masterSwitch<br/>
properties_masterhaerVersion:masterhaerVersion<br/>
properties_minSoc:minSoc<br/>
properties_outputHomePower:outputHomePower<br/>
properties_outputHomePowerCycle:outputHomePowerCycle<br/>
properties_outputLimit:outputLimit<br/>
properties_outputPackPower:outputPackPower<br/>
properties_outputPackPowerCycle:outputPackPowerCycle<br/>
properties_packInputPower:packInputPower<br/>
properties_packInputPowerCycle:packInputPowerCycle<br/>
properties_packNum:packNum<br/>
properties_packState:packState<br/>
properties_pass:pass<br/>
properties_passMode:passMode<br/>
properties_pvBrand:pvBrand<br/>
properties_remainInputTime:remainInputTime<br/>
properties_remainOutTime:remainOutTime<br/>
properties_smartMode:smartMode<br/>
properties_smartPower:smartPower<br/>
properties_socSet:socSet<br/>
properties_solarInputPower:solarInputPower<br/>
properties_solarPower1:solarPower1<br/>
properties_solarPower1Cycle:solarPower1Cycle<br/>
properties_solarPower2:solarPower2<br/>
properties_solarPower2Cycle:solarPower2Cycle<br/>
properties_wifiState:wifiState<br/>

### readingList
.*/xxxxxx/xxxxxx/properties/report:.* { json2nameValue($EVENT, '', $JSONMAP, undef, 'packData') }<br/>
.*/xxxxxx/xxxxxx/properties/report:.* { hashKeyRename(json2nameValue($EVENT,undef,undef,'packData'),'packData_(.*)_sn:(.*)','(\\d+)') }<br/>
.*iot/xxxxxx/xxxxxx/properties/read:.* { json2nameValue($EVENT, 'iot_read_', $JSONMAP) }<br/>
.*iot/xxxxxx/xxxxxx/properties/write:.* { json2nameValue($EVENT, 'iot_write_', $JSONMAP) }<br/>

Hinweis: Die ersten beiden Zeilen lassen die Werte der Batterien nach Seriennummer geordnet anzeigen.

### setList
Output:30,60,90,100,200,300,400,500,600,700,800 iot/xxxxxx/xxxxxx/properties/write {"properties":{"outputLimit":$EVTPART1}}<br/> 
Update:noArg iot/xxxxxx/xxxxxx/properties/read {"properties":["getAll"]}<br/>
Bypass:0,1,2 iot/xxxxxx/xxxxxx/properties/write {"properties":{"passMode":$EVTPART1}}<br/> 
autoRecover:0,1 iot/Axxxxxx/xxxxxx/properties/write {"properties":{"autoRecover":$EVTPART1}}<br/> 
Buzzer:0,1 iot/xxxxxx/xxxxxx/properties/write {"properties":{"buzzerSwitch":$EVTPART1}}<br/> 
minSoc:100,200,300,400,500 iot/xxxxxx/xxxxxx/properties/write {"properties":{"minSoc":$EVTPART1}}<br/>

Hinweis: minSoc benötigt eine Angabe in 100'er (= 10%)

Erläuterungen:<br/>
Output: Setzt den Wert der Ausgangsleistung. In der App unter Netzein- & Ausgangseinstellungen.<br/> 
Update: Aktualisiert alle Daten.<br/>
Bypass: 0,1,2 setzt die Bypasseinstellung. 0 = Auto. Wert in passMode zu lesen.<br/>
autoRecover: 0,1 ist der Schalter, um den Bypass am nächsten Tag wieder auf Auto zu schalten.<br/> 
Buzzer: 0,1 schaltet "Sounds" ein/aus.<br/>
minSoc: Akkueinstellung, lässt sich im Bereich von 10% (=100) bis 50% (=500) einstellen.<br/> 