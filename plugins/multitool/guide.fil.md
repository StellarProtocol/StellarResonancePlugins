# MultiTool

Ilang maliliit na tool para gumaan ang laro, sa iisang window: i-mute ang mga instrumento ng ibang player,
awtomatikong tanggapin ang mga imbitasyon mula sa mga taong pinili mo, i-unlock ang lahat ng wikang kasama sa game
client na ito, agad na ipakita ang usapan ng NPC, mas maayos na laban, screensaver para sa oras na wala ka, at pag-aayos sa ilang sariling screen ng laro. Tinutulungan ka rin ng Dungeon tool na mas mabilis matapos ang mga dungeon.

![MultiTool hub](media/hub.png)

## Pagsisimula

1. I-install ang plugin at i-launch ang laro nang **May mod**.
2. Mag-log in sa isang character, buksan ang Stellar menu at i-click ang **MultiTool**.
3. I-click ang card ng tool para buksan ito. Ipinapakita ng bawat card kung ano ang ginagawa ng tool na iyon ngayon.
4. Ipinapakita ng MultiTool ang mga window nito sa wikang pinili mo sa settings ng Stellar. Kapag pinalitan mo ang wika roon, agad itong sumusunod.

## I-mute ang Instrumento

Patahimikin ang instrumento ng ibang player na tumutugtog sa malapit. Ang mga nota lang ang nawawala: ang tumutugtog,
ang animation niya at ang nameplate niya ay nananatiling gaya ng dati.

![I-mute ang Instrumento](media/band-mute.png)

- **Paganahin**: ino-on o ino-off ang pag-mute.
- **Mode**: pinipili kung paano gagana ang listahan:
  - **Blacklist**: naka-mute ang mga player sa listahan mo, normal na tumutugtog ang iba.
  - **Whitelist**: naka-mute ang lahat maliban sa mga player sa listahan mo.
- **Naririnig ngayon**: nakalista ang lahat ng naririnig mong tumutugtog ngayon. I-click ang pangalan
  para idagdag ito sa listahan mo.
- **Naka-mute** / **Pinapayagan**: ang naka-save mong listahan. I-click ang pangalan para alisin
  ulit ito. Binubura ng **I-unmute lahat** o **Burahin ang allow-list** ang laman nito.

Nananatili ang listahan mo kahit isara mo ang laro, kaya ang player na na-mute mo ay naka-mute pa rin sa susunod na
tumugtog siya malapit sa iyo.

## Auto-Tanggap ng Imbitasyon

Awtomatikong tanggapin ang mga imbitasyon at request. May tatlong pagpipilian ang bawat uri: **Sarado** (ikaw ang sasagot), **Nakalista** (mula lang sa mga player sa listahan) at **Lahat** (mula kahit kanino).

![Auto-Tanggap ng Imbitasyon](media/auto-accept.png)

- **Party**: mga imbitasyon sa party, at mga request na sumali sa party mo.
- **Sosyal**: mga imbitasyon sa co-op emote at sa pagsakay nang magkasama.
- **Hiling na maging lider**: humihiling ang isang miyembro na siya na ang maging lider habang ikaw ang lider.
- May sariling **Party**, **Sosyal** at **Lider** na switch ang bawat player sa listahan, na ginagamit kapag **Nakalista** ang napili para sa uring iyon. Alisin ang isang player gamit ang **✕** sa row niya, o burahin ang buong listahan gamit ang **Burahin lahat**.
- Kapag natanggap na, kusang nagsasara ang invite card ng laro.

### Pagdagdag ng player

![Magdagdag ng Player](media/add-player.png)

- **Mula sa name card**: buksan ang name card ng kahit sinong player (i-click ang pangalan o
  avatar niya) at pindutin ang **Auto-Tanggap** sa hanay ng mga button ng card. Madadagdag siya sa listahan mo at
  magbubukas ang isang maliit na window kung saan pipiliin mo kung ano ang tatanggapin mula sa kanya. **Sarado** ang lahat ng switch sa simula.
- **Gamit ang pangalan o UID**: i-click ang **Magdagdag ng player…**, i-type ang bahagi ng pangalan o ang UID, at pindutin ang **Hanapin**. Puwedeng magkapareho ang mga pangalan, kaya tingnan muna ang UID bago pindutin ang **Idagdag**. Nililimitahan ng laro kung gaano kadalas ka makakapaghanap, kaya maghintay ng ilang segundo sa pagitan.

## Wika at Teksto

Ipakita ang lahat ng wika ng teksto at boses na laman ng game client na ito sa **Mga Setting › Wika** ng laro, hindi
lang ang mga inaalok sa rehiyon mo, at palabasin agad ang teksto ng usapan ng NPC.

![Wika at Teksto](media/language-text.png)

- **I-unlock lahat ng wika ng teksto**: idinadagdag ang bawat wika ng teksto sa listahan ng
  wika ng laro.
- **I-unlock ang dagdag na wika ng boses**: idinadagdag ang mga wika ng boses na nasa
  client mo.
- Magkakabisa ang pagbabago ng wika pagkatapos mong i-restart ang laro. Saka mo piliin ang wika sa sariling setting
  ng laro.
- **Walang text animation** (nasa **Usapan ng NPC**): buo nang lumalabas agad ang bawat linya ng
  NPC sa halip na isa-isang titik. Gumagana mula sa susunod na linya, hindi kailangang mag-restart. **Sarado** sa simula.

## Pagganap

Mas maayos na laban sa mga siksikang dungeon at raid. Itago ang mga skill effect ng ibang player, at hindi gaanong madalas i-redraw ang party list.

![Pagganap](media/performance.png)

**Itago** (kapag **Bukas** ang switch, nakatago ang ganoong uri ng effect):

- **Effect ng ibang player**: itinatago ang mga skill effect na ginamit ng ibang player. Batay ito sa kung sino ang gumamit ng skill, kaya nakikita pa rin ang atake ng boss na tumama sa ibang player. May tatlong row sa ilalim para i-fine-tune:
  - **…ng pets at summon nila**: itago rin ang mga pet, summon at mga projectile na pinapakawalan nila.
  - **…ng heal at buff nila**: itago rin ang mga healing circle at support zone. Iwanang **Sarado** para makita mo pa rin kung saan tatayo.
  - **…ng effect nila sa akin**: itago rin ang heal, shield at iba pang effect na inilagay nila sa iyo.
- **Sarili kong effect**: itinatago ang visuals ng sarili mong mga skill.
- **Effect ng boss at halimaw**: itinatago ang visuals ng sariling skill ng boss at mga halimaw.
- **Babala at mahahalagang marker**: mga babala ng atake ng boss, danger zone at aiming circle.
  ⚠️ Kapag **Bukas** ito, maitatago ang mga babala ng boss at puwedeng hindi na malaro ang raid. Iwanang **Sarado**.

Laging nakikita ang mga marka sa sahig ng raid at dungeon. Wala ring tunog ang mga nakatagong effect.

**Listahan ng party**: ang **Bawasan ang update ng party list** ay nire-redraw ang HP bar at buff icon ng party list nang hanggang **10 / seg** o **5 / seg** lang. Pinakamalaki ang tulong nito sa raid. Puwedeng ma-late ang HP bar nang hanggang 0.1 s (o 0.2 s sa 5 / seg), at lumalabas pa rin ang mga buff icon.

Pinipili ng **Saan** kung gagana ang dalawang feature **Kahit saan** o sa **Dungeon at raid** lang (default). Lahat ay nagsisimulang **Sarado**, kaya buksan ang gusto mo.

## Pagtitipid ng Power

Buksan ang screensaver ng laro habang wala ka. Binababa nito ang frame rate at tinatakpan ang screen.

![Pagtitipid ng Power](media/power-saving.png)

- Sinisimulan agad ng **Pumasok sa power saving**.
- Binubuksan at isinasara ito ng hotkey mo: **End** sa simula, mapapalitan sa **Settings › Hotkeys**.
- Para lumabas, pindutin ang **Exit** button sa screensaver o ang hotkey mo. Natatapos din ito kapag nag-log out ka.

## Mga Ayos sa UI ng Laro

Maliliit na ayos para sa sariling mga screen ng laro. May sariling switch ang bawat isa, at parehong **Sarado** sa simula.

![Mga Ayos sa UI ng Laro](media/game-ui-tweaks.png)

- **Reward ng monthly card › Kusang isara**:
  naibigay na ang daily reward ng monthly card pagka-log in mo. Isinasara nito ang reward popup para sa
  iyo at minamarkahan itong nakita na, kaya hindi na ito bumabalik.
- **Wardrobe › Pagsamahin ang tab ng damit at accessory**:
  ipinapakita ng Wardrobe nang magkatabi ang mga slot ng damit at ng accessories sa iisang tab, kaya hindi
  mo na kailangang magpalit ng tab. Naka-zoom pa rin sa ulo ang mga slot ng accessories gaya ng dati, at
  nasa gitna ng natitirang espasyo ang character mo. Walang pagbabago sa tab ng weapon skin. Magkakabisa ito
  sa susunod na pagbukas mo ng Wardrobe.

![Wardrobe na pinagsama ang mga tab](media/wardrobe-merge.png)

## Dungeon

Mas mabilis na tapusin ang mga dungeon. May sariling switch ang bawat feature, at **Sarado** ang mga ito sa simula.

![Dungeon](media/dungeon.png)

- **Ipakita agad ang Leave button**: agad na nagiging Leave ang button ng result screen, hindi na hinihintay ang
  botohan. Sa Tag sa Starland, nilalaktawan ang resulta ng team at diretso sa sarili mong resulta.
- **Awtomatikong umalis sa dungeon**: umaalis para sa iyo pagkalipas ng oras na itinakda mo sa **Umalis pagkalipas ng**
  (0–10 segundo, 0 = agad). Gumagana lang ito habang bukas ang **Ipakita agad ang Leave button**.
- **Laktawan ang start countdown screen**: itinatago ang full-screen countdown at nagpapakita ng maliit sa HUD mo.
- **Laktawan ang mga cutscene**: hindi na ipe-play ang boss intro, pagkamatay ng boss at mga story cutscene. Nananatili ang victory pose.
- **Ipakita ang cutscene countdown sa HUD**: ipinapakita kung gaano katagal pang pinapanood ng iba ang cutscene na nilaktawan mo.

Hindi binabago ng mga opsyon sa pag-alis ang screen kapag natalo, o ang result screen ng Tower Defend, World Boss at Trial Road.

Kontribusyon ni **EGYN**.

## Mga tala

- Bumubukas lang ang MultiTool habang nasa mundo ka ng laro, at nagsasara ang mga window nito kapag nag-log out ka.
- Ang naririnig mo lang ang naaapektuhan ng pag-mute. Normal pa ring naririnig ng ibang player ang isa't isa.
