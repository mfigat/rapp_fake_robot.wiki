
# Tutorial podzielony został na trzy części:
* Wprowadzenie
* Instalacja
* Uruchomienie

## Wprowadzenie
W ramach Hackatonu udostępnione zostaną dwa roboty: Nao oraz Elektron. Oba roboty udostępniają szereg serwisów: komunikacyjne, wizyjne oraz ruchowe. Na cele symulacyjne przygotowano symulator Elektrona oraz pakiet rapp_fake_robot, udostępniający podstawowe serwisy komunikacyjne. Pakiet ten umożliwia testowanie podstawowych metod komunikacyjnych na własnym sprzęcie.

Pakiet rapp_fake_robot zawiera dwa serwisy:  
* \rapp_say - serwis przekształcający wejście w postaci tekstu na dźwięk  
<b>Parametry wejściowe:</b>  
request - tekst do syntezy  
language - język w jakim ma być realizowa synteza dźwięku (użyj języka angielskiego)  
<b>Parametry wyjściowe:</b>    
response - czy synteza dźwieku zakończyła się pozytywnie

* \rapp_record - serwis nagrywający dźwięk przez zadany czas  
<b>Parametry wejściowe:</b>    
recordingTime - czas przez który ma być nagrywany dźwięk  
<b>Parametry wyjściowe:</b>    
recordedFileDest - ścieżka do nagranego pliku

## Instalacja
Pakiet rapp_fake_robot wymaga instalacji dwóch zewnętrznych programów festival - do syntezy dźwięku oraz vorbis-tools - zestawu narzędzi służących do nagrywania dźwięku.

Zainstaluj oba programy wpisując w konsoli następujące polecenia:  
<b>Instalacja programu festival:</b>  
```
sudo apt-get install festival
```
oraz  
<b>Instalacja narzędzi vorbis-tools:</b>  
```
sudo apt-get install vorbis-tools
```

## Uruchomienie
Pakiet rapp_fake_robot zawiera dwa skrypty napisane w języku Python:
* fake_nao_comm.py - plik udostępniający dwa serwisy: /rapp_say oraz /rapp_record. Korzysta ze skryptów bashowych say.sh oraz record.sh
* test.py - plik testujący serwisy udostępniane przez fake_nao_comm.py

W celu przetestowania działania serwisów należy wykonać następujące kroki:
* Wyedytuj plik fake_nao_comm.py - plik (na samej górze) zawiera ścieżki do skryptów bashowych say.sh oraz record.sh. Wyedytuj je zgodnie z zasadą: path_to_script_say='./ścieżka_do_pakietu/rapp_fake_robot/scripts/say.sh' oraz path_to_script_record='./ścieżka_do_pakietu/rapp_fake_robot/scripts/record.sh'