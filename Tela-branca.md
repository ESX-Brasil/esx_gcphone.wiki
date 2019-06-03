### Problema 1
***
O problema aconteceu é que gcphone estava na pasta ESX com esx_addons_gcphone. 
Mudei gcphone para pasta de recursos principais e tudo funciona bem.

### Problema 2
***
Você precisa iniciar gcphone e o esx_addons_gcphone antes de todos os trabalhos addons: 
**gcphone** => em "**server-data/resources/**" **esx_addons_gcphone** => em "**server-data/resources/[ESX]**"
```
start esx_addons_gcphone
start gcphone

###### Trabalhos ######
start esx_service
start esx_mecanojob
start esx_lscustom
start esx_truckerjob
...
```