Migrate object's with masterdetail relationships

	Edit the object-mappings/Masterdetail_mapping.json with your object API names, save

	mvn exec:java -Dexec.mainClass="migrator.module.client.MigrateMasterDetail" pl datamigrator-module