# Conception de circuits intégrés (VLSI) / Integrated circuit design (VLSI)

🇫🇷 [Français](#-français) · 🇬🇧 [English](#-english)

> Laboratoires académiques, cours ELE8304 (Circuits intégrés à très grande échelle), Polytechnique Montréal (automne 2026)
> Réalisés en binôme avec Angelo Ouedraogo

---

## 🇫🇷 Français

### Laboratoire 1 : conception de cellules standards (Cadence Virtuoso)
📄 [Rapport du laboratoire (PDF)](lab1-cellules-standards/Rapport_Lab1_8304_Groupe1.pdf)

Conception de trois cellules en technologie **GPDK 45 nm** (VDD = 1 V) : un inverseur, une porte NOR à trois entrées et un démultiplexeur 1 vers 2 construit à partir des deux premières.

**Flot suivi pour chaque cellule**
1. Schéma et symbole dans Virtuoso
2. Simulations transitoire, statique et paramétrique avec Spectre (ADE Explorer)
3. Dessin des masques à partir du modèle de cellule standard
4. Vérifications DRC et LVS avec Cadence PVS
5. Extraction des parasites avec Quantus QRC, puis simulation post-dessin et comparaison avec le schéma

**Résultats**
- **Inverseur** : largeur du pMOS fixée à 140 nm par simulation paramétrique (balayage de 120 à 300 nm), pour un seuil de basculement proche de VDD/2
- **NOR à trois entrées** : table de vérité vérifiée en simulation sur les 8 combinaisons d'entrée
- **DEMUX 1 vers 2** : obtenu par le théorème de De Morgan avec deux inverseurs et deux NOR, dessin compact de quatre cellules aboutées sur une seule rangée
- **Vérifications** : DRC sans violation (562 règles) et LVS conforme pour les trois cellules. Les parasites extraits ajoutent un délai de l'ordre de 25 ns au maximum sur le DEMUX avec une charge de 1 pF (lecture graphique)

### Laboratoire 2 : placement-routage d'un cœur RISC-V (Cadence Innovus)
Flot physique d'un cœur de processeur RISC-V : floorplan, placement, arbre d'horloge, routage, puis analyse du timing. Le rapport sera ajouté prochainement.

### Contenu du dépôt
```
lab1-cellules-standards/   Rapport du Labo 1 (PDF)
lab2-riscv-innovus/        Rapport du Labo 2 (à venir)
```
Seuls les rapports sont publiés. Les fichiers de la technologie (PDK) sont sous licence et ne peuvent pas être partagés.

---

## 🇬🇧 English

> Academic labs, ELE8304 course (Very Large Scale Integrated Circuits), Polytechnique Montréal (Fall 2026). Done in pair with Angelo Ouedraogo

### Lab 1: standard cell design (Cadence Virtuoso)
📄 [Lab report (PDF, in French)](lab1-cellules-standards/Rapport_Lab1_8304_Groupe1.pdf)

Design of three cells in **GPDK 45 nm** technology (VDD = 1 V): an inverter, a 3-input NOR gate and a 1-to-2 demultiplexer built from the first two.

**Flow for each cell**
1. Schematic and symbol in Virtuoso
2. Transient, DC and parametric simulations with Spectre (ADE Explorer)
3. Layout from the standard cell template
4. DRC and LVS checks with Cadence PVS
5. Parasitic extraction with Quantus QRC, then post-layout simulation compared with the schematic

**Results**
- **Inverter**: pMOS width set to 140 nm by a parametric sweep (120 to 300 nm), for a switching threshold close to VDD/2
- **3-input NOR**: truth table checked in simulation over all 8 input combinations
- **1-to-2 DEMUX**: derived with De Morgan's theorem from two inverters and two NOR gates, compact layout of four abutted cells in a single row
- **Verification**: clean DRC (562 rules) and matching LVS for all three cells. Extracted parasitics add at most about 25 ns of delay on the DEMUX with a 1 pF load (read from the plots)

### Lab 2: place-and-route of a RISC-V core (Cadence Innovus)
Physical design flow of a RISC-V processor core: floorplan, placement, clock tree, routing and timing analysis. The report will be added soon.

Only reports are published. The technology files (PDK) are licensed and cannot be shared.
