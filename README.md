# Mythologie
Arbre généalogique de la mythologie grecque. 

La commande suivante donne des bons résultats

neato -Tpdf mythology.dot -o mytho.pdf -Gstart=rand -Gepsilon=.0001 -Gsplines=true -Gsep=0.1

mais si vous avez un meilleur prompt, je prends. 
Intéressant aussi : 
neato -Tpdf mythology.dot -o mytho.pdf -Gstart=rand -Gepsilon=0.00001 -Gsplines=true -Gsep=0.3  -Goverlap="prism50" -Goverlap_scaling=-10 -Gdamping=0.1

ou bien : 
>neato -Tpdf mythology.dot -o mytho.pdf -Gstart=rand -Gepsilon=0.00001 -Gsplines=true -Gsep=0.3 -Goverlap="prism75000" -Goverlap_scaling=8 -Gdamping=-0.5
>
>
>où les groupes sont plus séparés. 
