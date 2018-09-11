Migrate object's with lookup relationships

	Edit the object-mappings/Simple_mapping.json with your object API names, save

	mvn exec:java -Dexec.mainClass="migrator.module.client.MigrateSimple" pl datamigrator-module