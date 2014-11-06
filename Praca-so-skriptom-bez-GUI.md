 
          -d,  --deploy <config_file> 
                 deploy EAR aplikacie na zaklade konfiguracie

          -w,  --deploy-war <config_file> 
                 deploy WAR aplikacie na zaklade konfiguracie

          -v<deployment options>
                 zapnutia validacie pred deploymentom 
 
                 PRIKLAD: wasDeployCore.sh -vd metis.app

          -v,  --validate <validate options>
                 validacia jednotlivych konfiguracii  
                 POUZITIE:                  
                   ear <config_file> - kontrola Ear konfiguracie 
                   war <config_file> - kontrola War konfiguracie 
                   jar <config_file> - kontrola Jar konfiguracie 
 
          -j, --jar-files  <config_file> 
                 nahradenie .jar zdielanych kniznic na zaklade konfiguracie

          -g,  --gui  
                 zapnutie GUI 

          -h,  --help 
                 zobrazit Help


### Priklady:
Deployment aplikacie s konfiguracnym suborom metis.conf
`./wasDeployCore.sh -d metis.config`<br/>
Deployment aplikacie s konfiguracion a jej kontrolou
`./wasDeployCore.sh -vd metis.config` alebo `./wasDeployCore.sh -dv metis.config`
Samotna kontrola konfiguracnych suborov bez deploymentu
`./wasDeployCore.sh -v ear metis.app` alebo `./wasDeployCore.sh -v war metis.portal`

Samotne prikazy sa daju kombinovat, treba dodrzovat odelenie prepinacov, napr `./wasDeployCore.sh -j -wv metisWar.config` -premazanie zdielanych kniznic a zaroven deploy War-ka podla konfiguracneho suboru