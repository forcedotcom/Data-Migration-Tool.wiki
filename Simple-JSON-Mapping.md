Migrate a simple object's records

	Edit the object-mappings/Products.json with your object API name, save

	mvn exec:java -Dexec.mainClass="migrator.module.client.MigrateOnlyProducts" -pl datamigrator-module
