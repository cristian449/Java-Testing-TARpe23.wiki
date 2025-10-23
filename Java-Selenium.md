# Teooria küsimused:

### 1. Implicit wait vs explicit wait. Millal kumb?

**Implicit wait**

An implicit wait is to tell WebDriver to poll the DOM for a certain amount of time when trying to find an element or elements if they are not immediately available. The default setting is 0, meaning disabled. Once set, the implicit wait is set for the life of the session.

**Explicit wait**

* An explicit wait in Selenium is the code that you write to wait for a certain condition to occur before proceeding. You can use the WebDriverWait class, Thread.Sleep, or write your own from scratch.


* Recommended way to wait in your tests


* The easiest way to use this is through the ExpectedConditions class that Selenium provides us. The driver will try an action repeatedly (is element visible, is element present, is button clickable…) until the action can be accomplished or an exception is thrown

**Mida kasutada?**

Kasuta ainult Explicit wait’i, mitte Implicit wait’i.
Implicit wait rakendub kõigile elementidele automaatselt ja võib segada Seleniumi sisemist tööloogikat, eriti kui kasutada koos Explicit wait’iga – see tekitab ettearvamatut („undefined“) käitumist. Explicit wait on täpsem ja usaldusväärsem, sest seda juhid ise konkreetses koodilõigus.

### 2. findElement vs findElements. Mis juhtub, kui elementi pole?

findElement() viskab NoSuchElementException-i, kui elementi ei leita, ja skript katkeb.
findElements() tagastab tühja listi, kui elementi pole, mistõttu skript saab edasi jätkata ilma veata.



### 3. NoSuchElementException vs TimeoutException. Põhjuste vahe.

NoSuchElementException tekib siis, kui elementi ei eksisteeri DOM-is sel hetkel, kui WebDriver seda otsib. See juhtub kohe, kui otsing ebaõnnestub (v.a kui on seatud implicit wait).

TimeoutException tekib siis, kui Selenium ootas määratud aja jooksul, kuid element ei muutunud oodatud olekusse (nt ei muutunud nähtavaks või klikitavaks).

Ehk:

NoSuchElementException → elementi pole üldse.

TimeoutException → element on olemas, aga ei täitnud ootustingimust aja jooksul.



### 4. StaleElementReferenceException. Põhjused ja tüüplahendused.

StaleElementReferenceException tekib siis, kui varem leitud element pole enam DOM-iga seotud — näiteks pärast lehe uuendamist, AJAX/JavaScripti muudatust või elemendi uuesti renderdamist.

**Põhjused:**

* Leht laeti või navigeeriti uuesti.

* DOM muutus (AJAX, JS, raamistikud nagu React).

* Element kustutati või loodi uuesti.

* Vahetati frame’i või akent.

**Tüüplahendused:**

* Leia element uuesti enne tegevust (driver.findElement(...)).

* Kasuta WebDriverWait-i, et oodata stabiilset olekut.

* Kasuta try-catch blokki ja proovi uuesti.

* Vajadusel värskenda leht (driver.navigate().refresh()).

### 5. CSS vs XPath. Miks 80% juhtudest CSS on eelistatud?

CSS on eelistatud umbes 80% juhtudest, sest see on kiirem, lihtsam ja stabiilsem kui XPath.

**Põhjused:**

* CSS töötab otse brauseri mootoris, mistõttu on täitmine kiirem kui XPath-il.

* CSS väljendid on lühemad ja loetavamad, lihtsam hooldada.

* XPath on keerulisem ja aeglasem, eriti kui liigub DOM-is tagurpidi või kasutab keerukaid tingimusi.

* CSS lokaatoreid on vähem tundlikud DOM-i väikeste muutuste suhtes, muutes testid töökindlamaks.

* XPathi kasutatakse peamiselt siis, kui on vaja liikuda vanema või eelneva elemendi suunas — mida CSS ei toeta.

### 6. Page Object Model. Põhiprintsiibid.

Page Object Model (POM) põhiprintsiibid:

* Eesmärk: eraldada lehe elemendid ja nende toimingud testikoodist, et testid oleksid loetavamad ja hooldatavamad.

* Kapseldus: test ei tohi teada, kuidas tegevus toimub — ainult mida tehakse (nt loginPage.enterUsername() mitte driver.findElement(...).sendKeys()).

* Üksikvastutuse printsiip: iga leheklass vastutab vaid ühe konkreetse lehe või komponendi eest.

* Korduvkasutatavus: elemendid ja meetodid asuvad ühes kohas, nii et kui leht muutub, uuendatakse ainult seda klassi, mitte teste.

* Loetavus: testkood jääb inimkeelselt arusaadavaks (nt loginPage.loginAs("user", "pass")).

Suurtel vormilehtedel jaotatakse väljad loogilisteks alamosadeks või objektideks (nt UserInfo, AddressInfo) ja edastatakse need meetodile (fillForm(UserInfo user)), mitte ei looda kümneid eraldi sisestusmeetodeid.

### 7. Headless Chrome. Levinud piirangud ja vead.

**Headless Chrome – levinud piirangud ja vead koos:**

* Visuaalsed elemendid ei renderdu – ekraanitõmmised ja visuaalsed kontrollid võivad erineda tavalisest Chrome’ist.

* JavaScripti ja animatsioonide käitumine võib mõnikord erineda (nt hover, drag-and-drop või canvas-elemendid ei tööta ootuspäraselt).

* Failide allalaadimine ja OS-i dialoogiaknad ei toimi vaikimisi ilma lisaseadeteta.

* Mõned veebilehed tuvastavad headless-režiimi (navigator.webdriver = true) ja blokeerivad juurdepääsu.

* GPU-renderdus ja video/helitöötlus on keelatud või piiratud.

* Veateated ja logid võivad erineda — näiteks ei kuvata mõningaid JavaScript-vigade teateid.

* Testide silumine on raskem, sest brauseriakent ei näe.

### 8. Miks implicit + explicit koos teevad üleliigseid viivitusi?

Implicit ja explicit waitide kooskasutamine tekitab üleliigseid viivitusi, sest need summeeruvad iga otsingu korral.

### 9. Kuidas jätta Chrome avatuks pärast testi (detach)?

Chrome’i saab pärast Seleniumi testi avatuks jätta, lisades detach=True valiku Chrome’i seadistustesse (add_experimental_option("detach", True)) ja mitte kutsudes välja driver.quit(). Kui siiski sulgub, võib probleem olla kasutatav IDE (nt PyCharm), mis lõpetab protsessi koos skriptiga — sel juhul tasub skript käivitada käsurealt või kasutada Chrome’i remote debugging režiimi.

### 10. Java: == vs .equals() Stringide võrdlemisel. Millal true?

== tagastab true ainult siis, kui mõlemad Stringid viitavad täpselt samale objektile (sama reference), näiteks stringi literalite puhul, mis on interned. .equals() tagastab true siis, kui Stringide sisu (märgisjärk) on sama, sõltumata sellest, kas objektid on erinevad.

### 11. Java: List vs ArrayList. Miks väljad/argumendid tüübiga List?

Java’s List on liides (interface), ArrayList on selle konkreetne teostus. Parim tava on kasutada väljade ja argumentide tüübina List, sest see võimaldab hiljem vajadusel muuta teostust (nt LinkedList) ilma, et kogu kood tuleks muuta. ArrayList kasutatakse ainult siis, kui on vaja selle spetsiifilisi meetodeid nagu ensureCapacity või trimToSize.

### 12. JUnit: millal assertEquals vs assertTrue(condition)?

AssertEquals(expected, actual) kasutatakse siis, kui soovid testida kahe väärtuse täpset võrdsust. assertTrue(condition) aga kontrollib lihtsalt, et antud tingimus oleks tõene.

### 13. WebDriverWait: visibilityOfElementLocated vs presenceOfElementLocated. Vahe.

presenceOfElementLocated kontrollib, et element eksisteeriks DOM-is, aga ei pruugi olla nähtav kasutajale.
visibilityOfElementLocated kontrollib, et element oleks DOM-is olemas ja nähtav (st kõrgus ja laius > 0 ning nähtav ekraanil).

Seega kautame presence siis, kui piisab ainult elemendi olemasolust, ja visibility siis, kui pead sellega ka suhtlema (nt klikkima või teksti lugema).

### 14. Maven Surefire: kuidas käivitada üks testiklass või -meetod CLI-st?

Käivita üks testiklass CLI-st: mvn -Dtest=TestKlass nimi test
Käivita üks testimeetod: mvn -Dtest=TestKlass#meetodiNimi test

### 15. Lokaatoreid püsivamaks: millal kasutada data-* atribuute ja miks?

data-* atribuute kasutatakse, kui tahme HTML-is lisada elementidele lisainfot, mis ei mõjuta otse stiili ega käitumist, aga mida saab JavaScripti või CSS-iga lugeda. Need teevad lokaatoreid püsivamaks, sest:

* Võid kasutada identifikaatorina või filtrina ilma klassi või ID-dega konflikte tekitamata.

* Elemendi loogikat või testiandmeid saab hoida eraldi, mis ei sõltu visuaalsest struktuurist.

* Testides või skriptides saad neid kasutada stabiilse ja muutumatu viitena (document.querySelector('[data-test="submit"]')), isegi kui klassid/ID-d muutuvad.

Seega püsivuse tagamiseks testides ja JS-i skriptides on data-* sageli parem kui klassid või ID-d.
