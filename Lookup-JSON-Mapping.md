Migrate object's with lookup relationships

	Edit the object-mappings/PricebookEntry_nonstandard.json with your object API names, save

	mvn exec:java -Dexec.mainClass="migrator.module.client.MigrateProducts" -pl datamigrator-module