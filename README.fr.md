# ☀️ Sunshine Logger · Compteur de soleil

[Read in English](README.md)

**Quand le soleil atteint-il vraiment ce coin de la pièce ?**

Un projet du **TRM Open Hardware Studio**, par [The Rebel Marketer](https://therebelmarketer.jlkreiss.com). Nous publions les plans, les tests et leurs limites pour que d’autres puissent les vérifier et les améliorer.

> **L’objet imaginé :** pose-le là où tu voudrais mettre une plante ou prendre ton café. Son carnet te montre les créneaux où le soleil atteint cet endroit, pas simplement si le ciel est clair. Par exemple : **10 h 20 → 11 h 45 · 1 h 25** (illustration, pas un relevé).

**Aujourd’hui : banc v0.4, non prototypé.** Le programme enregistre les deux voies brutes en CSV via USB. L’écran, le carnet hebdomadaire et la détection automatique ne sont pas encore implémentés. Sept tests logiciels sur bus simulés ont réussi. Aucun essai derrière une fenêtre réelle.

## Explorer le banc

- [Câblage et acquisition](BENCH.md) : deux capteurs VEML7700, un Pico et un petit disque d’ombre.
- [Programme MicroPython](main.py) et [tests](test_main.py) : deux voies brutes, sans caméra ni cloud.
- [Fiche d’essai pour un atelier](WINDOW-TEST.md) : lumière diffuse, rayon observé et reflet. Si les signaux se ressemblent, pas de verdict inventé.


## Licences

- Plan optique et câblage : [CERN-OHL-S-2.0](LICENSE-CERN-OHL-S-2.0.txt).
- Documentation et fiche d’essai : [CC BY-SA 4.0](LICENSE-CC-BY-SA-4.0.txt).
- Programme et tests : [MIT](LICENSE-MIT.txt).

[Découvrir The Rebel Marketer](https://therebelmarketer.jlkreiss.com) · [Autre projet du Studio : Boussole à vibrations](https://github.com/jlkreiss/vibration-compass)
