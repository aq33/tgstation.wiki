#Ustawianie Prądu Super Materią (SM)

## Zawór bezpieczeństwa
Warto taki zrobić na wypadek sabotażu, własnych błędów, eksperymentowania z SM. Dzięki temu gdy ciśnienie w komorze SM stanie się niebezpieczne, możemy w łatwy sposób usunąć nadmiar gazów usuwając "holofirelock" dzielący je od próżni.
W tym celu z szafki atmosferyka wyciągamy "ATMOS holofan projector" który postawia "holofirelock" nieprzepuszczający gazów. Z kolei od chemika bierzemy Thermite (Aluminium+Iron+Oxygen) jako że znacznie szybciej usuwa zbrojone ściany niż ich rozkręcanie, może się też przydać na potem synaptizina na halucynacje (Lithium+Water+Sugar) a także "engineering hardsuit".
Aby thermit zadziałał rozlewamy go harm intent na ścianę w ilości 90u i podpalamy np. spawaczem, umieszczamy "holofirelock" przed ścianą aby nie szarpnęło powietrze gdy ściana zniknie. Najlepiej zrobić dwa takie przejścia jak na obrazku by nie musieć latać na około przez śluzę lub przez komorę SM.
![](https://cdn.discordapp.com/attachments/663152410918780971/726005350473662494/unknown.png)
Holofirelock usuwa się poprzez kliknięcie w nie "ATMOS holofan projector" lub uderzając kilka razy
## Ustawianie SM
SM pod wpływem gorąca, ciśnienia, laserów wytwarza różne gazy, w tym plazmę i oxygen które w połączeniu tworzą pożar, a także ciśnienie jako że im cieplejszy gaz tym większą objętość on zajmuje.
Przykręcamy wrenczem wszystkie kanistry, wszystkie pompy włanczamy na maksymalne ciśnienie.
Włanczamy wszystkie filtry, w dwóch z nich ustawiając plasmę i oxygen do odfiltrowywania aby nie powracały do SM.
Teraz ustawiamy kontroler powietrza podobnie jak na obrazku by wentylatory i scrubber działały z maksymalną wydajnością. Tyle że External Ventylatorów zostawiamy włączony, nie chciało mi się zmieniać obrazka.
![](https://media.discordapp.net/attachments/709313067422318595/722862401778614369/unknown.png?width=1068&height=559)
Jeżeli wszystko gotowe czas obserować poprzez program "Supermatter Monitoring" który możemy uruchomić na engineering console lub pobrać na tableta.
Jeżeli wszystko gra, gazy są chłodne, to uruchamiamy działa.
## Ustawianie SMES/Power Storage Unit
W każdym SMES możemy ustawić ile prądu ma do nich wchodzić z SM a ile wychodzić do systemu stacji. Zasadą jest że prąd z SM ładuje najpierw SMES umieszczony w prawym, dolnym miejscu w stosunku do innych SMES, pozycja "Available:" mówi ile prądu dany SMES ma do dyspozycji, tak więc. "Available" odjąć "input" = "Available" kolejnego SMES. Wobec powyższego proponuje ustawić niemal wszystkie SMES na input 200 output 0, które będą rezerwą do uruchomienia gdy w innych skończy się prąd. a tego po prawej input 200 output 180/200 który zmniejszymy gdy stacja się naładuje np. do 150.
![](https://cdn.discordapp.com/attachments/663152410918780971/726036772144021544/unknown.png)
## Podkręcanie SM
Na Pubby station SM na ustawieniach jak powyżej daje 155 KW energii podczas gdy Naładowana stacja pobiera jej około 130, jeśli pobiera jej mniej oznacza że gdzieś szczury przegryzły kabel. Ludzie na stacji będą się denerwować gdybyśmy Całą moc SM 155 KW skierowali do systemu stacji gdyż ładuje to stacje za wolno. Jeśli mamy energię w SMES możemy na początku z nich jej trohę wyczerpać póki stacja się nie naładuje. Ustawienie SMES nim uruchomimy pompy przy SM może dać nam kawałek dodatkowej energii do SMES. Jednak gdy chcemy na stałe zwiększyć wydajność instalacji należy wprowadzić do niej więcej gazów co można zrobić np. poprzez podłączanie naładowanych kanistrów z atmosferyki.
## Co gdy działa laserowe nie odpalają
## Ponowne uruchomienie ostudzonej SM
Należy rurami a atmosferyki doprowadzić zimny gaz