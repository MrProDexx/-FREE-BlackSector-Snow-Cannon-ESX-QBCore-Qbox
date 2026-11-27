BLACKSECTOR SNOWCANNON v2.9.2 — MAGYAR / ENGLISH

TELEPÍTÉS
Közös függőségek: OneSync és ox_lib; továbbá a választott framework, inventory és target.
A config/config.lua elején:
  Config.Framework = 'auto' -- auto / esx / qbcore / qbox (qbx)
  Config.Inventory = 'auto' -- auto / ox_inventory / qb-inventory
  Config.Target = 'auto' -- auto / ox_target / qb-target
  Config.Notify = 'auto' -- auto / esx / qbcore / qbox / ox_lib / custom
  Config.Locale = 'en' -- en / hu
Ajánlott párosítások: ESX + ox_inventory + ox_target; QBCore + qb-inventory + qb-target; Qbox + ox_inventory + ox_target.
QBCore + ox_inventory csak külön, működő QBCore inventory bridge esetén. ESX/Qbox esetén qb-inventory nem támogatott. A qb-target az egész gépre ad interakciós menüt, nem a külön gombokra. Auto framework sorrend: qbox, esx, qbcore; QBCore inventory sorrend: qb-inventory, ox_inventory; target sorrend: ox_target, qb-target. Egyszerre egy framework/inventory használata javasolt. A kiválasztott resource-okat indítsd a hóágyú előtt; beállításváltás után indítsd újra a hóágyút.

A v2.9.2 beépített kompatibilitási kódot használ, külön bridge mappa nélkül. A magyar fordítás a locales/hu.lua, az angol a locales/en.lua fájlban található. A locales/init.lua tölti be a kiválasztott nyelvet, angol tartalékfordítással.
Meglévő telepítés: stop blacksector_snowcannon, régi resource-fájlok cseréje, start blacksector_snowcannon. A crash mappát ne töröld. A meglévő inventory itemet és ikonját hagyd meg. ESX tulajdonosi azonosítók változatlanok; QB/Qbox CitizenID-t használ. Frameworkváltás esetén a meglévő KVP mentéshez külön tulajdonosi migráció szükséges; előtte készíts mentést, ne töröld automatikusan.

ox_inventory/data/items.lua:
['bs_snowcannon'] = {
    label = 'Snow Cannon', weight = 5000, stack = false, close = true, consume = 0,
    client = { export = 'blacksector_snowcannon.useSnowCannon' }
},
A consume = 0 kötelező. Qbox alatt is az ox_inventory itemdefiníciót használd.

QBCore + qb-inventory: qb-core/shared/items.lua:
['bs_snowcannon'] = {
    name = 'bs_snowcannon', label = 'Snow Cannon', weight = 5000, type = 'item',
    image = 'bs_snowcannon.png', unique = true, useable = true, shouldClose = true,
    description = 'Portable snow cannon'
},
A resource maga regisztrálja a használható itemet. Ne regisztrálj hozzá másik használati handlert. Az item sikeres lerakáskor kerül levonásra, nem használatkor. A súly módosítható. Az inventory ikon külön telepíthető a saját inventory images mappájába (a ZIP nem tartalmazza).
server.cfg: ensure blacksector_snowcannon (a választott függőségek után).

BEÁLLÍTÁSOK
config/config.lua: framework, inventory, target, notify, nyelv és vizuális beállítások. A pára helyi, nem változtat globális időjárást. A 19/10 emitteres FPS-optimalizálás és 2–3 mp-es talajhó változatlan.
locales/hu.lua / locales/en.lua: értesítések, target, NUI és konzolüzenetek. A kulcsokat és %s helyőrzőket tartsd meg. locales/init.lua: nyelvválasztó, nem szükséges módosítani.
config/notify.lua: BSNotify(message, kind); kind: success / error / info. Auto a framework notifyját választja, hiányzó/hibás notify esetén ox_lib fallback. Saját notify: Config.Notify = 'custom', majd módosítsd a BSCustomNotify függvényt.
Nincs tesztmód, vizesedés vagy valódi játékos-részecske collision. Élő FiveM teszt és Cfx feldolgozás nem történt.

CFX.RE ASSET ESCROW
A ZIP forráskódos, a titkosítást a Cfx Portal (https://portal.cfx.re/) végzi. A client/ és server/ Lua kód nincs az escrow_ignore listában. A config/ két Lua fájlja, locales/*.lua és ez a dokumentum kivétel. A támogatott modellek is védelem alá eshetnek; NUI és nem támogatott formátumok nem kapnak Lua-szintű titkosítást.
https://docs.fivem.net/docs/server-manual/asset-escrow/

PUBLIKUS EXPORTOK
Kliens (ox_inventory item használata):
exports['blacksector_snowcannon']:useSnowCannon(data, slot)
Az ox_inventory hívja a megfelelő itemadatokkal; a lerakás szerveroldali ellenőrzéseit nem lehet vele megkerülni.
Szerver (csak olvasás):
local machine = exports['blacksector_snowcannon']:GetSnowCannon(id)
-- nil, ha nem létezik; egyébként {id,x,y,z,h,bucket,running}
local list = exports['blacksector_snowcannon']:GetSnowCannons(bucket)
-- bucket opcionális; nélküle minden gép, egyébként csak a megadott routing bucket gépei.
A visszakapott táblák másolatok, módosításuk nem módosítja a hóágyút.

PUBLIKUS SZERVER EVENT (figyelés, nem hálózati esemény)
AddEventHandler('blacksector_snowcannon:stateChanged', function(action, machine, playerId)
    -- action: place / start / stop / emergency / pickup
    -- machine: {id,x,y,z,h,bucket,running}
    -- playerId: a műveletet végző játékos szerverazonosítója
    -- pickup: az eltávolított gép utolsó állapota
end)
Sikeres műveleteknél fut le; resource indulásakor a már mentett gépek betöltése nem váltja ki. Nem kell TriggerServerEvent-tel hívni; a gépek állapotát csak a meglévő ellenőrzött műveletek változtatják.

BELSŐ HÁLÓZATI EVENTEK ÉS OX_LIB CALLBACKOK (nem publikus vezérlő API)
blacksector_snowcannon:changed — szerver -> kliens; állapotlista frissítésének jelzése, nincs paraméter.
blacksector_snowcannon:cancel — kliens -> szerver; token, a saját lerakási munkamenet megszakítása.
blacksector_snowcannon:begin — callback(slot), lerakási munkamenet.
blacksector_snowcannon:place — callback(token, {x,y,z,h}), szerveroldali ellenőrzött telepítés.
blacksector_snowcannon:action — callback(id, action), ellenőrzött indítás/leállítás/felvétel.
blacksector_snowcannon:snapshot — callback(), a játékos számára látható gépek listája.
blacksector_snowcannon:useItem — szerver -> kliens; qb-inventory belső használati jelzés (slot).
A begin/place/action válasz: {ok,message,extra}; a begin sikeres extra mezője a munkamenet tokenje. A snapshot belső, távolság- és bucket-szűrt lista. A belső interfészeket más resource ne használja közvetlenül.

============================================================
BLACKSECTOR SNOWCANNON v2.9.2 — ENGLISH DOCUMENTATION

INSTALLATION
Required on all setups: OneSync and ox_lib, plus the selected framework, inventory and target.
At the top of config/config.lua:
  Config.Framework = 'auto' -- auto / esx / qbcore / qbox (qbx)
  Config.Inventory = 'auto' -- auto / ox_inventory / qb-inventory
  Config.Target = 'auto' -- auto / ox_target / qb-target
  Config.Notify = 'auto' -- auto / esx / qbcore / qbox / ox_lib / custom
  Config.Locale = 'en' -- en / hu
Recommended setups: ESX + ox_inventory + ox_target; QBCore + qb-inventory + qb-target; Qbox + ox_inventory + ox_target.
QBCore + ox_inventory requires an independently working QBCore inventory bridge. qb-inventory is not supported on ESX/Qbox. qb-target displays entity-wide options rather than individual button offsets. Auto priority: qbox, esx, qbcore; QBCore inventory: qb-inventory before ox_inventory; target: ox_target before qb-target. Use one framework and inventory at a time. Start selected dependencies first and restart this resource after configuration changes.
v2.9.2 uses integrated compatibility code with no separate bridge folder. Hungarian translations are in locales/hu.lua and English translations are in locales/en.lua. locales/init.lua selects the configured language, with English fallback.
Existing installation: stop blacksector_snowcannon, replace the old resource files, then start blacksector_snowcannon. Do not delete the crash folder. Keep your existing inventory item and icon. Existing ESX owner IDs are preserved; QBCore/Qbox use CitizenID. Migrating between frameworks requires separately migrating saved KVP owner IDs; back up the data first.

ox_inventory/data/items.lua (also for Qbox):
['bs_snowcannon'] = {
    label = 'Snow Cannon', weight = 5000, stack = false, close = true, consume = 0,
    client = { export = 'blacksector_snowcannon.useSnowCannon' }
},
consume = 0 is required.

QBCore + qb-inventory: qb-core/shared/items.lua:
['bs_snowcannon'] = {
    name = 'bs_snowcannon', label = 'Snow Cannon', weight = 5000, type = 'item',
    image = 'bs_snowcannon.png', unique = true, useable = true, shouldClose = true,
    description = 'Portable snow cannon'
},
The resource registers the usable item itself. Do not register another handler. The server removes the item only after successful placement. Weight can be changed. Install your own inventory icon separately (not included in this ZIP).
server.cfg: ensure blacksector_snowcannon (after selected dependencies).

CONFIGURATION
config/config.lua: framework, inventory, target, notify, language and visual settings. Local mist does not change global weather. The 19/10 emitter optimization and 2–3 second ground snow are unchanged.
locales/en.lua / locales/hu.lua: notifications, target labels, NUI and console messages. Keep translation keys and %s placeholders intact. locales/init.lua: locale selector; no edits required.
config/notify.lua: BSNotify(message, kind); kind: success / error / info. Auto selects the framework notification backend, with ox_lib fallback if unavailable. For a custom notification system set Config.Notify = 'custom' and edit BSCustomNotify.
No test modes, wetness effects or actual player-particle collisions. Live FiveM and Cfx processing have not been tested.

CFX.RE ASSET ESCROW
This ZIP contains source code. Cfx Portal (https://portal.cfx.re/) performs encryption on upload. Lua files in client/ and server/ are not excluded from protection. The two config Lua files, locales/*.lua and this document are excluded. Supported models may also be protected; NUI and unsupported asset formats do not receive Lua-level encryption.
https://docs.fivem.net/docs/server-manual/asset-escrow/

PUBLIC EXPORTS
Client (ox_inventory only):
exports['blacksector_snowcannon']:useSnowCannon(data, slot)
Called by ox_inventory using the item data; server validation cannot be bypassed. For qb-inventory the resource registers the usable item automatically.
Server (read-only):
local machine = exports['blacksector_snowcannon']:GetSnowCannon(id)
-- nil if not found; otherwise {id,x,y,z,h,bucket,running}
local list = exports['blacksector_snowcannon']:GetSnowCannons(bucket)
-- bucket is optional; omit to return all machines.
Returned tables are copies; editing them does not change machine state.

PUBLIC SERVER EVENT (local monitoring, not a network event)
AddEventHandler('blacksector_snowcannon:stateChanged', function(action, machine, playerId)
    -- action: place / start / stop / emergency / pickup
    -- machine: {id,x,y,z,h,bucket,running}
    -- playerId: server ID of the player performing the action
    -- pickup: last state of the removed machine
end)
Fires after successful operations, not when saved machines are loaded on startup. Do not call with TriggerServerEvent. State changes are only possible through validated operations.

INTERNAL NETWORK EVENTS AND OX_LIB CALLBACKS (not a public control API)
blacksector_snowcannon:changed — server -> client; refresh signal, no arguments.
blacksector_snowcannon:cancel — client -> server; token, cancels own placement session.
blacksector_snowcannon:useItem — server -> client; slot, internal qb-inventory usable item signal.
blacksector_snowcannon:begin — callback(slot), placement session.
blacksector_snowcannon:place — callback(token, {x,y,z,h}), validated placement.
blacksector_snowcannon:action — callback(id, action), validated start/stop/pickup.
blacksector_snowcannon:snapshot — callback(), visible machines list.
The begin/place/action responses are {ok,message,extra}; successful begin returns the session token in extra. Snapshot is filtered by distance and routing bucket. Other resources should use the public exports and local event instead of internal interfaces.

API REFERENCES
https://docs.qbox.re/migrating/converting-resources
https://docs.qbcore.org/qbcore-documentation/qbcore-resources/qb-inventory
https://docs.qbcore.org/qbcore-documentation/qbcore-resources/qb-target
