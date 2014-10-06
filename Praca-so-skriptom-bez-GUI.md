 
          -d,  --deploy <config_file> 
                 deploy EAR aplikacie na zaklade konfiguracie

          -w,  --deploy-war <config_file> 
                 deploy WAR aplikacie na zaklade konfiguracie

          -v,  --validate  
                 zapnutia validacie pred deploymentom 
 
          -j, --jar-files  
                 nahradenie .jar zdielanych kniznic

          -g,  --gui  
                 zapnutie GUI 

          -h,  --help 
                 zobrazit Help


### Priklady:
Deployment aplikacie s konfiguracnym suborom metis.conf
`./wasDeployCore.sh -d metis.config`<br/>
Deployment aplikacie s konfiguracion a jej kontrolou
`./wasDeployCore.sh -vd metis.config` alebo `./wasDeployCore.sh -v -d metis.config` alebo `./wasDeployCore.sh -dv metis.config`

Samotne prikazy sa daju kombinovat, treba dodrzovat odelenie prepinacov, napr `./wasDeployCore.sh -j -wv metisWar.config` -premazanie zdielanych kniznic a zaroven deploy War-ka podla konfiguracneho suboru