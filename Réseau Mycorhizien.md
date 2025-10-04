La plus part des plantes = *antotrophes* = synthétisent le carbone elle même par photosynthèse avec la chlorophylles qu'elles ont à disposition.

**mais** certaines n'en sont pas capables celles ci sont généralement en *symbiose* avec 1 ou plusieur champi (=`Myco-hétérotrophe`)  eux mêmes en symbiose avec des plantes autotrophes.
>[!note]
>cette connexion ([[Mycorhize]]) permet l'échange de sucre et de carbonne 

___ 

> [!abstract] l'intro de cette étude donne une bonne idée de ce qu'on sait ssur les ces réseaux
[Common mycorrhizal networks enhance defense responses against pathogens in neighboring plants - Li - 2025 - iMetaOmics - Wiley Online Library](https://onlinelibrary.wiley.com/doi/10.1002/imo2.46) 


# Signalement inter plantes 
[Underground signals carried through common mycelial networks warn neighbouring plants of aphid attack - PubMed](https://pubmed.ncbi.nlm.nih.gov/23656527/) 



>[!abstract] cette étude est une genre de méta analyse c'est pratique
>[Sci-Hub : Interplant signalling through hyphal networks doi : 10.1111/nph.13115\]](https://sci-hub.red/10.1111/nph.13115)

dans cette étude on montre rappel un procédé classique 
quand des pucerons attaquent une plante elle dégage du salicylate de methyle  et de l'acide jasminique qui les repoussent, bah quand on la relie avec un CMN à une autre plante, elle en produit aussi !! 


![[Pasted image 20250925184757.png]]

et ils ont aussi refait ça avec des tomates infectées par des chenilles et par des champignons.

> [!question] mais comment la communication se fait elle ??

ya 3 pistes : 
1. transport de molécules dans un liquide sur les parroies des hyphes par capilarité
2. signaux électriques 
3. transport de molécules "de signal" *via cytoplasmic streaming* dans les hyphes

> [!question] wtf des signaux électrique ?
> oui quand une plante est attaquée (dégats physique ou insectes qui mangent la plante) elle peut produire du Ca2+ qui peut propager un signal électrique par dépolarisation de la membrane, le déplacement des ions entre cellules assure le déplacement des charges ions

une autre **spéculation** qui a été faite, c'est que les champi redirigent la force des signaux vers les plantes les plus importantes pour lui, ou qui ne sont pas importantes pour d'ddautres champignons en compétitions avec lui.
-> c'est vrm que des spéculations, et pour tester cette hypothèse il faudrait quantifier le signal 

de même, c'est vrm compliqué de savoir si c'est """rentable""" pr un champi de propager un signal d'une plante à une autre si les deux plantes sont différentes, vu qu'elles ne réagiront ptet pas aux même stimuli.





___ 
[A travelling-wave strategy for plant–fungal trade \| Nature](https://www.nature.com/articles/s41586-025-08614-x)

## Abstract 
les réseau myco doivent trouver l'équilibre entre le fait que la construction de réseau est couteuse mais qu'ils ont besoin de nutriments et donc de s'étendre le plus loins et sur la plus grande surface possible
Pour mesurer la construction d'un réseau, ils ont fait un robot (un système automatisé de prise de timelaps) Ils ont trouvé que les champi se développent par vague/battement(*pulse*) ce qui permet d'accomplir cet équilibre, et de trouver des raccourcis, et écarter les [[Hyphes]]

## Main
la topologie précise du cytoplasme et de son flow n'a jamais été mesuré quantitativement à travers le temsp et l'espace, *ors, le context du temps de déplacement des resources est fondamental dans la construction des réseaux des champignon arbusculaires*

Donc leur robot mesure d'une part le flux cytoplasmique (zoom x100) et d'autre part le comportement macroscopique (le graph formé)

## travelling wave with self regulation

bon déjà ils ont regardé si la topologie était consistante et reproductible
et 
heu
bah 
oui... et non, la topologie **éxacte** variait, mais la *radially averaged spatial densities of growing tips and hyphal filaments* était déjà plus consistante, et ya des pattern simple qui se reproduisent à chaque fois, en particulier une "crête" de pointes dans la zone frontale suivie d'une zone + dense, cette zone + dense atteint une limite : *la valeur de saturation* 


au final, on remarque que les champignon *AM* éxplorent l'espace selon un pattern *morpho-genetique* : 
>`Together, these data suggest that AM fungi explore space following a morphogenetic pattern that is best described as a travelling wave` 
>donc si je comprend bien, enfaite c'est là qu'il comprennent quq ele pattern formé est modelisable à un truc grossissant par vague successives (concentriques ?) 

à partir de ça : 
1. les bouts des hyphes avancent avec la vague
2. les hyphes grossissent avec la vague

la vitesse $c$ de la vague est donnée par la vitesse des "bouts (*tips*)" les plus rapides à l'avant de la progression
![[Pasted image 20250928163617.png]]

##  Regulated waves align trade interests

Ils ont émis l'hypothèse selon la-quelle les vagues pourraient permettre d'équilibrer entre la quantité de nutriment demandés par le champi à la racine, et la quantité apportée par le champi à la racine.

Pour tester cette hypothèse ils ont regardé le phosphore qui était apporté par le champi à la racine
Ils prouvent ainsi en incorporant le phosphore dans leurs modèles, qu'un gradient de phosphore se forme autour du mycéllium (là où il est absorbé)

> The model suggests that, at a given saturation density, the more that the fungal colony invests in spatial exploration (that is, higher wave speed), the more phosphorus that it can absorb from its environment.

ainsi, ce mécanisme d'onde voyageuse, qui force le champi en permanente croissance permet d'éviter une sur-éxploitation d'une zone où le phosphore est déjà de + en + rare.

## Topology and morphology changes over time

le réseau est composé de partie : 
+ absorbante (30% du réseau)
+ éxploratrice
+ et d'axes de transport

et bon ils ont fait pleins de mesures en particuliers en calculant pour chaque noeud du réseau la [Centralité intermédiaire — Wikipédia](https://fr.wikipedia.org/wiki/Centralit%C3%A9_interm%C3%A9diaire) qui quantifie la quantité de + courts chemins passant par cedit noeud. On remarque, sans surprise, qu'elle augmente au fur et à muesure des éxplorations.

Ils utilisent aussi l'efficacité géométrique $E$ qui compare la distance $d^{sp}$ : la distance la plus courte entre 2 noeuds (euclidienne) et $d^E$ la plus courte distance dans le réseau.
on arrive alors à $E_g$ l'efficacité **globale** entre 2 noeuds arbitraires, et $E_r$ l’efficacité **racinaire** entre un noeud arbitraire et la racine. 
Améliorer $E_g$ veut dire améliorer le réseau globalement, et le préparer à la rencontre de nouveaux hôtes, et améliorer $E_r$ veut dire améliorer la relation pré éxistante

cependant, juste chercher à optimiser les $E$ n'est ptet pas la meilleur stratégie, car cela ne prends pas en compte le coût d'association, ils ont alors modélisé le coût $C$ en carbonne de création du réseau, et ont normalisé les efficacitées et $C$ avec 2 réseaux de **référence** : 
+ le minimum spanning tree (MST) qui est la limite basse pour $C$ mais avec une éfficacité faible
+ et la triangulation de Delaunay (DT). avec une haute efficacité géométrique mais coùt élevé
en normalisant on obtiens $\hat{E_g}$ ,$\hat{E_r}$ et $\hat{C}$ 
> les valeurs proches de 1 rapprochent le graphe d'une DT et proche de 0 rapprochent le graphe d'un MST

### résultats : 
+ $\hat{C}$ reste proche de 0 (trop cool) de manière constante
+ $\hat{E_r}$ proche de 0.5 de manière constante aussi
+ $\hat{E_g}$ tends progressivement vers 0.5 

Ces résultats **montrent une répartition proche des répartitions types transports en communs** 

## Modulation of bidirectional flows

heeuuu les transports bidirectionels sont fait par des microtubules 
[Découverte - La vésicule - YouTube](https://www.youtube.com/watch?v=bIqOwTxZWto

avec de la kinésine dans un sens, et la dynéine dans l'autre

___
prochaine étape : 
[ESPCI Paris : Sous terre, les champignons organisent le transport du carbone à grande échelle](https://www.espci.psl.eu/fr/actualites/2025/sous-terre-les-champignons-organisent-le-transport)

