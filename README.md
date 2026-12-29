# DBA Automation – DBAD26

En simulerad databasdriftmiljö för kursen Automation och skripting.
Alla data, loggar och konfigurationsvärden är fiktiva. Ingen databashanterare behövs.

## Startfiler
- `logs/demo.log`: demonstrationslogg för lärarens exempel.
- `logs/database.log`: loggfil för studentens praktiska arbete.
- `config/database.conf`: simulerad konfiguration.
- `data/`: fiktiva CSV-filer för backupövningar.

## Körinstruktioner
Komplettera denna del med instruktioner för dina egna skript och playbooks under kursen.
Kör kommandon från projektets rotkatalog om inget annat anges.

Publicera aldrig autentiseringsuppgifter, känslig information eller verkliga personuppgifter.

## Log analysis

Run from the project root:

	bash scripts/analyze-demo.sh

The report is saved in reports/demo-errors.txt

## L1_Övningsuppgift

	- cat logs/database.log (visar hela filen databas.log)

	- bash scripts/analyze-log.sh (startar och kör skriptet analyze-log.sh)

	- cat reports/errors.txt (visar rader som innehåller ERROR i mappen reports)

	- wc -l reports/errors.txt (visar antal rader med ERROR)

## L2_Övningsuppgift

	- cat backups/database-before.conf
          Här ser vi statusen på raderna innan ändringen. Just nu är: backup_enabled=FALSE

	- nano scripts/configure.sh
          Här ligger vårt skript för ändringen av statusen på backup_enabled

	- bash scripts/configure.sh
          Här kör vi skriptet. Raden där status på backup_enabled från FALSE till TRUE genomförs.

	- grep '^backup_enabled=' config/database.conf 
          Här visas ändringen.	

	- cat config/database.conf
          Här ser vi statusen på samtliga rader att de är oförädrade och endast backup_enabled har ändrat status.

## L3_Övningsuppgift

	- Playbook som använts heter Uppgift 3 (ansible/playbook.yml)

	- Playbooken körs genom: 
          ansible-playbook -i ansible/inventory.yml ansible/playbook.yml 

	- genom ändringen på raden för max_connections, ändras talet från 100 till 150. Resterande rader förblir oförändrade.
	
	- Med hjälp av följande syntax kan man se om det finns några syntax-error i skriptet: 
 
          ansible-playbook -i ansibleansible-playbook -i ansible/inventory.yml ansible/playbook.yml --syntax --check 

	- Med hjälp av följande syntax kan man se hur många och vilka ändringar som kommer att genomföras när skriptet körs: 

          ansible-playbook -i ansible/inventory.yml ansible/playbook.yml --check --diff
