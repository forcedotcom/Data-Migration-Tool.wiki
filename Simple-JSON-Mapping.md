Migrate a simple object's records

	Edit the object-mappings/Simple_mapping.json with your object API name, save

	mvn exec:java -Dexec.mainClass="migrator.module.client.MigrateSimple" pl datamigrator-module
