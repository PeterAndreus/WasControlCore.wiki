### Zlozenie skriptu
V git repozitari sa nachadza celkovo 5 suborov.<br/>
Pre samotny beh skriptu je ale dolezity len wasDeployCore.sh, ostatne maju doplnkovy vyznam:

**wasDeployCore.sh** - hlavny spustatelny script<br/>
**guiConfig** - doplnkovy script, v ktorom je implementovane GUI a jeho ovladanie<br/>
**global.config** - hlavny konfiguracny subor, obsahuje dolezite premenne pre beh skriptu, avsak pri deploymente bez GUI je sekundarny, hlavnymi sa stavaju konfiguracne subory pre deployment<br/>
**metis.config** - ukazkovy konfiguracny subor pre deployment EAR<br/>
**metisWar.config** - ukazkovy konfiguracny subor pre deployment WAR<br/>

### Vysvetlenie jednotlivych konfiguracii:

#### global.config

**GLOBAL_VERSION** -verzia aplikacii<br/>
**GLOBAL_WAS_HOST** -URL na server s WAS<br/>
**GLOBAL_WAS_HOST_USER** -uzivatel na server s WAS<br/>
**GLOBAL_WAS_PROFILE** -nazov profilu na WAS<br/>
**GLOBAL_WAS_CELL** -nazov cell na WAS<br/>
**GLOBAL_WAS_NODE** -nazov node na WAS<br/>
**GLOBAL_WAS_SERVER** -nazov server na WAS<br/>
**GLOBAL_WAS_USER** -uzivatel na WAS<br/>
**GLOBAL_WAS_PASS** -heslo uzivatela na WAS<br/>
**GLOBAL_WAS_CLUSTER** -nastavenie clusteru, pokial sa vyplni automaticky script berie cluster<br/>
**GLOBAL_WAS_REMOTE_TMP_DIR** -temporarne miesto na posielanie EAR<br/>
**GLOBAL_WAS_SERVER_DIR** -cesta k WAS na serveri<br/>
**GLOBAL_WAS_BIN_DIR** -cesta k admin scriptom na WAS<br/>
**GLOBAL_PORTAL_HOST** -URL na server s Portalom<br/>
**GLOBAL_PORTAL_HOST_USER** -uzivatel na server s Portalom<br/> 
**GLOBAL_PORTAL_USER** -uzivatel na Portali<br/>
**GLOBAL_PORTAL_PASS** -heslo uzivatela na Portali<br/>
**GLOBAL_PORTAL_SERVER_DIR** -cesta k Portalu na serveri<br/>
**GLOBAL_PORTAL_CELL** -nazov cell na Portali<br/>
**SHARED_JAR_FOLDER** -cesta k ulozenym zdielanym .jar knizniciam<br/>
**PATH_TO_EJB_FILES** -cesta k ulozenym ejb suborom pre porovnavac<br/>
**LOCAL_EJB_URL** -retazec na porvnanie pri kontrole EJB<br/>
**REMOTE_EJB_URL_PORTAL** -retazec pre nahradenie pri Portal EJB<br/>
**REMOTE_EJB_URL_WAS** -retazec pre nahradenie pri WAS EJB<br/>

#### metis.config

Vacsina nastaveni kopiruje globalnu konfiguraciu, nachadza sa tu pre pripadnu potrebu deploymentu na inu konfiguraciu.

**APP_EAR** -nazov EAR aplikacie<br/>
**APP_PATH** -cesta na priecinok kde sa nachadza EAR<br/>
**APP_NAME** -nazov aplikacie<br/>
**APP_SERVICE_NAME_1** -nazov aplikacie zabalene v EAR -> potrebne pre deployment<br/>
**APP_SERVICE_MODULE_1** -JAR aplikacie zabalene v EAR -> potrebne pre deployment<br/>
**MODULES_TO_SERVER_NAMES** -pole s nazvami aplikacii<br/>
**MODULES_TO_SERVER_VALUES** -pole s JAR aplikacii<br/>

<span style="color:red">Pri tvorbe konfiguracii je dolezite vytvorit premenne s nazvami a samostatnymi aplikaciami, ktore MUSIA byt zahrnute v dvoch poliach na konci. Tieto polia sa nasledne pri deploymente parsuju a na ich zaklade sa nasadzuju jednotlive podaplikacie</span>

#### metisWar.config

**APP_PATH** -cesta na priecinok kde sa nachadza EAR<br/>
**APP_NAME** -nazov aplikacie<br/>
**XMLACESSS_PATH** -cesta na priecinok s .xmlaccess subormi<br/>
**WPS_ADMIN_URL** -URL na config portalu<br/>