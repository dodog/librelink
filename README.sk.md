[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://GitHub.com/Naereen/StrapDown.js/graphs/commit-activity)
[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/hacs/integration)
[![Validate with Hassfest](https://github.com/dodog/librelink/actions/workflows/hassfest.yaml/badge.svg)](https://github.com/dodog/librelink/actions/workflows/hassfest.yaml)
[![Validate with HACS](https://github.com/dodog/librelink/actions/workflows/validate.yaml/badge.svg)](https://github.com/dodog/librelink/actions/workflows/validate.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.txt)
[![English](https://img.shields.io/badge/🇬🇧_EN-blue)](README.md)
[![Slovak](https://img.shields.io/badge/🇸🇰_SK-blue)](README.sk.md)

# Integrácia LibrelinkUp pre Home Assistant 



[integration_librelink]: https://github.com/dodog/librelink.git
[buymecoffee]: https://www.buymeacoffee.com/dodog


> **Poznámka:** Tento fork je pokračovaním neudržiavanej integrácie [librelink](https://github.com/gillesvs/librelink) od [@gillesvs](https://github.com/gillesvs) 

Táto integrácia prepojí údaje vášho kontinuálneho monitora glukózy (CGM) Abbott **FreeStyle LibreLink** do Home Assistant priamo z vášho účtu **LibreLinkUp**.

Pre každého pacienta prepojeného s vaším účtom LibreLinkUp táto integrácia vytvára kompletnú sadu senzorov s vylepšeným výpočtom trendu, ktorý má lepšiu odozvu než natívne zobrazenie trendu senzora.

## Obsah

- [Funkcie](#funkcie)
- [Entity](#vytvorené-entity)
- [Príklady](#príklady-kariet-nástenky)
- [Inštalácia](#inštalácia)
- [Nastavenie](#nastavenie)
- [Odstránenie](#odstránenie)
- [Prispievanie](#prispievanie)
- [Podporte projekt](#️-podporte-projekt)
- [Poďakovanie](#poďakovanie)
---

## Funkcie
- 📈 **Vylepšený výpočet trendu** — Presnejší než natívny trend senzora. Používa vážený priemer cez viacero časových okien (1 min, 5 min, 15 min) so vyhladzovacou logikou na zníženie šumu a lepšie vystihnutie skutočných fyziologických zmien namiesto spoliehania sa na surový natívny trend senzora.
- 🎯 **Čas v rozsahu (TIR 24 h)** — Súvislý 24-hodinový percentuálny podiel nameraných hodnôt v rámci vášho cieľového rozsahu, ktorý pretrváva aj po reštartovaní Home Assistant.
- 🩸 **Senzory pre každého pacienta** — automaticky vytvorí entity pre každého pacienta prepojeného s vaším účtom LibreLinkUp.
- ⏳ **Životnosť senzora** — zobrazuje, kedy bol aktuálny senzor aplikovaný a kedy vyprší.
- ⚠️ **Binárne senzory vysoká/nízka** — okamžite viete, keď je glukóza mimo rozsahu.
- 🖥️ **Všetko sa nastavuje cez používateľské rozhranie HA** — nepotrebujete žiadnu znalosť YAML.
- 🔁 **Overovanie založené na relácii** — token sa automaticky získa na dobu trvania relácie v Home Assistant.
- 🌍 **Podpora viacerých jazykov** — slovenčina, angličtina, nemčina, francúzština, poľština.
[↑ hore](#obsah)


## Vytvorené entity   

### `sensor`

| Senzor | Popis |
|---|---|
| Measurement | Najnovšie meranie glukózy, aktualizované každú minútu, v jednotke zvolenej počas nastavenia (mg/dL alebo mmol/L). |
| Time In Range (24h) | Percentuálny podiel nameraných hodnôt, ktoré sa nachádzajú vo vašom cieľovom rozsahu, za priebežné 24-hodinové obdobie. Funkcia funguje aj po reštarte Home Assistant, keďže sa údaje obnovia z histórie záznamov. |
| Trend | Smer a rýchlosť zmeny glukózy, klasifikované podľa klinických prahov. |
| Glucose Trend Arrow | Vizuálny indikátor šípky: ↑ ↗ → ↘ ↓ |
| Rate of Change | Presná rýchlosť zmeny v mg/dL/min alebo mmol/L/min. |
| Delta 1 min / Delta 5 min / Delta 15 min | Absolútna zmena glukózy za posledných 1, 5 a 15 minút (mg/dL alebo mmol/L). Po reštarte potrebuje niekoľko minút histórie. |
| Application Timestamp | Kedy bol aktuálny senzor aktivovaný. Atribúty zobrazujú sériové číslo a doba životnosti. |
| Expiration Timestamp | Kedy aktuálny senzor vyprší: čas aktivácie a [životnosť senzora](#životnosť-senzora-14-alebo-15-dní). |
| Last Measurement Timestamp | Čas najnovšieho merania prijatého z LibreLinkUp. |


### `binary_sensor`

| Senzor | Popis |
|---|---|
| Je vysoká | `true`, ak je hladina glukózy vyššia ako nastavená horná hranica. |
| Je nízka | `true`, ak je hladina glukózy nižšia ako nastavená dolná hranica. |       

[↑ hore](#obsah)

## Príklady kariet nástenky

Trendy glukózy môžete vizualizovať pomocou 
[`mini-graph-card`](https://github.com/kalkih/mini-graph-card):
<img width="612" height="414" alt="302025877-bfed1b2b-dbf7-4666-a202-885ff3db67b8" src="https://github.com/user-attachments/assets/19257952-2cce-4872-8db3-4738889430b2" />

Pozrite si kompletný príklad tu: [mini-graph-glucose.yml](https://github.com/dodog/librelink/blob/main/custom_components/librelink/mini-graph-glucose.yml) 

alebo môžete použiť [LibreLink Extended Card](https://github.com/dodog/librelink-extended-card) s automatickým načítaním tejto integrácie    
<img width="586" height="265" alt="librelink-extended-card-screenshot" src="https://raw.githubusercontent.com/dodog/librelink-extended-card/refs/heads/main/assets/screenshot.jpg" />

alebo [SugarTV Card](https://github.com/wiltodelta/homeassistant-sugartv-card), ktorá si sama nájde trend a čas merania tejto integrácie (`glucose_value: sensor.jane_doe_measurement`) <br>
<img width="600" alt="SugarTV Card in a wide and a tall dashboard slot" src="https://raw.githubusercontent.com/wiltodelta/homeassistant-sugartv-card/v0.18.0/sugartv-card-layouts.png" />




[↑ hore](#obsah)


## Inštalácia

### Cez **Marketplace (HACS)** (odporúčané)
[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=dodog&repository=librelink&category=integration)

1. Kliknutím na tlačidlo vyššie pridajte tento repozitár `https://github.com/dodog/librelink` do Marketplace (HACS)
2. Kliknite na **stiahnuť** v pravom dolnom rohu a nainštalujte ho.
3. Reštartujte Home Assistant.


### Manuálne

1. Skopírujte priečinok `custom_components/librelink` z tohto repozitára do vášho priečinka `custom_components` v Home Assistant.
2. Reštartujte Home Assistant.

  
[↑ hore](#obsah)

## Nastavenie 

Nastavenie prebieha úplne cez používateľské rozhranie Home Assistant:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=librelink)

1. Kliknite na tlačidlo vyššie alebo Prejdite do **Nastavenia → Zariadenia a služby → Integrácie**.
2. Kliknite na **+ Pridať integráciu** a vyhľadajte **Librelink**.
3. Zadajte **používateľské meno (e-mail)** a **heslo** vášho účtu LibreLinkUp, nie Libreview, a vyberte región Európa.
4. Vyberte **pacienta**, **jednotku** pre hodnoty glukózy a **životnosť senzora** (pozrite nižšie). Môžete tiež zadať voliteľné **zobrazované meno**: prezývku použitú v názve integrácie namiesto skutočného mena pacienta.

Ak má účet viacerých pacientov, integráciu pridajte raz pre každého pacienta. 

**Požiadavky:**
- Platný účet LibreLinkUp.
- Aby mohla integrácia načítavať údaje, musíte najskôr prijať používateľskú zmluvu spoločnosti Abbott v mobilnej aplikácii LibreLinkUp.

> Autentifikačný token sa získa automaticky a zostáva platný počas trvania relácie Home Assistant — nie je potrebná žiadna manuálna správa tokenov.

### Životnosť senzora (14 alebo 15 dní)

LibreLinkUp neuvádza, kedy senzor vyprší, takže integrácia to vypočíta: **čas aktivácie + životnosť senzora**. Životnosť sa nedá spoľahlivo prečítať ani z dát.

Preto si životnosť volíte sami:

| Možnosť | Význam |
|---|---|
| **Automatická** (predvolená) | Staré správanie — odhad z hláseného typu senzora: typ 3 → 14 dní, typ 4 → 15 dní. Môže byť nesprávny, napríklad Libre 2 Plus by bol zobrazený ako 14 dní. |
| **14 dní** | Libre 2, Libre 3 |
| **15 dní** | Libre 2 Plus, Libre 3 Plus |

Toto nastavenie sa uloží pre daného pacienta a platí pre každý nový senzor, ktorý aktivujete, takže ho potrebujete zmeniť len vtedy, keď prejdete na iný typ senzora. Ak ho chcete neskôr zmeniť, otvorte Nastavenia → Zariadenia a služby → LibreLink a kliknite na položku „Konfigurovať“ pri zázname pacienta. Časová pečiatka vypršania platnosti sa aktualizuje okamžite, nie je potrebné reštartovať zariadenie.
### Ak vaše prihlásenie prestane fungovať

Ak LibreLinkUp odmietne uložené prihlasovacie údaje (napríklad preto, že ste zmenili heslo), príjem údajov sa zastaví a Home Assistant zobrazí upozornenie na opravu integrácie. Kliknite na položku „Prekonfigurovať“ a zadajte nové heslo. Položka sa znovu načíta a zachová si svoje entity a zaznamenanú históriu; obnovenie trendových a delta hodnôt potrvá niekoľko minút.

[↑ hore](#obsah)

## Odstránenie

1. Prejdite do **Nastavenia → Zariadenia a služby → LibreLink**.
2. Otvorte menu **⋮** pri zázname pacienta a vyberte **Odstrániť**. Zopakujte pre každého pacienta.
3. Ak ste inštalovali cez Marketplace (HACS), môžete potom odstrániť integráciu v Marketplace (HACS) a reštartovať Home Assistant.

Odstránenie záznamu odstráni jeho zariadenia a entity z Home Assistant. Váš účet LibreLinkUp a vaše dáta u Abbott nie sú ovplyvnené.
                                              
[↑ hore](#obsah)

## Prispievanie

Príspevky do kódu, hlásenia chýb a žiadosti o funkcie sú vítané! Pred otvorením pull requestu alebo problému (issue) si prečítajte [Pokyny pre prispievanie](CONTRIBUTING.md).

[↑ hore](#obsah)


## ❤️ Podporte projekt

Páči sa vám táto integrácia? Dajte jej ⭐ na GitHube. A ak vám táto integrácia pomáha spravovať údaje o vašej cukrovke (alebo vašich blízkych), zvážte podporu jej vývoja::

- ☕ [Kúpiť vývoárovi kávu](https://www.buymeacoffee.com/dodog)
- 💛 [Ko-fi](https://ko-fi.com/dodog)

[↑ hore](#obsah)

## Poďakovanie

Tento projekt je odvodený a vychádza z práce [@gillesvs](https://github.com/gillesvs/librelink), [@kubasaw](https://github.com/kubasaw/librelink) a ďalších

## Licencia

Distribuované pod [MIT licenciou](LICENSE.txt).

---

**Vyhlásenie:** Toto je neoficiálna, komunitou udržiavaná integrácia a nie je spojená s Abbott, ním schválená ani podporovaná. Nie je to medicínske zariadenie a nemala by sa používať ako jediný základ pre rozhodnutia o liečbe cukrovky. Vždy sa riaďte pokynmi vášho poskytovateľa zdravotnej starostlivosti a pri kritických hodnotách sa obráťte na oficiálnu aplikáciu LibreLinkUp/FreeStyle Libre.
