
Once migration has completed, you may want to compare the number of records in source and target org

	mvn exec:java -Dexec.mainClass="migrator.module.client.ValidateExample" object1,object2 pl datamigrator-module