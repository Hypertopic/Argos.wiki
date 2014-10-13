- Dans un premier temps, créer un nœud UTT. Ensuite, créer les branches SIT, SM, MTE et SI comme des nœuds fils.

- Sous le nœud SIT, créer quatre nœuds, respectivement TCB, MSI, MPL, TMSE et IR. Sous nœud TCB, créer les nœuds UV pour chaque catégorie, par exemple, créer NF16, LO12, IF14, RE01 sous TCB.


- Développer SIT et escamoter le reste pour n’afficher que l’arbre de SIT.

- Créer deux nouvelles branches ISI et SRT. Créer le nœud fils TCB pour chaque nouvelle branche. Ensuite, créer MT12, SY06, SY16, CS03 et LO11 sous TCB de SRT, créer GL02, NF20, IF07 et NF19 sous TCB de ISI. Ce sont les nouvelles UV que SIT n’enseignait pas.

- Copier l’arbre entier de TCB de SIT, et coller sous TCB de ISI et celui de SRT. Supprimer le nœud TCB redondant pour remonter les UV de SIT au même niveau que les UV créées dans le paragraphe précédent. Ensuit, supprimer les UV qui appartenaient à SIT mais qui ne correspondent plus à la nouvelle branche.

- Sélectionner les sous-arbres MSI et MPL de SIT et les déplacer sous ISI. De même, déplacer les sous-arbres IR et TMSE sous SRT.

- Changer le texte du nœud branche IR en CSR.

- Supprimer l’arbre entier de SIT.

- Vu que RE01 est également une UV TCB de SRT, il suffit de créer une flèche du nœud TCB de SRT à RE01 au lieu de créer RE01 à nouveau sous TCB de SRT.

- A partir de A14, ISI n’enseigne plus RE01, alors supprimer la flèche de TCB de ISI à l’UV RE01.

- Fusionner la filière CMI avec CSP de la branche SM. Renommer la filière fusionnée CeISME et supprimer les UV qui ne correspondent plus.