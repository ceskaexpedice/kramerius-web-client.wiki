`?` jako zástupný znak libovolného právě jednoho znaku, např. `P?n prstenů` https://www.digitalniknihovna.cz/mzk/search?q=P%3Fn%20prsten%C5%AF

`*` jako zástupný znak libovolného počtu libovolných znaků, např. `H*y Potter` https://www.digitalniknihovna.cz/mzk/search?q=H*y%20Potter

`AND` - logický operátor pro oba výrazy `Harry AND komnata` https://www.digitalniknihovna.cz/mzk/search?q=Harry%20AND%20komnata

`OR` - logický operátor pro alespoň jeden výraz `Harry OR komnata` https://www.digitalniknihovna.cz/mzk/search?q=Harry%20OR%20komnata

`NOT` - vyloučení výrazu `Harry NOT komnata` https://www.digitalniknihovna.cz/mzk/search?q=Harry%20NOT%20komnata

`""` - přesná shoda `"Harry Potter a"` https://www.digitalniknihovna.cz/mzk/search?q=%22Harry%20Potter%20a%22

`~n` - proximitní hledání - výrazy jsou od sebe vzdáleny maximálně n pozic `"Harry pohár"~2` https://www.digitalniknihovna.cz/mzk/search?q=%22Harry%20poh%C3%A1r%22~2 VS `"Harry pohár"~3` https://www.digitalniknihovna.cz/mzk/search?q=%22Harry%20poh%C3%A1r%22~3