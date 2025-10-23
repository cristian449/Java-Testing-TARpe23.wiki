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

### 7. Headless Chrome. Levinud piirangud ja vead.

### 8. Miks implicit + explicit koos teevad üleliigseid viivitusi?

### 9. Kuidas jätta Chrome avatuks pärast testi (detach)?

### 10. Java: == vs .equals() Stringide võrdlemisel. Millal true?

### 11. Java: List vs ArrayList. Miks väljad/argumendid tüübiga List?

### 12. JUnit: millal assertEquals vs assertTrue(condition)?

### 13. WebDriverWait: visibilityOfElementLocated vs presenceOfElementLocated. Vahe.

### 14. Maven Surefire: kuidas käivitada üks testiklass või -meetod CLI-st?

### 15. Lokaatoreid püsivamaks: millal kasutada data-* atribuute ja miks?
