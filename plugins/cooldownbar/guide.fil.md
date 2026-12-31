# CooldownBar

Ang mga cooldown ng skill, debuff at buff mo sa isang tingin, para makita mo kung ano ang
parating na muli nang hindi nakatitig sa hotbar. Ipakita silang lahat sa iisang bar, o palutangin
ang isang effect kahit saan sa screen bilang sariling tile o hilera.

![Cooldown bar](media/cooldownbar-bar.png)

## Paano gamitin

1. I-install ang plugin at i-launch ang laro nang **May mod**.
2. Lalabas ang bar bilang isang overlay. I-drag ito kahit saan mo gusto — natatandaan ang
   posisyon.
3. Bawat aktibong effect ay isang tile: cyan para sa cooldown ng skill, pula para sa debuff,
   berde para sa buff. Ipinapakita ng fill bar at ng numero ang natitirang oras; ipinapakita ng
   maliit na chip ang bilang ng stack o charge.
4. Pindutin ang **F8**, i-click ang gear sa bar, o buksan ang CooldownBar mula sa Stellar menu
   para buksan ang **Mga setting**. Bumubukas ito sa gitna ng bar.

![CooldownBar — Mga setting](media/cooldownbar-settings.png)

## Mga setting

May dalawang column ang Mga setting. Sa kaliwa: **Profile**, **Awtomatikong ipakita** at
**Display**. Sa kanan: **Laging ipakita**, ang listahan kung saan ka pumipili ng isa-isang item.
Agad na sine-save ang bawat pagbabago.

### Awtomatikong ipakita

- Inilalagay ng **Ipakita lahat ng skill cooldown**, **Ipakita lahat ng buff** at **Ipakita
  lahat ng debuff** sa Bar ang bawat aktibong effect ng uring iyon, nang hindi ka pumipili ng
  kahit ano.
- Sa ilalim ng bawat isa, ipinapakita rin ng **Ipakita ang nakatago** ang mga effect na karaniwang
  itinatago ng laro. Mabubuksan lang ito habang naka-on ang "Ipakita lahat" nito.

### Laging ipakita

- **Skills / Debuffs / Buffs** — lumipat sa tatlong listahan. Ipinapakita ng bawat tab kung ilan
  ang napili mo.
- **Maghanap** sa listahan ayon sa pangalan o ID; binubura ng ✕ button ang laman ng kahon.
  Ipinapakita ng bawat row ang ID nito, at ang "+N" ay nangangahulugang may N pang ID na
  pareho ang pangalan.
- **Nakatago** — i-on para isama rin sa listahan ang mga effect na karaniwang itinatago ng laro
  (may tag na "nakatago"). Laging nasa listahan ang mga napiling item.
- Lagyan ng check ang isang row para piliin ito. Laging lumalabas sa Bar ang napiling item, kahit
  naka-off ang "Ipakita lahat" ng uri nito. Napupunta sa itaas ng listahan ang mga napili. Alisin
  ang check para kalimutan ang item at ang mga setting nito.
- May chip ang bawat napiling row na nagsasabi kung saan ito lumalabas (**Bar**, **Lumulutang**,
  **Hindi kailanman**). I-click ang chip o ang gear para buksan ang **Setting ng item**.
- I-click ang icon ng item para makita ang paliwanag nito.

### Setting ng item

![CooldownBar — Setting ng item](media/cooldownbar-item-settings.png)

- **Ipakita sa** — **Bar**: laging nasa Bar. **Lumulutang**: sariling maliit na window na
  mailalagay mo kahit saan (tingnan sa ibaba). **Hindi kailanman**: hindi kailanman ipinapakita,
  kahit naka-on ang "Ipakita lahat" ng uri nito — gamitin ito para itago ang isang effect na
  hindi mo kailangan.
- **Kapag hindi aktibo** — **Itago**: lumalabas lang ang item habang naka-cooldown ang skill o
  nasa iyo ang buff / debuff. **Ipakita pa rin**: laging nasa puwesto nito ang item. "Handa" ang
  nakasulat sa skill na walang cooldown; ang buff o debuff na wala sa iyo ay may malabong icon
  at "-". Sa Bar, nasa unahan ang mga item na ito para hindi gumalaw ang puwesto nila.
- **Lumulutang** (para lang sa mga Lumulutang na item):
  - **Estilo** — **Tile** (parisukat na tile, gaya sa Bar) o **Hilera** (ang icon, pangalan at
    natitirang oras ng effect sa loob ng isang bar).
  - **Laki** — sinusunod ng **Default** ang **Default na laki ng lumulutang**, o pumili ng 75%
    hanggang 200% para sa item na ito lang.
  - **Ipakita ang pangalan** (Tile) — sinusunod ng **Default** ang **Ipakita ang pangalan sa
    tile**, o i-on o i-off ang pangalan para sa tile na ito lang.
- Inaalis ng **Alisin sa listahan** ang pagkakapili ng item. Isinasara ng **Tapos** ang window.

### Display

- Itinatakda ng **Background** kung gaano kasolido ang panel ng bar. Sumusunod ang kulay nito sa
  iyong theme.
- Itinatago ng **Itago kung walang laman** (naka-off bilang default) ang bar habang walang
  aktibo. Bumabalik ito sa susunod na cooldown o effect, at laging lumalabas sa HUD layout
  editor. Habang nakatago ito, buksan ang Mga setting gamit ang **F8** o mula sa Stellar menu.
- **Default na laki ng lumulutang** — ang laki ng bawat Lumulutang na item na gumagamit ng
  **Default**.
- **Ipakita ang pangalan sa tile** — isinusulat ang pangalan ng effect sa ilalim ng tile nito,
  sa Bar at sa mga Lumulutang na tile.
- Pindutin ang **?** sa tabi ng isang opsyon para sa maikling paliwanag.

## Mga Lumulutang na item

1. Pumili ng effect sa **Laging ipakita**, buksan ang **Setting ng item** nito at itakda ang
   **Ipakita sa** sa **Lumulutang**.
2. Piliin ang **Estilo** nito: **Tile** o **Hilera**.
3. Buksan ang HUD layout editor. Lumalabas doon ang lahat ng Lumulutang na item, kaya i-drag ang
   bawat isa kung saan mo gusto. Para sa **Hilera**, i-drag ang gilid nito para itakda ang haba.
4. Sa labas ng editor, lumalabas lang ang Lumulutang na item habang aktibo ang effect nito,
   maliban kung **Ipakita pa rin** ang **Kapag hindi aktibo** nito.
5. Hanggang 50 Lumulutang na item ang puwede. Kapag nagamit na ang lahat ng 50, hindi mapipili
   ang **Lumulutang** para sa ibang item hangga't hindi mo ibinabalik ang isa sa **Bar**.

![CooldownBar — Lumulutang](media/cooldownbar-floating.png)

## Mga profile

- Hawak ng profile ang lahat ng setting mo: kung ano ang awtomatikong lumalabas, ang mga napili
  mong item at ang mga opsyon sa display. Gumawa ng iba't ibang setup (halimbawa, isa para sa
  raid) at lumipat-lipat sa mga ito.
- Gumagawa ng profile ang **Bago**, simula sa kopya ng kasalukuyang profile o sa bagong setting.
  Gumagana ang **Palitan** (pangalan) at **Burahin** sa profile na nakapili. Hindi mabubura ang
  **Default**.
- Tinatandaan ng bawat character ang profile na huli nitong ginamit at kusa itong lumilipat doon
  pag-login. Ang character na hindi pa pumipili ay gumagamit ng **Default**.
- Kapag binura ang isang profile, babalik sa **Default** ang mga character na gumagamit nito.

## Mga tip

- Awtomatikong kino-convert ang mga setting mula sa lumang bersyon at pareho pa rin ang itsura.
- May pamalit na icon ang mga effect na walang sariling larawan.
- Ang natitirang oras ay nasa segundo hanggang 99 s (may ikasampu sa ilalim ng 10 s), pagkatapos
  ay nasa minuto (hal. "8m"), pagkatapos ay nasa oras. Ipinapakita ang stack hanggang 99,
  pagkatapos ay "99+".
- Ang mga buff na nire-refresh ang timer kapag may bagong stack ay nananatiling nakikita na may
  tumpak na countdown para sa buong na-refresh na tagal.
