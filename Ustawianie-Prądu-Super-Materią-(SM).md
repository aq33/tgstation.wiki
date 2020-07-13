**Uwaga, Air Alarm należy odpalić po skonfigurowaniu pętli chłodzącej, zmiany w ciśnieniu mogą przedwcześnie włączyć SM.**
## Uruchamianie SM
Najważniejsze to chłodzić SM, a jest taka potrzeba gdyż SM pod wpływem gorąca, ciśnienia, laserów wytwarza różne gazy, w tym plazmę i oxygen które w połączeniu tworzą groźny pożar. Na samym początku potrzebujemy 6 tanków plazmy z tank dispensera
![](https://media.discordapp.net/attachments/709313067422318595/722860841342599171/unknown.png)
Wsadzić do radiation collection
![](https://media.discordapp.net/attachments/709313067422318595/722860970854187069/unknown.png)
i klinąć w nie tak, aby fioletowa szyba wysunęła się jak na obrazku.
Następnie, wszystkie pompy wyłączamy/włączamy z maksymalnym ciśnieniem jak na obrazku
![](https://media.discordapp.net/attachments/709313067422318595/722861244410888222/unknown.png)
Jeden z filtrów po prawej musi odfiltrowywać N2 - nitrogen spowrotem do SM. Butle z nitrogenem nie są konieczne Teraz idziemy do kontrolera powietrza przy drzwiach i ustawiamy Scrubery na siphonic i expanded range, a wentylatorach włączamy internal.
![](https://media.discordapp.net/attachments/709313067422318595/722862401778614369/unknown.png?width=1068&height=559)
Teraz idziemy do komputerów i engineering console. wybieramy "Supermatter Monitoring">"Details i sprawdzamy czy temperatura powietrza staje się zimna/niebieska. Jeśli tak to znak że wszystko dobrze podłączyliśmy i uruchamiamy trzy laserowe działa* i szybko uciekamy. Następnym razem gdy będziecie wchodzić do działającej SM włóżcie skafander schowany w tej szafce ![](https://media.discordapp.net/attachments/709313067422318595/722863808921469058/unknown.png) by uniknąć napromieniowania. Okulary w trybie meson chronią przed nabyciem halucynacji.

## Ustawianie SMES/Power Storage Unit
![](https://camo.githubusercontent.com/4be7a3a7d3787bbda47bc764fd92255e07eba9ac/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3636333135323431303931383738303937312f3732363033363737323134343032313534342f756e6b6e6f776e2e706e67)

Jeśli nie ustawimy SMESy nie zmagazynują one energii na czarną godzinę a stacja będzie wolno się ładować niezależnie od tego jak "podkręcimy" SM. W każdym SMES możemy ustawić ile prądu ma do nich wchodzić z SM a ile wychodzić do systemu stacji. Pozycja "Available:" mówi ile prądu dany SMES ma do dyspozycji, ale on nie rozkłada się równomiernie lecz pokolei: 

"Available" odjąć "input" = "Available" kolejnego SMES. Tak więc jedynym miejscem w którym możemy sprawdzić ile prądu produkuje SM jest SMES z najwyższym "Available". W konsoli inżynieryjenj w programie "power monitor" możemy zobaczyć ile prądu SMES-y dostarczają stacji jako "Supply" a ile stacja go pobiera jako "Draw", Dobrze ustawione SMES-y dają małą różnice pomiędzy nimi. Jest kilka wariantów ich ustawienia ale dam to do waszego eksperymentowania, w razie probemów/pytań proszę pisać do @DajKamienia na discordzie. Powodzenia :)
