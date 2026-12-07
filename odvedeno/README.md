# Odvedeno – evidence práce pro ERP konzultanta

Odvedeno je aplikace, kterou vyvíjím pro vlastní každodenní práci konzultanta HELIOS iNuvio. Řeší to, co mě v praxi trápilo nejvíc: **kolik času jsem na čem strávil, co přesně jsem udělal a jak to rychle dostat do výkazu a na fakturu.**

Aplikaci vyvíjím s pomocí AI (Claude) – já určuji, co má umět a jak se má chovat, a průběžně ji používám a testuji na své skutečné práci.

> Snímky níže ukazují **ukázková data** s vymyšlenými firmami. Zdrojový kód není veřejný.

![Pracovní plocha](img/pracovni-plocha.png)

## Co umí

- **Měření času** jedním kliknutím na úkolu i podúkolu, přepínání mezi úkoly, ruční zápis času
- **Firmy → projekty → úkoly → podúkoly (checklist)** ve stromu i v tabulce
- **Pracovní zápis** ke každému úkolu a podúkolu – technické zápisy s nadpisy, tabulkami a příkazy
- **Poznámky, odkazy a soubory** u úkolu (PDF, obrázky, screenshot přes Ctrl+V)
- **Denní výkaz pro Helios** – text vygenerovaný z dnešních úkolů, jedním tlačítkem do schránky
- **Fakturace** – režie / k fakturaci / vyfakturováno, sazby podle druhu práce, faktury
- **Statistiky** – odpracované hodiny, druhy práce, porovnání s předchozím obdobím
- **Mobilní verze** – stejná aplikace na telefonu, data se synchronizují
- Nic se nezmění bez potvrzení, každé tlačítko říká, co udělá

## Ukázky

### Úkoly ve stromu firem a projektů
![Úkoly](img/ukoly.png)

### Úkol s pracovním zápisem
![Pracovní zápis](img/ukol-pracovni-zapis.png)

### Checklist podúkolů
![Checklist](img/ukol-checklist.png)

### Denní výkaz
![Denní výkaz](img/denni-vykaz.png)

### Statistiky
![Statistiky](img/statistiky.png)

### Fakturace
![Fakturace](img/fakturace.png)

### Na telefonu

<p>
<img src="img/mobil-pracovni-plocha.png" width="240" alt="Pracovní plocha na telefonu">
<img src="img/mobil-ukoly.png" width="240" alt="Úkoly na telefonu">
<img src="img/mobil-ukol-pracovni-zapis.png" width="240" alt="Pracovní zápis na telefonu">
</p>

## Jak vzniká

- Jedna webová aplikace v čistém JavaScriptu, bez frameworku
- Běží jako aplikace v Claude, data v cloudu, na počítači i na telefonu
- Vyvíjím ji průběžně podle toho, co v práci potřebuji – každá verze se testuje na skutečném provozu

---

Autor: [Marián Sopoliga](https://www.linkedin.com/in/marian-sopoliga/) · ERP konzultant HELIOS iNuvio
