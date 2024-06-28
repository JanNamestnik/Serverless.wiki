<strong> Kazalo vsebine:</strong> 
  <ol>
    <li>
      <a href="#Uvod">Uvod</a>
      <ul>
        <li><a href="#Namen">1.1 Namen</a></li>
        <li><a href="#Ciljna-publika">1.2 Ciljna publika</a></li>
        <li><a href="#Namen-uporabe">1.3 Namen uporabe</a></li>
        <li><a href="#Obseg-izdelka">1.4 Obseg izdelka</a></li>
        <li><a href="#Definicije-in-kratice">1.5 Definicije in kratice</a></li>
      </ul>
    </li>
    <li>
        <a href="#Splošen-opis">Splošen opis</a>
        <ul>
            <li><a href="#Potrebe-uporabnikov">2.1 Potrebe uporabnikov</a></li>
            <ul>
                <li><a href="#Primarni-uporabniki">2.1.1 Primarni uporabniki</a></li>
                <li><a href="#Sekundarni-uporabniki">2.1.2 Sekundarni uporabniki</a></li>
            </ul>
            <li><a href="#Predpostavke-in-odvisnosti">2.2 Predpostavke in odvisnosti</a></li>
            <ul>
                <li><a href="#Predpostavke">2.2.1 Predpostavke</a></li>
                <li><a href="#Odvisnosti">2.2.2 Odvisnosti</a></li>
            </ul>
        </ul>
    </li>
    <li><a href="#Značilnosti-in-zahteve-sistema">Značilnosti in zahteve sistema</a></li>
    <ul>
         <li><a href="#Funkcionalne-zahteve">3.1 Funkcionalne zahteve</a></li>
         <li><a href="#Zahteve-za-zunanje-vmesnike">3.2 Zahteve za zunanje vmesnike</a></li>
         <li><a href="#Značilnosti-sistema">3.3 Značilnosti sistema</a></li>
         <li><a href="#Nefunkcionalne-zahteve">3.4 Nefunkcionalne zahteve</a></li>
    </ul>
  </ol>

<h2 id="Uvod">1. Uvod</h2>

<h3 id="#Namen">1.1 Namen</h3>

Digitalni dvojček Maribor bo interaktivna platforma, ki prikazuje aktualne dogodke v mestu Maribor. Namen projekta je omogočiti prebivalcem in obiskovalcem mesta dostop do informacij o različnih dogodkih na enem mestu.

<h3 id="#Ciljna-publika">1.2 Ciljna publika</h3>

- Prebivalci mesta Maribor
- Obiskovalci mesta Maribor
- Organizatorji dogodkov
- Mestne oblasti

<h3 id="#Namen-uporabe">1.3 Namen uporabe</h3>

Platforma bo omogočala:
- Spremljanje aktualnih dogodkov v realnem času
- Prikaz lokacij dogodkov na interaktivnem zemljevidu
- Obveščanje o prihajajočih dogodkih
- Možnost filtriranja dogodkov po kategorijah (kulturni, športni, izobraževalni itd.)


<h3 id="#Obseg-izdelka">1.4 Obseg izdelka</h3>

Digitalni dvojček bo vključeval:

- Spletno aplikacijo z interaktivnim zemljevidom
- Namizna aplikacija za pridobivanje dogodkov in upravljanje z bazo
- Administracijski portal za organizatorje dogodkov
- API za dostop do podatkov o dogodkih


<h3 id="#Definicije-in-kratice">1.5 Definicije in kratice</h3>

- API: Application Programming Interface
- GIS: Geographic Information System
- UX: User Experience
- GUI Graphical user interface


<h2 id="Splošen-opis">2. Splošen opis</h2>

<h3 id="#Potrebe-uporabnikov">2.1 Potrebe uporabnikov</h3>

<h4 id="#Primarni-uporabniki">2.1.1 Primarni uporabniki</h4>

- Prebivalci in obiskovalci mesta Maribor, ki želijo spremljati dogodke v mestu.

<h4 id="#Sekundarni-uporabniki">2.1.2 Sekundarni uporabniki</h4>

- Organizatorji dogodkov, ki želijo promovirati svoje dogodke.
- Mestne oblasti, ki želijo povečati udeležbo na mestnih dogodkih.


<h3 id="#Predpostavke-in-odvisnosti">2.2 Predpostavke in odvisnosti</h3>

<h4 id="#Predpostavke">2.2.1 Predpostavke</h4>

- Uporabniki imajo dostop do interneta.
- Organizatorji dogodkov bodo redno posodabljali podatke o dogodkih.

<h4 id="#Odvisnosti">2.2.2 Odvisnosti</h4>

- Sistem bo odvisen od zunanjih API-jev za geolokacijske storitve.
- Dostop do najnovejših podatkov o dogodkih bo odvisen od pravočasnih posodobitev s strani organizatorjev.


<h2 id="Značilnosti-in-zahteve-sistema">3. Značilnosti in zahteve sistema</h2>

<h3 id="#Funkcionalne-zahteve">3.1 Funkcionalne zahteve</h3>

- Interaktivni zemljevid s prikazom lokacij dogodkov.
- Možnost filtriranja dogodkov po kategorijah in datumih.
- Notifikacije o prihajajočih dogodkih.
- Uporabniški profil za prilagoditev nastavitev obveščanja.


<h3 id="#Zahteve-za-zunanje-vmesnike">3.2 Zahteve za zunanje vmesnike</h3>

- API za pridobivanje podatkov o dogodkih.
- Integracija z GIS storitvami za prikaz zemljevidov.

<h3 id="#Značilnosti-sistema">3.3 Značilnosti sistema</h3>

- Intuitiven in odziven uporabniški vmesnik.
- Varnostna zaščita za osebne podatke uporabnikov.
- Visoka razpoložljivost in zanesljivost sistema.

<h3 id="#Nefunkcionalne-zahteve">3.4 Nefunkcionalne zahteve</h3>

- Sistem mora podpirati visoko število sočasnih uporabnikov.
- Hitra odzivnost aplikacij.
- Skalabilnost za prihodnje nadgradnje in razširitve.

