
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

## Instalacja i pobranie
Pakiet rapp_fake_robot wymaga instalacji dwóch zewnętrznych programów festival - do syntezy dźwięku oraz vorbis-tools - zestawu narzędzi służących do nagrywania dźwięku.

Zainstaluj oba programy wpisując w konsoli następujące polecenia:  
* <b>Instalacja programu festival:</b>  
```
sudo apt-get install festival
```

* <b>Instalacja narzędzi vorbis-tools:</b>  
```
sudo apt-get install vorbis-tools
```

Dodatkowo należy stworzyć katalog roboczy w którym będzie znajdował się pakiet rapp_fake_robot. Wykonaj kolejne kroki w celu stworzenia katalogu roboczego oraz pobrania pakietu z github'a:

* <b>Zainicjuj workspace:</b>  
```
source /opt/ros/indigo/setup.bash
mkdir -p ~/path_do_workspace/your_workspace/src
cd ~/path_do_workspace/your_workspace/src
catkin_init_workspace
```

* <b>Pobierz pakiet z githuba:</b>
```
cd ~/path_do_workspace/your_workspace/src
git clone https://github.com/mfigat/rapp_fake_robot.git 
```

* <b>Skompiluj pakiet:</b>
```
source /opt/ros/indigo/setup.bash
cd ~/path_do_workspace/your_workspace
catkin_make
```

## Uruchomienie
Pakiet rapp_fake_robot zawiera dwa skrypty napisane w języku Python:
* fake_nao_comm.py - plik udostępniający dwa serwisy: /rapp_say oraz /rapp_record. Korzysta ze skryptów bashowych say.sh oraz record.sh
* test.py - plik testujący serwisy udostępniane przez fake_nao_comm.py, wykorzystuje skrypt fake_nao_wrapper.py udostępniający funkcje obudowujące komunikację z serwerem z wykorzystaniem struktury ramowej ROS.

W celu przetestowania działania serwisów należy wykonać następujące kroki:
* <b>Wyedytuj plik fake_nao_comm.py</b>
Plik (na samej górze) zawiera ścieżki do skryptów bashowych say.sh oraz record.sh. Wyedytuj je zgodnie z zasadą: path_to_script_say='./path_to_rapp_fake_robot/scripts/say.sh' oraz path_to_script_record='./path_to_rapp_fake_robot/scripts/record.sh'

* <b>Uruchom serwer udostępniający serwisy: /rapp_say oraz /rapp_record</b>
```
cd ~/path_do_workspace/your_workspace
source devel/setup.bash
roslaunch rapp_fake_robot rapp_fake_robot.launch
```

* <b>Uruchom klienta testującego serwisy:</b>
W tym kroku zostanie uruchomiony klient testujący działanie dwóch serwisów: /rapp_say oraz /rapp_record. Wywołując klienta przekazujemy odpowiednie argumenty wejściowe: [tekst_do_syntezy czas_nagrywania]. Klient wykona sekwencyjnie syntezę tekstu wejściowego, a następnie nagranie dźwięku przez zadany czas. 

Otwórz nowy terminal i wpisz w nim następujące polecenia:
```
cd ~/path_do_workspace/your_workspace
source devel/setup.bash
# Pierwszy parametr przekazany dotyczy tekstu do syntezy, drugi czasu nagrywania dźwięku
# rosrun rapp_fake_robot test.py tekst_do_syntezy czas_nagrywania
# Przykładowe wywołanie:
rosrun rapp_fake_robot test.py "Ala has a cat" 5
```
Z głośników komputera powinien być słyszalny dźwięk: "Ala has a cat". A następnie nagrany zostanie dźwięk do pliku o ścieżce zdefiniowanej w file_name umieszczonej w skrypcie fake_nao_comm.py