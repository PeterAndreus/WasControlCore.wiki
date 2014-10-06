GUI pouziva jednoduche vypisy a vstupy od uzivatela. Pokial to skript nepozaduje, je nastavene priamy vyber moznosti, bez potvrdzovania, napr pri vybere jednotky (odoslanie zdielanych kniznic) tento vyber nieje nutne potvrdit

### Spustenie skriptu s GUI
Pre pracu s GUI je nutne mat okrem hlavneho skriptu aj skript guiConfig a konfiguracny subor global.config!<br/>
Skript s GUI sa spusti prikazom `./wasDeployCore.sh -g`.</br>

GUI vypada nasledovne: <br/>
>   Vyberte moznost: 
> 
>   1) Premazanie a odoslanie JAR suborov<br/>
>   2) Kontrola EJB nastaveni<br/>
>   3) Deployment EAR podla konfiguracie<br/>
>   4) Deployment WAR podla konfiguracie<br/>
>   
>   0) Exit<br/>
>  
>  Zadajte volbu: 

GUI je teda intuitivne a netreba popisovat jednotlive moznosti