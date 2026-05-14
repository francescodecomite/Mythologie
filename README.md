# Mythologie
Arbre généalogique de la mythomogie grecque. 

La commande suivante donne des bons résultats

neato -Tpdf mythology.dot -o mytho.pdf -Gstart=rand -Gepsilon=.0001 -Gsplines=true -Gsep=0.1

mais si vous avez un meilleur prompt, je prends. 
Interressant aussi : 
neato -Tpdf mythology.dot -o mytho.pdf -Gstart=rand -Gepsilon=0.00001 -Gsplines=true -Gsep=0.3  -Goverlap="prism50" -Goverlap_scaling=-10 -Gdamping=0.1
