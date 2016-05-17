# Tutorial podzielony został na trzy części:
a) Wprowadzenie
b) Instalacja
c) Uruchomienie

## # Wprowadzenie
W ramach Hackatonu udostępnione zostaną dwa roboty: Nao oraz Elektron. Oba roboty udostępniają szereg serwisów: komunikacyjne, wizyjne oraz ruchowe. Na cele symulacyjne przygotowano symulator Elektrona oraz pakiet rapp_fake_robot, udostępniający podstawowe serwisy komunikacyjne.

Pakiet rapp_fake_robot zawiera dwa serwisy:
a) \rapp_say - serwis przekształcający wejście w postaci tekstu na dźwięk (textToSpeech)
Parametry wejściowe:
request - tekst do syntezy
language - język w jakim ma być realizowa synteza dźwięku (użyj języka angielskiego)
Parametry wyjściowe:
response - czy synteza dźwieku zakończyła się pozytywnie
b) \rapp_record - serwis nagrywający dźwięk przez zadany czas
Parametry wejściowe:
recordingTime - czas przez który ma być nagrywany dźwięk
Parametry wyjściowe:
recordedFileDest - ścieżka do nagranego pliku

Krótki tutorial: